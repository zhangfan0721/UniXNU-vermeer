# vermeer — Redmi K70 (SM8550) iOS 26.6.2 bring-up

Bring-up of iOS 26.6.2 (23G90) userland on the Xiaomi Redmi K70 (codename
`vermeer`, Qualcomm SM8550) using a self-built ARM64e XNU.

Read this in [中文](README.zh-CN.md).

This repository is a **reproducible build**: it carries the board configuration,
the patch set and the build recipes. Large inputs (IPSW, DMGs, images) are never
committed; the scripts fetch or take them from a path you provide and verify them
by SHA-256.

## What this is

| | |
|---|---|
| Device | Redmi K70 / `vermeer` / SM8550 |
| OS donor | iOS 26.6.2, build `23G90`, `iPhone18,3` |
| XNU | `12377.121.6` (Darwin `25.5.0`), pin `18ff86af` |
| Board repo pin | `2b350fb0ed773978e59f5fceb595ca0edf93648a` |
| Arch | ARM64e, `ARM_CONFIGS=ARM64`, `MACHINE_CONFIGS=BCM2837` |

The kernel is built from source and prelinked against the 23G90 donor kernelcache.
There is no Apple TXM/PPL on this SoC, so the native build uses the NONE software
backend throughout.

## Status

**M6 — userland entry.** The kernel boots through `bsd_init`, mounts the root,
passes root authentication and reaches the launchd exec signature check:

```
PROC: 1 launchd exec process signature accepted
EXIT: 1 init rv=0 ns=0 code=0
```

PID1 then blocks before it can run: Image4 ignition waits forever on the
`IOAESAccelerator` service, which this SoC does not have, so the `ignition_blob`
gate is never released.

See [`docs/STATUS.md`](docs/STATUS.md) for the current blocker and
[`docs/bringup/milestones.md`](docs/bringup/milestones.md) for what each stage fixed.

## Layout

```
board.toml              board description (archives, components, payload, ADT)
configs/                vermeer_defconfig: the CONFIG_XNU_* switches
dts/                    vermeer.dts: hardware device tree
patches/xnu/            device-side kernel patch series
drivers/ShengUfs/       the UFS driver and its source-storage adapter
package/                source-storage runtime and boot helpers
firmware/               the compiled device tree the board carries
scripts/                build helpers (root tables, entry probe, policies)
profiles/os/            23G90 OS profile
patches/                patches, grouped by what they modify
  upstream/               UniXNU tooling (ipsw.py, shengufs)
  xnu/                    the device-side XNU series
  provider/               the software AES provider
  bindings/               the rebuilt IOAESAccelerator table
  source-nativeaes.patch    software AES provider + guard extension
  nativeaes-obs.patch       observation of the provider start path
  armdriver-obs.patch       pass the observation macro to the provider build
  prelink-abs-fix.patch     keep N_ABS bindings at their reviewed address
  integrity-contract.patch  fileset integrity contract tools
  oskrypt-hooks-off.patch   provider/consumer macro consistency
  bindings/                 the rebuilt IOAESAccelerator address table
extra-patches/          observation overlays and their series-extra list
m4-root/                SHNGROOT v2 container recipe (host only)
docs/reports/           stage reports
.github/workflows/      kernel build
docs/                   status, milestones, build guide
```

This repository **is** the board repository: `board.toml` sits at the root, so the
recipes address it as `-D ../UniXNU-vermeer` after checking the tree out beside
UniXNU. Nothing else has to be fetched for the board side.

## Inputs you must provide

Nothing large is stored here. You need:

1. **The restore IPSW** — `iPhone18,3_26.6.2_23G90_Restore.ipsw` from Apple's CDN.
   Extract `os.dmg` and `systemos.dmg` from it.
2. **A UniXNU checkout** at pin `18ff86af`.
3. **The 23G90 owner policies** for the trust cache and root authentication;
   `scripts/make-root-policies.py` derives them from the IPSW.

Every input is checked by SHA-256 before use; a mismatch stops the build.

## Build

Full procedure in [`docs/bringup/build.md`](docs/bringup/build.md).

Kernel:

```sh
./unixnu defconfig vermeer_defconfig -D ../UniXNU-vermeer --os ios-26.6.2-23G90-iphone18_3
./unixnu tree        -D ../UniXNU-vermeer --os ios-26.6.2-23G90-iphone18_3
./unixnu build kernel -D ../UniXNU-vermeer --os ios-26.6.2-23G90-iphone18_3
```

Root container (host only, no device):

```sh
python3 m4-root/build_candidate.py \
    --os-dmg       /path/to/23G90/os.dmg \
    --systemos-dmg /path/to/23G90/systemos.dmg \
    --unixnu       /path/to/UniXNU \
    --out          ./rebuilt-23G90-v1
```

Payload and boot image:

```sh
./unixnu build payload -D ../UniXNU-vermeer --os ios-26.6.2-23G90-iphone18_3 \
    --unique-chip-id <chip-id> --trust-cache <bundle>
./unixnu bootimg       -D ../UniXNU-vermeer --os ios-26.6.2-23G90-iphone18_3
```

The workflow in `.github/workflows/` runs the kernel step on a macOS runner.

## Booting

Boot is always temporary; no partition is written:

```sh
fastboot boot boot.img
```

The display shows numbered boot checkpoints and, at the bottom, the last marked
stage plus the launchd process lines. `PROC:` and `EXIT:` in blue mean launchd's
exec signature was accepted.


## References

What this tree is built from, what it was measured against, and what it is
not: [`REFERENCES.md`](REFERENCES.md).

## Notes

- Do not flash. `fastboot boot` only loads the image into memory.
- The good baseline is preserved as a known-good image; candidates are never
  promoted automatically.
- Builds are deterministic in structure but the exact checkpoint reached can vary
  between runs; see `docs/STATUS.md`.

## Licence and provenance

The UniXNU base, the board repository and the provider sources carry their own
terms. Apple binaries (IPSW contents) are not distributed here.
