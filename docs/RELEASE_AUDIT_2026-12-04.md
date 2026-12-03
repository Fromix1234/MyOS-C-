# DreamOS 1.0.0 — Repository Audit (2026-12-04)

## Scope and method

This review inspected the public Git repository `Fromix1234/MyOS-C-`, including branch heads, the recursive source tree, the release-readiness document, README, build scripts, Rust crate metadata, the shell unity-build entry point, and selected UI/kernel files.

This is a source-level repository audit. No compiler, emulator, or hardware test was executed during this review. Previously recorded test results are identified as historical records, not as tests rerun on 2026-12-04.

## 1. Repository baseline

| Item | Observed state |
|---|---|
| Default branch | `main` |
| Release branch | `release/1.0.0-readiness` |
| Main head | `80d754a4cb3da5f04bfe53bcb434b93d4f6a3b27` |
| Release branch head | `afa75bda527c268eaf1c20089d7b646cb9d8aa6e` |
| Branch relation | Release branch is 49 commits ahead of main, 0 behind |
| Release-branch tree | 95 tracked paths |
| Latest release-branch commit inspected | 2026-11-26, `docs: restore banner image` |

**Working-branch policy:** release work should continue from `release/1.0.0-readiness`. A separate branch, `work/dreamos-release-audit`, has been created from that release head for safe follow-up work. Neither `main` nor the release baseline has been rewritten.

## 2. Confirmed source-level findings

### 2.1 Product identity migration is incomplete

The user-facing README is branded DreamOS, but the code and build metadata retain legacy identifiers:

- Shared ABI header path: `common/myos.h`.
- ABI include guard and version macro: `MYOS_H`, `MYOS_VERSION`.
- Rust package name: `myos-kernel-rs`; generated static library name is also derived from this crate name.
- Build-script environment variables still use the `MYOS_*` prefix.
- Comments and boot log strings in kernel and shell source still identify the system as MyOS.
- Filesystem and ABI symbols such as MyFS and `myos_*` types are part of the current technical contract and must not be renamed mechanically without a compatibility plan.

**Recommendation:** perform a staged identifier migration. First inventory every occurrence and classify it as user-visible branding, build metadata, ABI/API symbol, filesystem format, or historical comment. Rename user-visible branding and build metadata first. Change ABI identifiers only in a coordinated kernel + shell change with a clean build and regression tests.

### 2.2 Kernel architecture is not unified

The Windows and Unix build scripts expose two different kernel paths:

- C++ kernel is the default build path.
- Rust kernel is an alternate/experimental build path selected by a build flag.
- The Rust crate is configured as a `staticlib`, with a 32-bit i686 target and a separate linker script.
- Both kernels share the boot contract and shell ABI, but parity of behavior is not established by the source tree alone.

**Recommendation for the 1.0.0 baseline:** retain the C++ kernel as the known BIOS release baseline until the Rust path passes the same clean-build, boot, storage, input, and desktop acceptance suite. Do not remove either implementation before the parity decision is documented. If Rust becomes the release kernel, make it the sole default only after parity is demonstrated.

### 2.3 Current advertised platform is narrower than the 1.0.0 target

The current README and build scripts describe 32-bit x86 and Legacy BIOS. The BIOS boot chain is MBR → VBR → stage2 → kernel. The current build scripts use 32-bit compilation and the Rust i686 target.

No UEFI-specific EFI application or x86-64 build pipeline was found in the inspected source tree. The release-readiness document already correctly lists UEFI and x86-64 as unimplemented release work.

**Recommendation:** treat x86-64 and UEFI as engineering work packages, not existing capabilities. Keep BIOS support as a separately tested compatibility target if it remains in the 1.0.0 support matrix.

### 2.4 UI/UX foundation already exists as an in-tree toolkit

The shell is built as a unity translation unit through `shell/shell.cpp`. Its source list is explicitly ordered and includes:

- `s1_ui.cpp`: Aqua / DreamOS Glass drawing primitives, rounded geometry, blending, shadows, and theme elements.
- `s1b_wall.cpp`: wallpaper rendering.
- `s1c_text_svc.cpp`: text and string services.
- `s1d_layout.cpp`: video and layout services.
- `s2_wm.cpp`: window management.
- `s11_compositor.cpp`: desktop composition and input dispatch.
- `s5_desktop.cpp` and `s6_apps.cpp`: desktop and applications.

The shell is freestanding, runs as a Ring 3 program, and communicates with the kernel through the shared syscall ABI. The build disables normal hosted runtime features and does not provide a general-purpose desktop application runtime.

**Recommendation:** do not add Qt, GTK, SDL, Dear ImGui, or another hosted desktop framework to the kernel shell as a dependency. Instead, formalize the existing Aqua toolkit as DreamOS's native UI framework. Define stable internal interfaces for drawing, layout, themes, widgets, window lifecycle, input events, and accessibility/focus behavior. Keep the compositor and window manager separate from reusable controls. Third-party libraries may be considered later only if they can be built freestanding for the target and their runtime/ABI cost is justified.

### 2.5 Test cleanup needs recovery, not further deletion

The release branch removed 39 legacy `test_*.ps1` and MCP test/benchmark scripts compared with `main`. The release-readiness document explicitly records that these scripts were removed without the required classification and that the release branch currently has no automated regression suite.

**Recommendation:** recover the deleted scripts from Git history into a temporary inventory, classify each as regression, diagnostic, experiment, benchmark, or obsolete, and port only useful regression cases into a documented test layout. Do not restore all scripts blindly and do not delete additional tests by filename alone.

### 2.6 Build and CI state

- Windows PowerShell build and ISO build scripts exist.
- A Linux/macOS shell build script exists.
- A host-side UI simulator exists under `tools/sim`.
- The inspected repository tree contains no `.github/workflows` CI workflow.
- Current build scripts and source comments still include legacy naming.
- No build was executed as part of this source review.

**Recommendation:** add reproducible build checks for each supported target, record toolchain versions, fail on stale artifacts, publish logs, and add image/ISO integrity checks. Keep emulator boot tests as explicit release gates.

## 3. Historical verification recorded in the repository

The existing `docs/RELEASE_READINESS.md` records a Windows BIOS build and VirtualBox boot on 2026-11-26, including a 32 MiB disk image and a bootable El Torito ISO. It also explicitly says that Linux/macOS, Rust, UEFI, and installer paths were not yet verified.

These are historical results from the repository's readiness document. They were not independently rerun during this audit.

## 4. Recommended technical decisions

| Area | Recommended direction | Gate before calling it complete |
|---|---|---|
| Release baseline | Continue from `release/1.0.0-readiness` | All changes reviewed and tested on a work branch |
| Kernel | Keep C++ as current BIOS baseline; retain Rust as alternate until parity | Same test suite passes on the selected kernel |
| Architecture | Explicit x86-64 migration plus documented BIOS compatibility decision | Clean builds and boot tests for every advertised target |
| Boot | Preserve existing BIOS loader while implementing a separate UEFI path | Firmware-level boot tests in virtual machines |
| UI framework | Evolve in-tree Aqua into the native DreamOS UI framework | Stable API, widget/layout/theme tests, no hosted runtime dependency |
| Naming | Staged MyOS → DreamOS migration | No unintended legacy product branding; ABI changes coordinated |
| Tests | Recover and classify historical tests; create maintained regression suite | Critical boot, filesystem, input, shell, and installer tests automated |
| Release | Reproducible artifacts, checksums, release notes, installation guide | All release gates in `docs/RELEASE_READINESS.md` pass |

## 5. Immediate implementation sequence

1. Preserve the current release baseline and work only on `work/dreamos-release-audit` or a child work branch.
2. Recover the removed test scripts from Git history into a non-shipping audit folder and classify them.
3. Build a complete legacy-identifier inventory, including source, scripts, documentation, generated names, and ABI symbols.
4. Define the authoritative kernel and target architecture for 1.0.0.
5. Formalize the Aqua UI framework interfaces before introducing any external framework.
6. Run clean Windows BIOS builds and boot tests; then establish Linux/macOS and Rust parity.
7. Implement x86-64 and UEFI as separately testable work packages.
8. Update README and release notes only after the actual supported platform matrix is proven.

## 6. Audit limitations

This review did not execute builds, run VirtualBox/QEMU, test physical hardware, validate the installer, or inspect every source line. No claim is made that the current branch is ready for a stable 1.0.0 release. The findings above are intended to prevent unsafe cleanup and to establish an evidence-based implementation order.
