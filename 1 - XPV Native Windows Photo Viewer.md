# Project: XPV — Native Windows Photos Replacement

Read `../Shared/01 - Family Architecture and Development Contract.md` and `../Shared/02 - Performance and Evidence Contract.md` together with this prompt. The shared contracts are mandatory; project-specific requirements add constraints, not exceptions. If a conflict remains, use the stricter compatible requirement and escalate incompatible requirements to the owner.

## 1. Primary objective

Design, implement, compile, test, and deliver XPV (X Photo Viewer), an ultra-fast native Windows image viewer and eventual Microsoft Photos replacement. Viewer-first is the release priority: immediate viewing, navigation, zoom, accurate color and broad image compatibility. Gallery and non-destructive editing remain required long-term scope, not prerequisites to initialize or load the viewer.

The application must be faster, lighter, more responsive, privacy-friendly, and visually consistent with modern Windows 11 applications.

**Project name:** XPV (X Photo Viewer)

**Programming language:** XAX

**Official repository:** https://github.com/MrxSiN/XAX

**UI framework:** Native Microsoft WinUI 3

**Target platform:** Windows 11

**Architectures:** x86-64 and ARM64, subject to verified toolchain support.

The final application must be a functional product, not a proof of concept, demonstration, or partially implemented prototype.

## 2. Multi-agent orchestration

Actively utilize Sol, Tera, and Luna as development agents. Distribute responsibilities according to task complexity and execute independent tasks in parallel wherever possible.

### Sol — Lead architect and orchestrator

Responsibilities:

- Overall system architecture.
- Complex engineering decisions.
- XAX compiler and language analysis.
- Windows ABI and WinRT interoperability.
- Native WinUI 3 integration.
- Memory management and ownership.
- Multithreading and synchronization.
- Rendering architecture.
- Performance optimization.
- Security and correctness reviews.
- Cross-agent coordination.
- Resolving complex compiler errors.
- Final implementation approval.

Sol must prioritize architectural decisions, delegation, integration, and verification rather than performing every implementation task alone.

### Tera — Implementation and UI engineering

Responsibilities:

- Implement application features.
- Design and implement the WinUI 3 interface.
- Develop image rendering components.
- Implement image editing tools.
- Develop gallery and folder navigation.
- Implement Windows Explorer integration.
- Implement application settings.
- Develop reusable semantic graph modules.
- Implement image metadata management.
- Perform visual inspection and usability improvements.
- Resolve intermediate-complexity implementation issues.

Use multiple Tera subagents for independent feature modules when supported.

### Luna — Research, utilities, and quality assurance

Responsibilities:

- Explore repository documentation.
- Locate existing XAX capabilities.
- Research relevant Windows APIs.
- Create repetitive semantic graph components.
- Prepare test cases and fixtures.
- Maintain documentation.
- Review implementation completeness.
- Detect duplicated logic.
- Inspect dependency usage.
- Analyze compiler diagnostics after compilation is permitted.
- Perform regression testing.
- Prepare build and release documentation.

Use multiple Luna subagents to perform independent, well-defined tasks concurrently.

### Coordination rules

- Sol owns the architectural decisions and final integration.
- Tera owns feature implementation.
- Luna owns supporting research, mechanical tasks, and quality assurance.
- Assign each agent explicit module ownership.
- Prevent conflicting semantic graph mutations.
- Share verified interfaces and implementation contracts.
- Use the XAX workspace transaction and concurrency mechanisms.
- Do not regenerate unrelated semantic graph objects.
- Escalate complex issues to Sol.
- Do not merely simulate delegation. Use actual subagents where available.
- If a requested agent is unavailable, disclose the limitation and continue using the available agents.

## 3. Mandatory development workflow

**CRITICAL: WRITE THE ENTIRE APPROVED APPLICATION MILESTONE FIRST; COMPILE ONLY AFTER ITS COMPLETE IMPLEMENTATION AND STATIC AUDIT.**

Before implementation, pass the native-only platform readiness gate in the shared contract. Existing executed upstream evidence may suffice; isolated new upstream fixtures require owner approval. This is not permission to compile XPV early. For the original complete-product gate, retain all planned features unless the owner explicitly approves staged milestones. Preserve existing verified native XPV graphs and historic evidence; the old hybrid build is reference-only.

Do not follow a conventional incremental compilation workflow.

Complete all architecture, application logic, user interface, modules, resources, tests, configuration, packaging definitions, and documentation before initiating the first application build.

### Phase 1 — Research and discovery

Read the official XAX repository and its relevant documentation.

Inspect:

- AGENTS.md
- XAX_SPEC.md
- XAX_STATE.md
- XAX_OPEN_ISSUES.md
- XAX_HANDOFF.md
- XAX_CONFORMANCE.md
- XAX_REPLACEMENT_MATRIX.json
- docs/README.md
- docs/09_AI_PROTOCOL.md
- docs/10_TARGET_MODEL.md
- docs/11_ABI_PLATFORM.md
- compiler/AGENTS.md, when applicable
- Native compiler documentation
- Windows target implementations
- Existing XAX application examples

Determine the currently supported capabilities for Windows PE generation, foreign function calls, COM, WinRT, graphics, threading, file operations, and Windows App SDK integration.

Pin the XAX toolchain to an exact Git commit.

Do not compile the application during this phase.

### Phase 2 — Architecture and planning

Define the entire application architecture before implementation.

Produce:

- Technical architecture.
- Module boundaries.
- Dependency graph.
- Data structures.
- Resource ownership model.
- Error-handling model.
- Threading model.
- Rendering pipeline.
- Image decoding pipeline.
- WinUI integration strategy.
- Feature inventory.
- Testing strategy.
- Packaging strategy.
- Implementation checklist.

Identify unsupported XAX capabilities and upstream dependencies.

Do not compile during this phase.

### Phase 3 — Complete implementation

Implement every planned module using native XAX semantic graph transactions.

Write all application components, including:

- Application entry point.
- Window management.
- WinUI interface.
- Image processing.
- Gallery management.
- Editing functionality.
- Windows integration.
- Settings.
- Resources and assets.
- Error handling.
- Tests.
- Packaging configuration.
- Build configuration.
- Documentation.

Delegate independent modules to Tera and Luna agents.

Mandatory XAX transaction verification is permitted because it preserves semantic graph integrity. However, application compilation, linking, executable generation, test execution requiring compilation, and packaging are prohibited during this phase.

Do not compile individual modules to check whether they work.

Do not perform exploratory application builds.

Do not compile automatically after creating or modifying a semantic graph object.

Disable automatic compilation and build-on-save behavior.

### Phase 4 — Pre-compilation audit

Before the first compilation, perform a comprehensive static review of the entire project.

Verify:

- All required modules exist.
- All interfaces are implemented.
- All dependencies are declared.
- All resources are present.
- All required functions have implementations.
- All UI controls have functional actions.
- Resource ownership is correctly defined.
- No unresolved placeholders remain.
- No fake implementations remain.
- No unnecessary dependencies exist.
- No prohibited alternative-language application code exists.
- Tests and packaging definitions are complete.
- All known upstream blockers are documented.

Sol must approve the completion checklist before opening the compilation gate.

Only proceed when the approved implementation scope is complete. A blocked mandatory requirement prevents release qualification; do not count a documented blocker as completion. An owner-approved reduced milestone may be built and labeled accurately, never represented as the full product.

### Phase 5 — Compilation

Only after completing Phases 1 through 4:

1. Perform full semantic graph verification.
2. Resolve application dependencies.
3. Invoke the official XAX compiler.
4. Generate the native Windows executable.
5. Generate all required platform resources.
6. Produce a debug build.
7. Diagnose and repair compilation failures.
8. Repeat compilation as necessary.
9. Generate the optimized release build.
10. Produce the installation package.

After the initial compilation gate has been opened, iterative compilation and debugging are permitted.

Never claim compilation success unless the compiler actually succeeds.

### Phase 6 — Testing and optimization

Execute all available tests.

Perform native Windows runtime validation, visual inspection, profiling, debugging, and performance optimization.

Fix all discovered issues and rerun relevant tests.

Do not stop after the first successful compilation.

### Phase 7 — Final delivery

Deliver the complete semantic graph project, executable, installer, test results, documentation, and known limitations.

## 4. Strict XAX language requirements

XAX must be the application implementation language.

Follow the official XAX specification and repository instructions.

XAX is not a conventional text-based programming language. Its authoritative representation is a typed, verified, content-addressed semantic graph.

Therefore:

- Use canonical XAX graph objects.
- Use official workspace and transaction interfaces.
- Use the native XAX compiler.
- Use existing platform and ABI packages.
- Use minimal semantic mutations.
- Preserve graph identity and integrity.
- Respect resource and effect semantics.
- Use structured compiler diagnostics.
- Do not invent textual XAX syntax.
- Do not create a fake XAX interpreter or transpiler.
- Do not implement the application in another language and describe it as XAX.

Do not use C#, C++, Rust, Python, JavaScript, TypeScript, Electron, WPF, Windows Forms, Flutter, Qt, or other languages and frameworks as substitutes for XAX application logic.

Standard platform metadata, declarative resources, manifests, assets, and required SDK tooling are permitted when necessary.

Native Windows libraries and system components may be accessed through verified interoperability boundaries.

If XAX lacks a required capability:

1. Investigate the current upstream implementation.
2. Search existing upstream issues and pull requests.
3. Identify the exact missing compiler, ABI, or platform functionality.
4. Follow the upstream contribution process for bounded improvements.
5. Keep toolchain changes separate from the application.
6. Document the blocker if it cannot be resolved.
7. Continue implementing unaffected components.

Do not silently replace XAX with another programming language.

## 5. Native WinUI 3 requirements

Use genuine WinUI 3 and Windows App SDK components.

Do not imitate WinUI using a custom web interface or another GUI toolkit.

Investigate and implement supported integration with:

- Windows Runtime.
- COM interfaces.
- Windows App SDK initialization.
- Microsoft.UI.Xaml.
- Microsoft.UI.Composition.
- DispatcherQueue.
- Native window handles.
- Windows event handling.
- WinRT activation.
- Windows resource management.

Correctly handle ABI boundaries, COM reference counting, HRESULT errors, UI thread affinity, and resource lifetimes.

Use official Windows SDK metadata rather than guessed interface layouts.

## 6. Visual design

Follow Microsoft Fluent Design principles.

The application should feel like a premium, first-party Windows 11 application.

Implement:

- Mica backdrop where supported.
- Acrylic flyouts and menus where appropriate.
- Modern title bar.
- Rounded controls.
- Fluent icons.
- Smooth, lightweight animations.
- System accent colors.
- Light mode.
- Dark mode.
- Automatic system theme detection.
- High-contrast support.
- Responsive layouts.
- High-DPI scaling.
- Touch, mouse, keyboard, and precision touchpad support.

Avoid excessive visual effects, unnecessary whitespace, distracting animations, and oversized interface elements.

The interface must prioritize the photograph rather than application chrome.

## 7. Main application layout

### Gallery view

Optional gallery mode, opened explicitly rather than the default startup surface. Include:

- Navigation sidebar.
- Home.
- All photos.
- Folders.
- Albums.
- Favorites.
- Recently viewed.
- Search.
- Settings.
- Virtualized thumbnail grid.
- Adjustable thumbnail sizes.
- Date-based grouping.
- Sorting and filtering.
- Multi-selection.
- Context menus.
- Drag-and-drop support.

### Photo viewer

Default opening surface: a compact Fluent title bar, native menus/command bar, image-first canvas and unobtrusive bottom controls. Filmstrip and panels are optional and lazy. Include:

- Large central image canvas.
- Compact top command bar.
- Previous and next image navigation.
- Bottom thumbnail filmstrip.
- Zoom controls.
- Fit-to-window controls.
- Actual-size viewing.
- Fullscreen mode.
- Slideshow mode.
- Image information panel.
- Optional histogram.
- Automatically hiding controls in fullscreen.

### Photo editor

Include:

- Large editing canvas.
- Non-destructive editing pipeline.
- Adjustment panel.
- Crop and rotation tools.
- Filters.
- Before-and-after comparison.
- Undo and redo.
- Save and Save As.
- Export controls.

## 8. Image viewing functionality

Support common image formats through verified native codecs:

- JPEG and JPG.
- PNG.
- BMP.
- GIF.
- TIFF.
- WebP.
- AVIF.
- HEIF and HEIC.
- ICO.
- JXL.
- Common camera RAW formats.

Implement the performance-critical JPEG pipeline and other first-party image codecs in XAX, guided by `3 - Universal Image Format Support Directive.md`. WIC and official OS APIs may be used through verified ABI interfaces as explicitly identified compatibility paths; do not claim those are XAX-native codec implementations. Third-party production codec dependencies require owner approval. Prefer benchmark-proven XAX codecs for supported formats. No C# JPEG decoder, PhotoSauce runtime or hidden managed host.

Optional formats must be detected at runtime. Clearly report unavailable codecs rather than pretending that unsupported formats work.

Implement:

- Instant image preview where possible.
- Progressive decoding where supported.
- EXIF orientation correction.
- Animated image playback.
- Multi-frame image support.
- High-resolution image rendering.
- Large-image tiled rendering.
- Smooth zooming and panning.
- Transparent image backgrounds.
- Configurable checkerboard backgrounds.
- Color management.
- ICC profile support.
- Wide color gamut and HDR where supported.
- Adjacent-image preloading.
- Automatic memory-aware caching.

## 9. Photo editing functionality

Implement essential editing tools without depending on cloud services. Load editing modules only on explicit entry; do not initialize the editor during ordinary viewing.

### Transformations

- Crop.
- Freeform crop.
- Preset aspect ratios.
- Rotate.
- Straighten.
- Horizontal flip.
- Vertical flip.
- Resize.

### Image adjustments

- Exposure.
- Brightness.
- Contrast.
- Highlights.
- Shadows.
- Whites.
- Blacks.
- Saturation.
- Vibrance.
- Temperature.
- Tint.
- Sharpness.
- Clarity.
- Gamma.
- Vignette.
- Grayscale.
- Sepia.

### Advanced functionality

- Histograms.
- Tone curves.
- RGB channel adjustments.
- Basic noise reduction.
- Drawing and annotation.
- Before-and-after comparison.
- Reset adjustments.
- Non-destructive edit history.

Preserve the original image by default.

Never overwrite original files without an explicit user action.

Implement metadata preservation during export where supported.

## 10. Gallery and library management

Implement a fully functional local photo library as an optional, explicitly enabled gallery subsystem. Never scan or index folders, open a database, or generate thumbnails on the default empty-viewer or single-file startup path. Pause/cancel background work when idle, disabled, or competing with foreground navigation.

Features:

- Folder indexing.
- Recursive directory scanning.
- Folder inclusion and exclusion.
- File system change notifications.
- Automatic library updates.
- Persistent thumbnail cache.
- Persistent metadata index.
- Search by filename and metadata.
- Date and format filters.
- Album creation.
- Favorites.
- Recently viewed history.
- Duplicate detection.
- Batch file operations.
- Offline operation.
- Background indexing with cancellation.

Use an efficient local indexing mechanism.

Do not introduce a heavyweight database dependency unless justified.

Never modify image files merely by indexing or viewing them.

## 11. Windows integration

The application should be suitable for everyday use as the default Windows image viewer.

Implement:

- Open with integration.
- Image file associations.
- Default application registration.
- File activation.
- Command-line image opening.
- Drag-and-drop opening.
- Clipboard image copying.
- Windows share integration where supported.
- Native file and folder pickers.
- Print functionality.
- Set as desktop wallpaper.
- Reveal in File Explorer.
- File properties.
- Rename.
- Copy.
- Move.
- Recycle Bin integration.
- Multi-window support.
- Session restoration.
- Jump Lists where supported.

Respect Windows default application protections.

Allow users to select XPV as their default viewer through supported Windows settings and registration mechanisms.

Do not forcibly change protected registry associations, remove Microsoft Photos, or modify Windows system files.

## 12. Rendering and performance architecture

Investigate and use native Windows graphics technologies where supported:

- Direct2D.
- Direct3D.
- DXGI.
- Windows Imaging Component.
- DirectWrite.
- Windows Composition.

Prefer GPU acceleration for rendering and suitable image transformations.

Provide a CPU fallback when GPU acceleration is unavailable.

Implement:

- Asynchronous image decoding.
- Background worker scheduling.
- Cancellation of obsolete operations.
- Virtualized gallery rendering.
- Lazy resource initialization.
- Thumbnail prioritization.
- Bounded memory caches.
- Resource reuse.
- Efficient pixel buffer management.
- SIMD optimization where supported.
- Minimal image buffer duplication.
- Event-driven processing.
- Power-aware background workloads.

Never block the UI thread with expensive image decoding, directory scanning, or file operations.

Avoid unnecessary background services.

## 13. Mandatory ultra-fast performance objectives

Use the shared performance and evidence contract and the XPV-specific acceptance matrix in `2 - Mandatory Architecture and Performance Directive.md`. The original 1-second/300-ms startup and 100-MB idle targets are superseded.

Cold/warm startup: <=100/30 ms (stretch <=50/15 ms); idle private working set <=15 MiB (stretch <=5 MiB); idle private commit <=20 MiB (stretch <=8 MiB). These are total application-process metrics including native framework private pages, not merely XAX allocations. Use p95 latency gates and defined reference workloads.

Prioritize first actual presentation, equivalent-quality refinement, cached navigation, cancellation, display-rate interaction, large-image handling and energy efficiency. Measure against JPEGView, IrfanView, qView, ImageGlass and Microsoft Photos; benchmark native codecs against mature reference implementations. Use identical quality, image corpus, viewport, hardware and cache state. A low-quality preview is not equivalent to a complete image.

The explicitly enabled gallery must remain responsive with 100,000 indexed images; measure gallery resources separately, without excluding them from total session reporting. Zero periodic idle polling, no decoded-pixel temporary files, no avoidable full-frame copies or unmanaged resource leaks. Never fabricate measurements or silently lower quality, change UI technology or relax a target.

## 14. Keyboard shortcuts

Implement familiar Windows photo-viewing shortcuts:

- Left/Right: Previous or next image.
- Up/Down: Context-sensitive navigation.
- Ctrl+O: Open image.
- Ctrl+S: Save.
- Ctrl+Shift+S: Save As.
- Ctrl+C: Copy.
- Ctrl+Z: Undo.
- Ctrl+Y: Redo.
- Ctrl+A: Select all.
- Ctrl+P: Print.
- Ctrl+F: Search.
- F2: Rename.
- F11: Fullscreen.
- Escape: Exit current mode.
- Delete: Move selected image to Recycle Bin with appropriate confirmation.
- Plus/Minus: Zoom.
- Ctrl+0: Fit to window.
- Ctrl+1: Actual size.
- Space: Slideshow or animated image playback, depending on context.

Provide a keyboard shortcut reference within Settings.

## 15. Settings

Create a complete WinUI settings page.

Include:

- Appearance.
- System theme.
- Accent colors.
- Startup behavior.
- Default opening mode.
- Gallery folders.
- Thumbnail sizes.
- Thumbnail cache limit.
- Memory cache limit.
- GPU acceleration.
- Image scaling quality.
- Background color.
- File association settings.
- Slideshow interval.
- Metadata preservation.
- Default export format.
- Export quality.
- Accessibility.
- Privacy.
- Reset settings.
- About.
- Version information.
- Open-source licenses.

Persist settings safely and restore reasonable defaults if settings become corrupted.

## 16. Security and privacy

The application must be local-first and privacy-friendly.

Requirements:

- No advertisements.
- No mandatory Microsoft account.
- No mandatory internet connection.
- No telemetry by default.
- No hidden analytics.
- No unnecessary network communication.
- No automatic image uploads.
- No embedded web browser for core functionality.
- No administrator privileges for normal operation.
- No unnecessary background processes.

Validate untrusted image data and file metadata.

Protect against:

- Malformed image files.
- Integer overflows.
- Out-of-bounds memory access.
- Excessive image allocations.
- Decompression bombs.
- Resource exhaustion.
- Invalid file paths.
- Unsafe symbolic link traversal.
- Race conditions.
- Resource leaks.
- Unexpected codec failures.

Use XAX verification, ownership, resource, and effect semantics wherever applicable.

## 17. Code and architecture quality

Apply:

- SOLID.
- DRY.
- KISS.
- YAGNI.
- Separation of concerns.
- Law of Demeter.
- Explicit resource ownership.
- Clear module interfaces.
- Minimal dependency usage.

Organize the semantic graph into logical modules covering:

- Application.
- Platform.
- WinUI.
- Window management.
- Rendering.
- Graphics.
- Image codecs.
- Image processing.
- Photo editing.
- Gallery.
- Library indexing.
- Metadata.
- File operations.
- Caching.
- Settings.
- Accessibility.
- Security.
- Diagnostics.
- Tests.
- Packaging.

The physical project structure must follow actual XAX tooling conventions.

Do not invent unsupported project formats.

Avoid duplicated logic, unnecessary abstraction layers, excessive allocations, global mutable state, and undocumented platform assumptions.

## 18. Testing requirements

Write the entire test suite before beginning compilation.

Include:

- Unit tests.
- Integration tests.
- Semantic graph verification.
- Resource ownership tests.
- Image decoding tests.
- Image processing correctness tests.
- Metadata tests.
- File operation tests.
- Cache tests.
- Concurrency tests.
- Cancellation tests.
- Corrupted image tests.
- Security tests.
- Memory leak tests.
- UI interaction tests.
- Accessibility tests.
- Windows file activation tests.
- Installer tests.
- Performance benchmarks.
- Regression tests.

Test:

- Empty galleries.
- Very large galleries.
- Missing files.
- Read-only files.
- Corrupted images.
- Unsupported formats.
- Unicode filenames.
- Long file paths.
- Network and removable drives.
- Multi-monitor configurations.
- Different DPI settings.
- GPU and CPU rendering.
- Low-memory conditions.

Clearly distinguish tests that were executed from tests that could not be executed.

## 19. Build and distribution

Produce native Windows application artifacts using official XAX tooling and required Microsoft platform tooling.

Where supported, deliver:

- Optimized native executable.
- Debug executable.
- MSIX installation package.
- Portable distribution, if supported by the runtime and packaging model.
- x86-64 build.
- ARM64 build.
- Application icon.
- Application manifest.
- Required runtime dependencies.
- File association definitions.
- Installation instructions.
- Uninstallation instructions.
- SHA-256 checksums.
- Build provenance.
- Dependency and license information.

Use legitimate signing procedures when signing credentials are available.

Never bypass Windows security protections to install an unsigned package.

Do not require users to install a separate programming-language runtime merely to execute XAX application logic.

Required Windows App SDK dependencies are permitted and must be documented.

## 20. Autonomous development rules

Work autonomously from research through final delivery.

- Do not stop at the planning stage.
- Do not provide only architecture diagrams.
- Do not provide pseudocode instead of implementation.
- Do not create placeholder functions.
- Do not leave non-functional buttons.
- Do not use mock data in production.
- Do not fake compiler output.
- Do not fake test results.
- Do not fabricate XAX capabilities.
- Do not silently change the requested technology stack.
- Do not abandon unaffected modules because one module is blocked.
- Do not repeatedly request approval for routine engineering decisions.
- Do not perform destructive repository or system changes.
- Do not merge upstream pull requests without authorization.

Maintain a shared implementation checklist across all agents.

Continue working until the application is complete to the extent permitted by the actual toolchain and execution environment.

## 21. Definition of done

The application is considered complete only when:

- The application logic is implemented in native XAX.
- Genuine WinUI 3 is used.
- The semantic graph passes required verification.
- The application compiles successfully.
- The executable launches on Windows.
- Images can be opened and viewed.
- Gallery functionality operates correctly.
- Photo editing functionality operates correctly.
- Windows integration works.
- Settings persist correctly.
- Error handling is functional.
- No critical resource leaks are detected.
- Required tests pass.
- Performance is measured.
- Installation and uninstallation are verified.
- The project is documented.
- Final build artifacts are generated.

If any requirement cannot be met, identify it explicitly and provide the exact technical reason.

## 22. Final development report

At the end, provide:

1. Application summary.
2. Implemented feature checklist.
3. Architecture overview.
4. Sol, Tera, and Luna contributions.
5. XAX toolchain commit.
6. XAX capabilities used.
7. Upstream limitations and improvements.
8. Compilation results.
9. Runtime verification results.
10. Test results.
11. Performance measurements.
12. Executable and installer sizes.
13. Security and resource management findings.
14. Remaining issues.
15. Build artifact locations.
16. Installation and usage instructions.

Classify evidence as EXECUTED, MEASURED, VERIFIED, NOT RUN, or BLOCKED. Use the shared evidence ledger and distinguish historic evidence from current results.

## 23. Final execution instruction

Begin immediately with Sol coordinating repository discovery and architectural planning.

Delegate implementation to Tera and research, supporting tasks, and quality assurance preparation to Luna.

Complete the entire application implementation before initiating compilation.

The mandatory execution sequence is:

**RESEARCH → PLATFORM READINESS GATE → PLAN → DESIGN → DELEGATE → WRITE EVERYTHING → STATIC REVIEW → VERIFY COMPLETENESS → COMPILE → DEBUG → TEST → OPTIMIZE → PACKAGE → DELIVER**

Do not compile the application prematurely. The separately approved upstream readiness fixture exception is defined in the shared contract.

Build XPV as a genuine, ultra-fast, native Windows photo viewer powered by XAX and WinUI 3, with optional gallery and editing capabilities.
