# DreamOS — recovery and classification of historical tests

**Date:** 2026-12-08  
**Branch:** `work/dreamos-release-audit`  
**Purpose:** recover the intent of historical test tooling without restoring unsafe or obsolete scripts wholesale.

## 1. Evidence and limits

The release-readiness record states that the `release/dreamos-stable` line removed 39 legacy `test_*.ps1` and `mcp/*` scripts without classification, and that the scripts are recoverable from Git history around `e9a1cde` and earlier. The audit record also says the release branch currently has no maintained automated regression suite.

The current review inspected historical diffs and source excerpts for the scripts listed below. It did **not** recover and execute all 39 deleted files. Therefore this document is a verified partial classification, not a claim that the complete historical inventory is finished.

## 2. Classification

| Historical item | Observed purpose / evidence | Classification | Decision |
|---|---|---|---|
| `test_wtest.ps1` | Starts QEMU, connects to its TCP monitor, enters `wtest`, captures a screenshot; comments describe sector write/readback | Diagnostic + storage integration candidate | Do not restore unchanged. Hard-coded QEMU and project paths, fixed TCP port, and disk-write behavior require an isolated disposable disk image and configurable paths first |
| `test_cmd.ps1` | Drives console commands, including `play`, captures screenshots; waits for Snake GAME OVER | UI/command integration candidate | Preserve scenario; rewrite against current VM harness and assert observable results rather than relying only on screenshots |
| `test_dock.ps1` | QEMU mouse movement and desktop/dock screenshot scenario | UI input regression candidate | Preserve after removing hard-coded paths and making screen geometry explicit |
| `test_glass.ps1` | QEMU mouse/UI rendering scenario; contains incremental mouse movement helper | UI rendering/input regression candidate | Preserve; consolidate common QEMU helpers |
| `test_glass2.ps1` | Similar glass UI automation to `test_glass.ps1` | Duplicate/experiment pending diff review | Do not restore as a separate test until its unique assertion is identified |
| `test_mouse.ps1` | QEMU mouse input automation and screenshots | Input regression candidate | Preserve; assert pointer movement, clicks, and event delivery |
| `test_splash.ps1` | Captures repeated boot frames and checks serial output for splash timing | Boot/UI diagnostic and regression candidate | Preserve the serial assertions; screenshot burst is supplemental evidence |
| `mcp/myos-bench.mjs` | Historical zero-dependency MCP server controlling QEMU, snapshots, keyboard/mouse and serial | Developer diagnostic harness | Do not ship as an OS runtime dependency. Reintroduce only in a clearly isolated development-tools folder after security review |
| `mcp/_selftest.mjs` | Self-test for the MCP/QEMU harness: start, screenshot, click, serial, stop | Tooling self-test | Keep separate from OS regression tests; restore only alongside a reviewed harness |

## 3. Required test layout

The following layout is the proposed maintained destination. It is a plan, not a claim that all test files have already been implemented.

```text
tests/
  README.md
  host/
    build/
    image-layout/
  boot/
    bios/
    serial/
  kernel/
    memory/
    syscall/
    scheduler/
  storage/
    myfs/
    partition/
    install/
  input/
    keyboard/
    mouse/
  shell/
    desktop/
    widgets/
    windows/
  fixtures/
    disposable-disk/
tools/
  test-harness/
    qemu/
```

## 4. Safety and quality gates

1. Every test must accept a workspace or fixture path; no personal absolute paths.
2. Storage, partitioning, formatting, and installer tests must operate only on disposable image copies.
3. QEMU monitor sockets must bind to loopback, use an ephemeral or configurable port, and close reliably on success and failure.
4. Every test must return a non-zero exit code on failure and write a concise log.
5. Tests must distinguish a build failure, boot failure, timeout, assertion failure, and missing tool.
6. Screenshots are diagnostic artifacts, not the sole pass/fail signal where serial logs or state assertions are possible.
7. Test tool versions and VM parameters must be recorded with each run.
8. No legacy script is restored into the shipping image or normal build path.

## 5. Initial regression priorities

| Priority | Scenario | Minimum assertion |
|---|---|---|
| P0 | Clean BIOS build | All expected binaries/images are newly produced; no stale artifact is accepted |
| P0 | BIOS boot | Serial log reaches a stable shell-ready marker within timeout |
| P0 | MyFS read/write | Write and read back a file on a disposable disk; verify bytes and reboot persistence |
| P0 | Kernel/user boundary | Invalid user pointers and unauthorized privileged syscalls are rejected |
| P1 | Keyboard/mouse | Input events reach the shell and focus/click behavior is deterministic |
| P1 | Desktop startup | Shell initializes framebuffer and reaches desktop-ready state |
| P1 | Installer | Install to disposable target image and boot without install media |
| P2 | Aqua rendering | Fixed-resolution screenshot baselines plus clipping/layout assertions |
| P2 | Applications | Terminal, Files, Settings, Tasks and Snake smoke tests |

## 6. Decisions

- **Keep the test intent, not the old implementation.**
- Restore only scripts that have a unique, useful assertion and can be made deterministic.
- Treat old screenshot-only scripts as diagnostic until assertions are added.
- Do not restore the old MCP server until its command surface, process lifecycle, socket binding, and filesystem access are reviewed.
- Do not mark the test-recovery work package complete until all deleted files have been enumerated from Git history and individually classified.

## 7. Completion status

**Partial classification complete.** The listed historical scripts have a defensible disposition based on inspected diffs. The full set of 39 deleted paths has not yet been enumerated in this pass; this remains an explicit open item. No historical test has been restored or executed by this document.
