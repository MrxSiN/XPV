# X application family — mandatory architecture and development contract

## 1. Identity and scope

| Product | Name | Executable | Core responsibility |
|---|---|---|---|
| XPV | X Photo Viewer | XPV.exe | Ultra-fast image viewing; XAX image decoding and rendering; optional gallery/editor |
| XVP | X Video Player | XVP.exe | Ultra-fast audio/video player; established external DirectShow codecs and renderers |
| XCS | X Code Studio | XCS.exe | Ultra-fast native code editor and extensible development workbench |

Tagline: Native by design. Fast by architecture.

Use these product names consistently in current UI, packaging, manifests, executable names, documentation, tests, settings and diagnostics. Preserve historical product names in migration records and original evidence. Names are owner-selected working brands, not trademark-cleared; obtain clearance before public release. Do not claim affiliation with Microsoft, MPC-HC or other reference products. Use original icons and assets.

## 2. Non-negotiable production boundaries

- All first-party production application logic must be authored as canonical XAX semantic graphs and compiled directly into native machine code using the official XAX compiler. Verify graph provenance, target, ABI and compiler commit.
- Genuine Microsoft WinUI 3 and native Windows App SDK are mandatory for all three application shells. Use native Windows APIs and verified COM/WinRT bindings, not an imitation. A specialized native content surface is permitted within the genuine shell.
- No C#, .NET/CLR, managed JIT/GC, C/C++/Rust shims, Python/JS/TS application implementation, Electron, Chromium-based application shell, WPF, Qt, WinForms or foreign-language fallback to bypass a missing capability. No disguised managed bootstrap, helper process, transpiler or interpreter implementing application logic.
- Official OS/framework libraries are permitted. XVP may use independently installed K-Lite, LAV and approved external audio/video/subtitle filters. XPV uses native XAX codecs, with identified OS compatibility paths and only explicitly approved third-party codecs. XCS may invoke external compilers, Git, language servers, debuggers and other authorized developer tools; a general extension runtime or webview dependency requires owner approval. Do not confuse these dependency boundaries with a claim that every binary in a running session is authored in XAX.
- Development scripts, test/benchmark harnesses, installer metadata, assets and required compiler/SDK build tooling may use other languages. They must not carry production application logic. Document build-time vs. shipped vs. runtime-loaded dependencies.
- Preserve local-first operation; no required account, default telemetry, advertising, unsolicited network traffic, permanent background services or automatic installation of external software.

## 3. Native platform readiness — prerequisite, not an application build

Review https://github.com/MrxSiN/XAX and its AGENTS.md, specifications, state, conformance matrix, platform packages, compiler instructions and upstream issues. Pin the exact compiler commit and target after validating it. The known historical issue references #350 (concurrency), #474 (WinRT delegates), #468 (window registration), and for XCS #444–447 (GUI subsystem, ABI, callbacks, Unicode) are investigation starting points, not assertions about current issue status.

Require executed conformance evidence for the exact pinned revision and platform covering:

1. Native GUI PE entry, Windows App SDK bootstrap, genuine WinUI Application.Start, responsive window, event handlers, delegates, subscribe/unsubscribe, shutdown without CLR.
2. Correct Win32 callbacks, HWND class/child hosting where needed, native message dispatch, DPI/monitor transitions, focus, resize and fullscreen lifecycle.
3. COM/WinRT activation, ABI layout, vtables, HRESULTs, GUIDs, string/array ownership, reference counts, apartment initialization and marshaling or explicit apartment confinement.
4. Verified worker callbacks, shared state, synchronization, atomics, cancellation, resource ownership, bounded queues and event-driven notification. No unsafe thread termination.
5. Native UTF-8/UTF-16 conversions and filesystem paths, including invalid input, Unicode filenames and long paths.
6. Project-specific smoke evidence: XPV native decode-to-GPU presentation with a real image; XVP real external filter graph and first frame hosted inside genuine WinUI; XCS native text rendering, input/IME and accessibility interfaces on a genuine shell.

Use existing upstream evidence if it covers the exact capability and pinned revision. If evidence is insufficient, ask the owner once for permission to build/run isolated upstream conformance fixtures before application implementation. This is an explicit proposed exception to the write-everything-first application gate, not blanket permission to compile application modules. Without approval or sufficient evidence, mark dependent work BLOCKED. Do not assume issue closure equals complete support.

For blockers: locate existing issue, document minimal semantic reproduction, expected behavior and acceptance fixture; keep bounded compiler changes separate, follow upstream contribution rules, and never merge or change upstream without authorization. Continue unaffected design, tests and graph work only where contracts are stable. Never substitute another language or GUI stack. Preserve existing working native graphs and historical evidence; do not ship a hybrid fallback as the product.

## 4. Shared desktop platform

Create a reusable selectively linked XAX module package, not a mandatory service or heavyweight runtime. Reuse verified contracts for native WinUI bootstrap, Windows ABI metadata, COM/WinRT, delegates, window and input handling, DPI/theme, accessibility, pickers, filesystem operations, native event dispatch, synchronization, allocation accounting, logging, settings and benchmark instrumentation. Use stable module versions, explicit ownership and dependency direction. Each app remains independently installable, runnable and removable; no app loads unrelated engines. Share source-level graph modules where possible, avoid forcing a dynamic shared library just for reuse.

## 5. Visual and interaction contract

- Compact Fluent Windows 11 title bar, consistent typography, spacing, icons, focus indicators, native menus, command bars, flyouts, context menus and settings categories.
- Light, dark, system and high-contrast themes; keyboard-first shortcuts, mouse, touch where appropriate, screen reader semantics and per-monitor DPI. Accessibility cannot be disabled for speed.
- Content-first: XPV image canvas, XVP video surface, XCS editing workbench. Side panels and overlays lazy; optional Mica and restrained transitions, default simple opaque surface where practical. No splash-screen substitution for a responsive window, dashboards, promotional panels or unnecessary effects.
- XVP retains classic and modern compact playback modes. XCS uses a familiar code workbench, not the photo/video layout. XPV defaults to single-image viewing; optional gallery/editor modules are lazy.
- Test real composition, z-order, input/focus and airspace; do not assume WinUI overlays work on child HWND surfaces.

## 6. Development and agent coordination

Use actual Sol (architecture/integration), Tera (feature implementation) and Luna (research/QA) agents where supported. Disclose unavailable agents and redistribute responsibilities, never simulate delegation. Assign independent module ownership and reviewed ABI contracts; use official workspace transactions, avoid conflicting graph mutations, preserve graph identity and minimize diffs. Maintain a shared checklist with requirements, owner, graph/module ID, fixture, status, blockers and evidence.

Sequence: RESEARCH → NATIVE READINESS GATE → PLAN → DESIGN → DELEGATE → WRITE ENTIRE APPROVED SCOPE → STATIC AUDIT → VERIFY COMPLETENESS → COMPILE → DEBUG → TEST → OPTIMIZE → PACKAGE → DELIVER.

Keep the owner's write-everything-first rule for the application: no initial module builds, temporary application binaries, build-on-save, CI compilation, or compilation-dependent tests before the complete approved scope and static review. Graph transaction verification is allowed. Existing upstream conformance evidence and owner-approved isolated upstream readiness fixtures are the only pre-gate compilation exception. Existing historical binaries/tests may be inspected; do not rebuild the application before the gate. Scope staging is a recommendation requiring owner approval, not automatic permission to reduce scope. If no staged scope is approved, the full original specification remains the gate. After the gate, iterative builds and tests are permitted.

Pre-gate review: modules and interfaces implemented, real UI actions, ABI and ownership validated statically, no placeholders, tests and packaging written, dependencies declared, unsupported capabilities reported. A mandatory blocker prevents the affected release from being called complete. Sol approves the gate only with evidence; don't equate static verification with runtime correctness.

## 7. Reliability and release rules

Treat documents/media/metadata, external filters, extensions, workspaces and paths as untrusted. Validate lengths/offsets/allocations, bound workloads, use safe library loading, check errors, cancel obsolete work, avoid locks across external calls. Use event-driven processing, bounded caches, explicit resource ownership and zero periodic idle polling. Never hide external dependencies or silently alter required quality or capability to meet budgets.

Audit production binaries, manifests, import and delay-load tables, runtime-loaded modules, child processes, graph provenance and dependency licenses. External native components remain part of the process trust boundary; XAX verification does not prove their memory safety. Use original branding, comply with adapted source/assets licenses, and do not automatically alter global associations, filter merits, system files or install dependencies.

Deliver canonical graphs and transaction history, exact toolchain pin, debug/release artifacts, independent installer/portable build when supported, SHA-256, dependency inventory, license notices, install/uninstall evidence, reproducible tests and benchmark raw data. All unmet targets must be BLOCKED or failed, not marked complete. No destructive repository changes, remote renames or upstream merges without authorization. This document does not authorize any such actions.
