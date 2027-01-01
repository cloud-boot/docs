---
title: "Steps"
weight: 10
---

# Steps {#steps}

guest-init applies the instance data in a fixed set of steps, once per
instance id.

| Step | Source | What it does |
| --- | --- | --- |
| network | `network_data.json` | First. Applies [static networking]({{< relref "network.md" >}}) on OpenBSD 7.9 and 8.0; [other systems]({{< relref "network.md" >}}#other-systems) only check the document. `--network off` disables it. |
| hostname | metadata, or `hostname` of a `#guest-init` document | Writes `/etc/myname` (OpenBSD) or `/etc/hostname` (Linux) and sets the live hostname. Not implemented on Windows. |
| host keys | always | Regenerates the SSH host keys, prints the public keys to the console, restarts `sshd` (OpenBSD only). |
| `authorized_keys` | `public_keys` of `meta_data.json` | Installs them for the login user. |
| users | `user` blocks | Creates the accounts whose block says [`create = true`]({{< relref "hcl2.md#creating-a-user" >}}) (OpenBSD only), before any key, file or command. Then installs `ssh_authorized_keys` for the user each block names; without `create = true` that user must already exist. |
| files | `file` blocks | Writes each file, atomically, with its permissions. |
| `run` | `run` list | Runs each command as an argv list. It is never passed to a shell. |
| script | user data starting with `#!` | Written to the state directory and executed, with `--exec-timeout`. |

User data that is neither a `#!` script nor a `#guest-init` document is
ignored: one log line, recorded once per instance (`user-data-unsupported`),
and not an error at every boot.

## Two kinds of step {#two-kinds}

Each step has a marker under `<state-dir>/<instance-id>/`.

- **Idempotent steps** (network, hostname, users, host keys, `authorized_keys`, and the
  announcement of the host keys with the `sshd` restart): the marker is written
  after the step succeeded, and a failed step is retried at the next boot. The
  host keys are generated once: a failed announcement or `sshd` restart is
  retried alone and never regenerates the keys.
- **User code** (a `#!` script, the `file` blocks and `run` commands of a
  `#guest-init` document): the marker is written **before** the step runs, as
  cloud-init does, and the step is never replayed. A script that reboots the
  machine (`syspatch; reboot`) therefore runs once, and a `run` command that
  fails after an earlier one created a user does not repeat it. A failure is
  reported at that boot and recorded in `<action>.failed` next to the marker;
  later boots log it without running anything.

## Host keys on the console {#host-keys}

After regenerating the host keys, guest-init prints the public keys to the
console, so that a client can pin them before the first connection:

```text
guest-init:  ssh-ed25519 SHA256:3b0Hn...
guest-init:  ssh-rsa SHA256:Qm7k...
-----BEGIN SSH HOST KEY KEYS-----
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAA... root@host
ssh-rsa AAAAB3NzaC1yc2EAAAADAQAB... root@host
-----END SSH HOST KEY KEYS-----
```

Only `type base64 [comment]` lines are inside the block. The SHA256
fingerprints (unpadded base64, as in `ssh-keygen -l`) are printed before it,
with a log prefix. `--console /dev/console` also writes the announcement to
that file.

Everything a child program prints is prefixed with `guest-init: [<program>] `
on every line, so a script cannot print a line that starts with
`-----BEGIN SSH HOST KEY KEYS-----` through guest-init. User data runs as
root and could still open `/dev/console` itself, so the block vouches for the
keys guest-init generated only as far as the user data is trusted.

## Program logs {#logs}

A program's output goes to an append-only file,
`/var/log/guest-init/<program>.log`, not to a pipe. If the log file cannot be
opened, the program is not run. What the program wrote during the run is
printed, prefixed, when it exits, up to 1 MiB; the log file holds all of it.
guest-init therefore never waits for a daemon
the program started in the background, and that daemon is never killed by a
broken pipe.

- **The directory** is opened once and checked. A symbolic link or a
  non-directory is refused. On Unix, so is a directory that the effective user
  does not own, or that its group or others can write. One that guest-init
  creates has mode 0700.
- **The file** is forced to mode 0600 and to the effective user's ownership. A
  symbolic link or anything that is not a regular file is refused and, on Unix,
  so is a file with more than one link.
- **Rotation**: a log larger than 4 MiB at the start of a run is renamed to
  `<program>.log.0`, replacing the previous one. The size is checked only then.
  A background process left by an earlier run goes on writing to the rotated
  file, and that output is not bounded.
