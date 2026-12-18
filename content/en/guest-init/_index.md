---
title: "guest-init"
weight: 130
---

# guest-init {#guest-init}

{{< callout type="info" >}}
These pages describe guest-init
[**v0.1.0**](https://github.com/cloud-boot/guest-init/releases/tag/v0.1.0);
the code is in the
[`cloud-boot/guest-init`](https://github.com/cloud-boot/guest-init) repository.
{{< /callout >}}

guest-init is a first-boot agent for cloud guests: cloud-init in pure Go. It is
one static binary (`CGO_ENABLED=0`), with no Python and no shell interpolation.
OpenBSD on OpenStack comes first; Linux and FreeBSD follow.

```text
guest-init run [flags]     read the datasource, apply it once per instance
guest-init version
```

<div class="grid cards" markdown>

-   :material-list-status:{ .lg .middle } [__Steps__]({{< relref "steps.md" >}})

    ---

    Hostname, host keys, `authorized_keys`, users, files, `run` and
    `#!` scripts, and which of them are replayed after a failure.

-   :material-file-code:{ .lg .middle } [__The #guest-init document__]({{< relref "hcl2.md" >}})

    ---

    The HCL2 user-data format: locals, functions, the `$${` escape.
    A `#cloud-config` document is refused.

-   :material-shield-lock:{ .lg .middle } [__Security__]({{< relref "security.md" >}})

    ---

    Size caps, the evaluation budget, the isolated child evaluator and
    the bounds on boot time.

</div>

## What it does {#what-it-does}

1. It reads instance data from a **datasource**: the OpenStack config drive
   (label `config-2`) first, then the metadata service
   (`http://169.254.169.254`).
2. It applies that data once per instance id. A marker under `--state-dir`
   (default `/var/lib/guest-init`) records what was done. A new instance id,
   such as a clone of the image, runs everything again.

## Datasources {#datasources}

`--datasource auto` (the default) tries the config drive, then the metadata
service. `configdrive` and `metadata` force one.

- **Config drive**: a block device labelled `config-2` (Nova
  `config_drive_format`: `iso9660`, the default, or `vfat`). It is read in pure
  Go with [go-filesystems](https://github.com/go-filesystems) iso9660 (Rock
  Ridge and Joliet) and fat32, so no mount is needed.
  `--config-drive-dev PATH` (repeatable) names the devices to probe;
  `--config-drive-dir DIR` reads an already mounted drive. The layout is
  `openstack/latest/meta_data.json` and `openstack/latest/user_data`.
- **Metadata service**: `GET /openstack/latest/meta_data.json` and `user_data`,
  with `--request-timeout`, `--retries`, no redirects and a size cap.
- **Instance id**: the `uuid` of `meta_data.json`. It is validated (no
  separators, no `..`) because it names a marker file.

## Login user {#login-user}

The login user is explicit: `openbsd` on OpenBSD, `root` elsewhere. Override it
with `--user NAME`. The `public_keys` of `meta_data.json` go to that user's
`~/.ssh/authorized_keys`. The user must already exist: guest-init does not
create users yet.

The `openbsd` default is a convention chosen in the README, to be confirmed
against the account that `tools/obimage` creates. Pass `--user` if your image
differs.

## Install on OpenBSD {#install}

```sh
CGO_ENABLED=0 GOOS=openbsd GOARCH=amd64 go build -trimpath -o guest-init ./cmd/guest-init
install -m 0555 guest-init /usr/local/sbin/guest-init
install -m 0555 rc.d/guest_init /etc/rc.d/guest_init
rcctl enable guest_init
```

### The rc.d service {#rc-d}

`/etc/rc` runs `ssh-keygen -A` and starts `sshd` before the `rc.d` scripts, so
the keys baked into the image are live for a moment. guest-init regenerates
them and restarts `sshd`. Do not trust a host key printed before the
`-----BEGIN SSH HOST KEY KEYS-----` block of the same boot.

The script waits for guest-init in the foreground, so that later `rc.d` scripts
see the keys it installed. rc.subr(8) bounds `start` by `daemon_timeout`
(default 30 s) and kills the started process with SIGALRM when it is exceeded.
A user-data script can run longer, so the script sets `daemon_timeout=3600`
before sourcing `rc.subr`. Override it with `guest_init_timeout` in
`rc.conf.local`. It does not run from `rc.firsttime`, because that file runs
once per installation, not once per instance id.

### Baking it into an image {#obimage}

`tools/obimage` (in mesocentre-deploy) builds the OpenBSD image. In its image
recipe, copy the binary to `/usr/local/sbin/guest-init`, the script to
`/etc/rc.d/guest_init`, and add `guest_init` to `pkg_scripts` in
`/etc/rc.conf.local` (this is what `rcctl enable guest_init` does). Remove
`/etc/ssh/ssh_host_*` and `/var/lib/guest-init` from the image, so that every
instance generates its own keys and runs once.

## Flags {#flags}

`run` takes `--root` (default `/`), `--user`, `--datasource`, `--metadata-url`,
`--config-drive-dir`, `--config-drive-dev`, `--state-dir`, `--console`,
`--request-timeout`, `--retries` and `--exec-timeout`.

`--root DIR` (anything but `/`) makes a dry run: files are written under `DIR`
and no command is executed.

## Not yet {#not-yet}

Not in v0.1.0: growfs, network configuration beyond DHCP, EC2 and NoCloud
datasources, `vendor_data`, a Linux implementation (the Linux files compile but
are stubs), and user creation. Several are tracked as open issues in
[`cloud-boot/guest-init`](https://github.com/cloud-boot/guest-init/issues)
(#2, #3, #4, #6, #7 and #8).
