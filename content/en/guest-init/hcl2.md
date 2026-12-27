---
title: "The #guest-init document"
weight: 20
---

# The `#guest-init` document {#guest-init-document}

User data whose first line is `#guest-init` is an
[HCL2](https://github.com/hashicorp/hcl/blob/main/hclsyntax/spec.md) document.
It is parsed **strictly**: an unknown attribute or block, a repeated one, a
syntax error or an invalid value refuses the whole document and nothing is
applied. The error carries `user-data:LINE:COL` where the parser knows it.

**`#cloud-config` is refused**, with an error that points to this page: the
YAML format is not supported.

```hcl
#guest-init
locals {
  site = "paris"
}

hostname = "web-${local.site}-${instance.id}"

user "openbsd" {
  ssh_authorized_keys = [
    "ssh-ed25519 AAAA... me@laptop",
  ]
}

file "/etc/motd" {
  content     = "hello from ${instance.hostname}\n"
  permissions = "0644"          # octal, at most 0777; default 0644
}

file "/etc/blob" {
  content = base64decode("aGVsbG8=")   # replaces cloud-config `encoding: b64`
}

run = [
  ["ls", "-l", "/"],            # argv, no shell
  ["sh", "-c", "echo done"],    # ask for a shell explicitly
]
```

## Schema {#schema}

| Item | Meaning |
| --- | --- |
| `hostname` | A string. |
| `locals { NAME = expr }` | Named values, usable as `local.NAME`. |
| `user "NAME" { ssh_authorized_keys = [..] }` | Keys for the user the block names, who must already exist. |
| `user "NAME" { create = true, groups, shell, doas, .. }` | [Creates the account](#creating-a-user) (OpenBSD only). |
| `file "ABSOLUTE-PATH" { content, permissions }` | A file to write. |
| `run` | A list of argv lists. Entries are never passed to a shell. |

Paths must be absolute, without `..` or NUL. The size cap on `content` applies
after evaluation. Other caps: input 65535 bytes, 64 files of at most 1 MiB
each, 256 commands of at most 1024 arguments, 32 users, 64 keys per user.

## Creating a user {#creating-a-user}

Since v0.2.0, on OpenBSD only. Elsewhere the step fails with
`not supported on this OS`.

```hcl
#guest-init
user "alice" {
  create              = true
  groups              = ["wheel"]     # must exist
  shell               = "/bin/ksh"    # must be listed in /etc/shells
  doas                = "nopass"      # or "none", the default
  ssh_authorized_keys = ["ssh-ed25519 AAAA... me@laptop"]
}
```

`groups`, `shell` and `doas` are refused without `create = true`, so a
misspelled name fails instead of creating an account. There is no password
attribute: the account has no usable password and is reached by key. Names are
at most 31 characters, secondary groups at most 14.

{{< callout type="warning" >}}
`create = true` also acts on an account that already exists, **system accounts
included**: the groups are added, `doas = "nopass"` gives it root without a
password, and the keys are installed when its home is its own. Only uid 0 is
refused. Check the name.
{{< /callout >}}

- **Existing account**: it keeps its uid, home, shell and password. Only the
  missing secondary groups are added; no group is ever removed.
- **Leftover group**: a group with the new user's name, but no such user, is
  refused. A `useradd` that failed half way may leave one: remove it before the
  next boot.
- **`doas = "nopass"`** puts `permit nopass "alice"` in one block of
  [`/etc/doas.conf`](https://man.openbsd.org/doas.conf.5), between
  `# BEGIN guest-init: managed block, rewritten at first boot` and
  `# END guest-init`, at the end of the file. Every
  other line is kept. The last matching rule wins, so this block overrides an
  earlier `deny` for the same user. The new file is checked with `doas -C`
  before it replaces the old one. A file that its group or others can write,
  that someone else owns, or whose markers were edited by hand is not
  rewritten.
- **Removing a `user` block** takes effect at the next instance id only. The
  account and its keys stay. Its `doas` rule goes only if the new document still
  creates at least one user; otherwise the managed block is not rewritten.
- **Failure**: the step is retried at each boot until it succeeds. The `file`
  blocks and `run` commands run once, at the first boot, even if a user could
  not be created.
- **Dry run**: under `--root DIR` no command runs, so no account is created.

## Variables and locals {#variables}

| Name | Value |
| --- | --- |
| `instance.id`, `instance.name`, `instance.hostname`, `instance.availability_zone`, `instance.project_id` | Strings, `""` when the datasource did not provide them. |
| `meta` | Map of strings: the instance user metadata, empty when none. |
| `os` | `runtime.GOOS`. |
| `local.NAME` (or `local["NAME"]`) | A local. |

Locals may refer to each other in any order. A cycle, a duplicate or an
unknown local is an error. A missing value is empty, never unknown.

## Escaping and templates {#escaping}

A literal `${` is written `$${`, and a literal `%{` is written `%%{`.
Heredocs (`<<EOT`, `<<-EOT`) and template directives (`%{ if }`, `%{ for }`)
work.

```hcl
content = "price: $${amount}\n"   # evaluates to: price: ${amount}
```

## Functions {#functions}

The function table is fixed and pure: the output depends only on the document
and the instance data. It is the Terraform-compatible string, numeric,
collection and encoding set (`format`, `join`, `split`, `replace`, `regex`,
`lower`, `upper`, `trimspace`, `substr`, `length`, `lookup`, `merge`, `concat`,
`keys`, `jsonencode`, `jsondecode`, `formatdate`, `timeadd`, `range`,
`parseint`, `min`, `max`, and more), plus `base64encode`, `base64decode`,
`cidrhost`, `cidrnetmask` and `cidrsubnet`.

There is **no** `env`, `file`, `templatefile`, `timestamp` or `uuid`: they
fail as unknown functions. The document cannot read the host, and cannot
differ between two evaluations.

See [Security]({{< relref "security.md" >}}) for how evaluation is bounded.
