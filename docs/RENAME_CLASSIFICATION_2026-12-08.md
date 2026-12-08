# DreamOS 1.0.0 — Rename Classification

**Date:** 2026-12-08  
**Branch:** `work/dreamos-release-audit`  
**Status:** Audit result; no source identifiers changed by this document.

## Purpose

This document separates the public DreamOS brand from identifiers that participate in the kernel/shell contract, boot process, filesystem format, or build outputs. It is the required safety gate before a repository-wide rename.

A textual occurrence of `MyOS` is not automatically safe to replace. Changes to ABI symbols, binary metadata, filesystem signatures, and boot structures require compatibility analysis and coordinated tests.

## Findings from the inspected branch

The current repository already presents itself as DreamOS in the README, but the inspected build and boot files retain legacy names:

- `build_iso.ps1` writes `MyOS.iso`, uses version text `MyOS 3.2`, volume ID `MYOS_V32`, and PVD/system-identification strings `MYOS` and `MyOS project`.
- `tools/mkiso.py` has the same legacy ISO defaults and identification strings.
- `tools/mkdisk.py` writes the four-byte filesystem signature `MYFS`.
- `common/myos.h` is the shared kernel/shell contract. It contains `MYOS_H`, `MYOS_VERSION`, syscall numbers, structures, and constants.
- `build.ps1` uses environment variable names `MYOS_NASM`, `MYOS_GXX`, `MYOS_LD`, `MYOS_OBJCOPY`, `MYOS_NM`, and `MYOS_CARGO`; it also expects the Rust archive `libmyos_kernel_rs.a`.
- `build.sh` refers to `libmyos_kernel_rs.a`.
- `boot.asm` prints `MyOS MBR:`.
- `run.bat` contains a machine-specific absolute path `D:\\C++\\MyOS\\build.ps1`.
- The README advertises `DreamOS.vdi` and `DreamOS.iso`, while the ISO scripts still default to `MyOS.iso` and document `MyOS.vdi`.

The inspected build configuration remains 32-bit i686. Renaming does not change that architecture.

## Classification and disposition

| Occurrence / surface | Classification | 1.0.0 disposition | Reason / required handling |
|---|---|---|---|
| README title, banner alt text, project description | Public brand | Rename to DreamOS | Public-facing identity; safe text-only change |
| ISO output filename `MyOS.iso` | Distribution artifact name | Rename to `DreamOS.iso` | Must update both PowerShell and Python builders, usage text, release instructions, and artifact checks together |
| VDI filename `MyOS.vdi` in builder messages/docs | Distribution artifact name | Rename to `DreamOS.vdi` | Keep README, release packaging, and scripts consistent |
| ISO version descriptor `MyOS 3.2` | Volume metadata / public identity | Replace with an approved DreamOS version string | Coordinate both ISO builders; ensure field-width and ASCII constraints |
| ISO volume ID `MYOS_V32` | Volume metadata | Replace with a DreamOS-specific ID | Must be identical in both builders; verify ISO9660 field length and consumers |
| PVD system identifier `MYOS` | Volume metadata | Replace with `DREAMOS` or another approved short ID | Coordinate both builders; validate fixed-width field |
| PVD application/system string `MyOS project` | Public metadata | Rename to `DreamOS project` | Safe if encoded length and field bounds are respected |
| Boot message `MyOS MBR:` | Public boot text | Rename to `DreamOS MBR:` | Low risk, but verify message buffer/boot-sector size remains within 512 bytes |
| `MYOS_NASM`, `MYOS_GXX`, etc. | Build-script environment interface | Keep aliases for 1.0.0; optionally add DREAMOS-prefixed aliases later | Users may already depend on these variable names; avoid a breaking rename in a release-hardening pass |
| `common/myos.h` path and `MYOS_H` guard | Shared source/API identifier | Keep for 1.0.0 | Renaming the header requires updating every include and can create avoidable merge/API churn |
| `MYOS_VERSION` macro | Shared API identifier | Deprecate only after reference inventory; do not remove blindly | Check every C++/Rust consumer; change the value to DreamOS only if this macro is user-visible and does not affect compatibility |
| `SYS_*`, `myos_*_t`, `MYOS_* ` symbols in shared header | Kernel/shell ABI | Preserve names and numeric values for 1.0.0 | ABI stability is more important than cosmetic naming; do not renumber syscall IDs or alter struct layout |
| `MYFS` superblock magic | On-disk format identifier | Preserve for 1.0.0 | Changing it makes existing MyFS-formatted images unreadable unless dual-format migration is implemented and tested |
| MyFS name | Filesystem format name | Keep MyFS as the format name; describe it as DreamOS's filesystem | Brand and storage-format identity are separate concerns |
| `libmyos_kernel_rs.a` / Cargo crate name | Build artifact / crate identity | Keep until Cargo metadata and all scripts are audited together | Renaming crate output can break link paths and scripted builds |
| `run.bat` absolute developer path | Portability defect | Replace with script-relative path in a separate small fix | Not a product-brand issue; hard-coded local path prevents portable use |
| Historical references in old docs/commits | Historical record | Do not rewrite | Preserve provenance and release history |

## Safe rename sequence

1. Freeze the ABI and MyFS compatibility contract for 1.0.0.
2. Update public-facing strings and distribution artifact names only.
3. Update both ISO builders in the same change: output filename, version descriptor, volume ID, PVD identifiers, and release messages.
4. Update boot branding only after checking the 512-byte MBR constraint.
5. Keep legacy build environment variables accepted. If new `DREAMOS_*` aliases are introduced, retain `MYOS_*` as fallback for this release.
6. Fix the machine-specific `run.bat` path independently, using a path relative to the script directory.
7. Search the complete repository for `MyOS`, `MYOS`, `myos`, and `MYFS`; classify every remaining hit before changing it.
8. Build both supported build-script paths and inspect generated ISO metadata. Boot tests are required before calling the rename complete.

## Release acceptance checks

- README, build output names, and release artifact names consistently say DreamOS.
- PowerShell and Python ISO builders produce matching volume metadata.
- ISO creation succeeds and the generated ISO reports the intended volume ID and system identifiers.
- MBR remains exactly 512 bytes and still ends with the expected boot signature.
- Kernel and shell compile against the unchanged shared ABI.
- Existing MyFS images remain readable; the on-disk magic remains `MYFS`.
- BIOS boot succeeds from both the hard-disk image and ISO path.
- No build script requires a developer-specific absolute path.

## Explicit non-actions in this audit

- No ABI symbol, syscall number, structure layout, include path, or filesystem magic was changed.
- No x86-64 or UEFI capability is implied by this naming audit.
- No build, ISO inspection, emulator boot, or hardware test was executed as part of this document.
