---
title: "TamaGo UEFI on arm64"
weight: 61
---

# TamaGo UEFI on arm64 {#tamago-uefi-on-arm64}

Current release: v0.2.1.

Release [`cloud-boot/tamago-uefi` v0.2.1](https://github.com/cloud-boot/tamago-uefi/releases/tag/v0.2.1)
only moves the TamaGo fork pin to `tannevaled/tamago` `8cce1f5` (the fork's
EL2-entry fixes), with no change on the UEFI path, because tamago-uefi builds
with `linkcpuinit`. The changes to how the arm64 board starts (EL1 handoff)
and where it gets its randomness came in v0.2.0 and are described below. This
page is the operator view. The
[README at that tag](https://github.com/cloud-boot/tamago-uefi/blob/v0.2.1/README.md)
is the source of truth; for the loader as a whole see
[TamaGo UEFI (Path D)]({{< relref "tamago-uefi.md" >}}).

{{< callout type="warning" >}}
**Breaking change since v0.2.0.** The arm64 board refuses to boot when the firmware has
no `EFI_RNG_PROTOCOL`. On QEMU add `-device virtio-rng-pci`.
{{< /callout >}}

## QEMU command line {#qemu-command-line}

```sh
qemu-system-aarch64 -machine virt,gic-version=3 -accel hvf -cpu host \
  -device virtio-rng-pci ...
```

- `-machine virt,gic-version=3` is the configuration the boot matrix below
  was measured on.
- `-device virtio-rng-pci` makes edk2's `VirtioRngDxe` publish the RNG
  protocol. AAVMF on `virt` has none by default: under hvf its `RngDxe`
  cannot initialise (`ArmTrngLib could not be correctly initialized`), the
  board finds no protocol, prints why and exits to the firmware with
  `EFI_UNSUPPORTED` (BdsDxe then reports `Unsupported`).

## Scope: EL1 handoff only {#scope-el1-handoff-only}

The board now keeps the firmware's MMU instead of building new page tables.
It does so through the tamago fork (`keepmmu` build tag, pinned at
`tannevaled/tamago` `8cce1f5` since v0.2.1; v0.2.0 pinned `679e0da`).

- The guest must be handed off at **EL1**. That is what AAVMF gives a guest
  under hvf and under KVM without nested virtualisation.
- `-machine virt,virtualization=on` enters at EL2 and is **not supported**:
  at EL2 the framework parks the core in `wfe` on purpose.
- The page that holds the exception vector table is allocated as
  `EfiLoaderCode`, because edk2's NX policy sets the no-execute bit on
  `EfiLoaderData` and leaves it clear on `EfiLoaderCode`. The Go heap starts
  one page above it.

## Randomness design {#randomness-design}

1. **Runtime seed.** In `goos.InitRNG`, while boot services are alive, the
   board calls `EFI_RNG_PROTOCOL.GetRNG` **twice** (default algorithm,
   32 bytes each). Both outputs are hashed with SHA-256 together with
   `CNTPCT_EL0` and, if `ID_AA64ISAR0_EL1` reports FEAT_RNG, an `RNDR` read.
   The result seeds a `math/rand/v2` ChaCha8 generator that serves the Go
   runtime (map hash seeds, `math/rand`).
2. **Refusal.** A missing protocol, a failing `GetRNG`, an all-zero output
   or two equal outputs (a stuck source) make the image exit with
   `EFI_UNSUPPORTED` instead of running on a predictable seed. The counter
   and `RNDR` mix-ins add nothing against a hostile firmware; they keep a
   weak but not constant one from seeding two boots alike.
3. **Protocol for chain-loaded kernels.** The RNG protocol the board
   publishes now serves bytes from a 4096-byte pool filled from the seeded
   generator, not from a fixed-seed xorshift. Served bytes are erased. A
   request the pool cannot serve whole answers `EFI_NOT_READY` and spends
   nothing. Only the NULL (default) algorithm is offered.

The riscv64 and loong64 boards keep their previous generators.

## What was tested {#what-was-tested}

Firmware AAVMF `edk2-stable202408`, QEMU 11.1.3, Apple M4 Max.

Build column: v0.2.1 means a build with the fork at `8cce1f5` (the v0.2.1
pin), run with `-device virtio-rng-pci`; v0.2.0 means measured on v0.2.0
(fork `679e0da`) and not re-run.

| Target | Build | Result |
|---|---|---|
| hvf `-cpu host`, EL1 | v0.2.1 | `CurrentEL = 1`; RNG seeded (runtime random printed); vectors installed; timer IRQ delivered (intid 30); data abort reaches the framework handler. hello prints `goroutine sum: 499500` then `DONE` |
| TCG `neoverse-n1`, EL1 | v0.2.1 | same as hvf: `CurrentEL = 1`, vectors installed, timer IRQ delivered, data abort reaches the framework handler; hello prints `goroutine sum: 499500` then `DONE` |
| hvf, two boots print different runtime random values | v0.2.0 | different values (not re-run on v0.2.1) |
| hvf without `-device virtio-rng-pci` | v0.2.0 | refuses, as designed |
| TCG `cortex-a72` | v0.2.0 | hello only; the rest not run |
| KVM | none | **not tested** |
| Real hardware (including Ampere Altra) | none | **not tested** |

Open question recorded in the README: on hvf the firmware's virtual timer
(INTID 27) keeps arriving after it was masked; TCG does not show it.
