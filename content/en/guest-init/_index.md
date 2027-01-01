---
title: "guest-init"
weight: 130
---

# guest-init {#guest-init}

{{< callout type="info" >}}
These pages describe guest-init
[**v0.3.1**](https://github.com/cloud-boot/guest-init/releases/tag/v0.3.1);
the code is in the
[`cloud-boot/guest-init`](https://github.com/cloud-boot/guest-init) repository.
Since v0.3.0, it changes one thing outside OpenBSD: see
[other systems]({{< relref "network.md" >}}#other-systems).
{{< /callout >}}

{{< callout type="warning" >}}
Every release before v0.2.0 has a security flaw
([GHSA-47fg-xhp5-f8jm](https://github.com/cloud-boot/guest-init/security/advisories/GHSA-47fg-xhp5-f8jm)):
update. v0.2.0 also refuses some layouts that earlier releases accepted; see
[what is refused since v0.2.0]({{< relref "security.md#refused-since-v0-2-0" >}}).
{{< /callout >}}

guest-init is an OS-agnostic first-boot agent for cloud guests, written in pure
Go to replace cloud-init on OpenBSD, Windows, Alpine Linux and Ubuntu alike. It
is one static binary (`CGO_ENABLED=0`), with no Python and no shell
interpolation.

## Support status {#support}

The four systems are the goal; support is not equal yet. On OpenStack, today:

| System | Status | What the code does |
| --- | --- | --- |
| OpenBSD | supported | All the [steps]({{< relref "steps.md" >}}), including [account creation]({{< relref "hcl2.md#creating-a-user" >}}), an `rc.d` script, tests on a real OpenBSD 7.9 VM in CI. |
| Ubuntu | partial | Hostname, host keys, `authorized_keys` and user data. No `sshd` restart (the step fails at every boot), no systemd unit, default login user `root`. Unit tests run on Ubuntu in CI; there is no boot test. |
| Alpine Linux | partial | The same Linux code as Ubuntu. No `sshd` restart, no OpenRC script, no CI lane on Alpine, not tested. |
| Windows | targeted | Builds and its unit tests run in CI. Hostname, `authorized_keys` and `sshd` restart are not implemented. |

[Static networking]({{< relref "network.md" >}}) from `network_data.json` and
user creation are implemented on OpenBSD only; elsewhere a document that asks
for a user gets `not supported on this OS`. Package installation is not
implemented on any system.

```text
guest-init run [flags]     read the datasource, apply it once per instance
guest-init version
```

<div class="grid cards" markdown>

-   :material-list-status:{ .lg .middle } [__Steps__]({{< relref "steps.md" >}})

    ---

    Hostname, host keys, `authorized_keys`, users, files, `run` and
    `#!` scripts, and which of them are replayed after a failure.

-   [__Static networking__]({{< relref "network.md" >}})

    ---

    OpenBSD only: what is applied from `network_data.json`, what happens on
    failure or on an unsupported release, and the limits.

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
  `openstack/latest/meta_data.json`, `openstack/latest/user_data` and
  `openstack/latest/network_data.json`.
- **Metadata service**: `GET /openstack/latest/meta_data.json`, `user_data` and
  `network_data.json`, with `--request-timeout`, `--retries`, no redirects and a
  size cap.
- **Instance id**: the `uuid` of `meta_data.json`. It is validated (no
  separators, no `..`) because it names a marker file.

## Login user {#login-user}

The login user is explicit: `openbsd` on OpenBSD, `root` elsewhere. Override it
with `--user NAME`. The `public_keys` of `meta_data.json` go to that user's
`~/.ssh/authorized_keys`. The user must already exist, unless a `user` block of
the document [creates it]({{< relref "hcl2.md#creating-a-user" >}}) with
`create = true` (OpenBSD only).

The `openbsd` default is a convention chosen in the README, to be confirmed
against the account that `tools/obimage` creates. Pass `--user` if your image
differs.

## Tried on OpenStack {#tried-on-openstack}

guest-init v0.3.0 was tried on an OpenStack cloud (Nova with KVM) with OpenBSD
8.0 amd64 (GENERIC.MP).

With what the cloud itself provided:

- DHCP, with the metadata service;
- the config drive, presented as a CD (`cd0`);
- a second network interface;
- the same state after a reboot.

With a hand-written config-drive document, not one Nova produced:

- a static address, a route, an MTU and `--network off`;
- a VLAN interface: configuration only, no traffic went over it;
- a failed change rolled back, then retried;
- a gateway outside its network's prefix refused.

A local KVM stand-in also covered VLAN, MTU, rollback and `--network off`, and
is the only place where static addresses were mixed with SLAAC.

Not tested: a real static subnet without DHCP, IPv6 or SLAAC on a cloud, SSH
login, Linux or Windows instances.

### Disk bus for OpenBSD images {#disk-bus}

Set the image properties `hw_scsi_model=virtio-scsi` and `hw_disk_bus=scsi`.
With them, OpenBSD sees the full UUID of an attached volume as its disk serial;
with virtio-blk it sees no serial. With virtio-blk and a volume attached at
creation, the first boot hung after `softraid0` in 2 of 2 tries, and a hard
reboot booted. The cause is unknown; the hang happens before guest-init runs.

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
`--request-timeout`, `--retries`, `--exec-timeout` and `--network` (`auto`, the
default, or `off`; see [static networking]({{< relref "network.md" >}})).

`--root DIR` (anything but `/`) makes a dry run: files are written under `DIR`
and no command is executed.

## Not yet {#not-yet}

Not in v0.3.1: growfs, static networking outside OpenBSD, bonds, EC2 and NoCloud
datasources, `vendor_data`, the missing Linux pieces (`sshd` restart, service
files), the Windows implementation, and user creation on Linux and Windows.
Several are tracked as open issues in
[`cloud-boot/guest-init`](https://github.com/cloud-boot/guest-init/issues)
(#2, #3, #4, #6, #7 and #8).
