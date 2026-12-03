# DreamOS Native UI Framework — Aqua Architecture

**Status:** Proposed architecture for DreamOS 1.0.0  
**Implementation baseline:** Existing freestanding C++ Ring 3 shell  
**Design language:** DreamOS Glass / Clean Silver Minimalism

## 1. Decision

DreamOS should formalize its existing Aqua UI toolkit as its native UI framework. The current shell is a freestanding Ring 3 binary with a custom syscall ABI and direct framebuffer rendering. A hosted desktop framework (Qt, GTK, SDL, Dear ImGui) would introduce runtime, libc, platform, and binary-size assumptions that the current environment does not provide.

This decision does not prohibit future third-party libraries. Any dependency must first demonstrate that it can be built for the target without relying on an unavailable hosted runtime.

## 2. Framework goals

- Reusable visual controls instead of app-specific drawing code.
- Consistent spacing, typography, color, radius, shadow, and motion rules.
- Resolution-aware layout and input handling.
- Clear separation between drawing, layout, widgets, windows, and applications.
- Deterministic behavior in a freestanding environment without exceptions, RTTI, heap assumptions, or floating point.
- A stable internal API so the kernel ABI and applications do not depend on rendering implementation details.

## 3. Layered architecture

| Layer | Responsibility | Existing source to evolve |
|---|---|---|
| Platform adapter | Framebuffer, screen metrics, keyboard/mouse events, syscall boundary | `s0b_syscalls.cpp`, `s1d_layout.cpp`, `s4_shims.cpp` |
| Graphics primitives | Pixels, lines, fills, clipping, color conversion, alpha blending | `s0_prelude.cpp`, `s1_ui.cpp` |
| Theme and assets | Design tokens, light/dark palettes, icons, typography | `s0_prelude.cpp`, `s1_ui.cpp`, asset include files |
| Layout engine | Insets, constraints, rows/columns, anchors, spacing, responsive placement | `s1d_layout.cpp` |
| Widget library | Button, label, icon, panel, text field, list, menu, toggle, dialog | New `shell/ui/widgets/` modules (incremental extraction) |
| Window system | Window lifecycle, focus, z-order, drag/resize, modal ownership | `s2_wm.cpp` |
| Compositor | Desktop frame, window layers, clipping, damage regions, cursor composition | `s11_compositor.cpp` |
| Event dispatcher | Normalize input, hit testing, focus routing, keyboard navigation | `s11_compositor.cpp`, `s12_main.cpp` |
| Application layer | Terminal, Files, Settings, Tasks, installer, About | `s3_console.cpp`, `s5_desktop.cpp`, `s6_apps.cpp`, `s9_installer.cpp` |

The existing source modules should remain in place until their dependencies and build order are mapped. Extraction into subdirectories is a later refactor, not a prerequisite for stabilizing the current build.

## 4. Core contracts

The framework should expose narrow internal interfaces. Names below are illustrative and must be reconciled with existing symbols before implementation.

### 4.1 Graphics context

- Screen width, height, pitch, and pixel format are supplied by the platform adapter.
- Drawing functions accept integer coordinates and explicit clipping bounds.
- Alpha uses a documented fixed-point range (for example 0–256).
- No UI module accesses kernel internals or performs raw disk operations.
- Drawing routines must safely clip negative and out-of-screen coordinates.

### 4.2 Theme tokens

Centralize:
- semantic colors: background, surface, elevated surface, text, secondary text, accent, border, focus, danger, success;
- geometry: spacing scale, control heights, corner radii, border widths;
- typography: font family/bitmap asset, sizes, weights, line heights;
- effects: shadow depth, glass opacity, highlight strength.

Applications must consume semantic tokens rather than hard-coded palette values wherever practical.

### 4.3 Layout

The initial layout engine should support:
- fixed and content-sized dimensions;
- minimum/maximum bounds;
- margins and padding;
- horizontal and vertical stacks;
- alignment and spacing;
- screen-safe insets;
- deterministic integer-only calculations.

A full CSS-like layout engine is explicitly out of scope for 1.0.0.

### 4.4 Widgets

Every reusable widget should define:
- initialization and destruction/reset behavior;
- bounds and visibility;
- enabled/disabled/focused/pressed states;
- drawing entry point;
- hit-test behavior;
- keyboard and pointer event handling;
- explicit ownership of any text or item buffer.

The first useful widget set is: label, button, icon button, panel, text field, list row, menu item, toggle, and dialog.

### 4.5 Window and event model

The window manager owns window identity, z-order, visibility, focus, and geometry. The compositor only draws visible layers. The event dispatcher routes normalized events to the focused or hit-tested widget/window. Applications should not duplicate global hit testing or focus rules.

## 5. Design-system rules

- Preserve DreamOS Glass as a visual language, but make transparency a controlled theme token rather than an arbitrary per-widget value.
- Use a restrained Clean Silver palette with readable contrast.
- Keep shadows and blur-like effects inexpensive; the current framebuffer renderer should prefer fixed-point blending and bounded pixel loops.
- Support a light and dark palette through tokens, not duplicate drawing implementations.
- Maintain keyboard access for all primary desktop actions; pointer interaction is not the only input path.
- Keep text and controls legible at the minimum supported framebuffer resolution.

## 6. Performance and safety constraints

- No dynamic allocation in hot drawing loops.
- No floating-point math in UI rendering.
- Every drawing operation must clip to framebuffer bounds.
- Avoid full-screen redraws for small changes where a bounded redraw is practical.
- Do not let widgets invoke privileged syscalls directly; use the existing shell syscall adapter.
- Validate text lengths and list capacities before rendering.
- Keep the framework independent of the selected kernel language; the shell talks to the kernel only through the documented ABI.

## 7. Incremental implementation plan

1. **Inventory:** map existing drawing functions, globals, and module dependencies.
2. **Tokenization:** centralize palette, spacing, radii, typography, and effects without changing appearance.
3. **Contracts:** introduce common geometry, graphics context, and event types.
4. **Widgets:** extract one reusable control at a time, beginning with button and panel.
5. **Layout:** add stack and constraint helpers; migrate one application as a reference.
6. **Windowing:** formalize focus, z-order, hit testing, and modal behavior.
7. **Compositor:** add bounded redraw/damage tracking only after correctness tests exist.
8. **Acceptance:** compare screenshots at fixed resolutions and run keyboard/mouse interaction tests.

## 8. Acceptance criteria

- Existing desktop appearance remains functionally equivalent after token extraction.
- All primary actions are keyboard- and pointer-accessible.
- No out-of-bounds framebuffer writes are detected in the test harness.
- Layout remains within screen bounds at each supported resolution.
- Widget states are visually consistent across applications.
- UI code compiles in the freestanding build with the project's current compiler flags.
- No new hosted runtime dependency is introduced.
- The framework does not change the kernel/shell syscall ABI.

## 9. Explicit non-goals for 1.0.0

- Full web-browser DOM/CSS engine.
- GPU-accelerated compositing.
- Arbitrary third-party desktop application ABI.
- Qt/GTK compatibility.
- Full accessibility API comparable to mature desktop operating systems.
- Mandatory blur shaders or floating-point rendering.
