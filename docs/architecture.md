# XAX Photos architecture

The target is a local Windows 11 photo library, viewer and non-destructive editor with a distinct Fluent interface built from genuine WinUI 3 controls. The native XAX graph owns application logic, platform calls and resource lifetimes. The Windows App SDK and Windows codecs supply operating system services.

## Module boundaries

| Module | Responsibility and dependencies |
| --- | --- |
| App and windows | Initialize the apartment and SDK, then own WinUI windows, dispatcher queues, navigation and activation. Route file and UI events to the gallery, viewer, editor or settings. |
| Gallery and index | Publish immutable pages of photo IDs and metadata to the virtualized gallery. Index selected roots in the background, reconcile file notifications and persist albums, favorites and recent history. Use file operations and the thumbnail cache. |
| Metadata and codecs | Discover available WIC decoders, retain frame timing and color profile information, and bound all decoded dimensions and pitches. Provide frame and thumbnail jobs to the viewer, cache and editor. |
| Viewer and graphics | Present color-managed frame tiles, maintain zoom and pan, and schedule adjacent images. Use Composition for presentation and native graphics for acceleration where supported. Keep a CPU path for decoding and processing. |
| Editor and processing | Keep an immutable sequence of edits over the original photo, with undo, redo, before/after and snapshot-based export. Use image bounds and orientation transforms, then color and neighborhood operations. |
| File operations and shell | Own pickers, Explorer actions, file associations, file activation, clipboard, printing and sharing. Make destructive operations explicit and route deletion through the Recycle Bin. |
| Cache and settings | Use separate memory and disk budgets, atomic replacement for durable settings and versioned cache entries. Index and cache writes have individual owners. |
| Accessibility and diagnostics | Use native automation peers, dynamic system theme and high contrast, focus order and keyboard commands. Surface HRESULTs and resumable local errors in context. Record diagnostics locally. |

## Data and ownership

A photo record identifies its originating root, path and file version and carries optional metadata, orientation and frame count. A frame owns a pixel buffer, color encoding, width, height, pitch and decoded byte count. An immutable edit snapshot refers to a source revision, crop, affine transform and ordered adjustments. Preview and export use the same snapshot. Ordinary export creates a new file. Overwrite requires an explicit action and a successful temporary-file write before replacement.

The UI apartment owns windows, WinRT controls, event registrations and presentation resources. A decode job owns its file and WIC handles, records the apartment they belong to and releases them there. Workers publish immutable buffers or metadata and transfer ownership only on successful delivery. Each UI request carries a generation and cancellation token. The dispatcher accepts only the latest generation before binding the resource and releases stale buffers. Clamp allocations against both task-level and process-level budgets before decoding. File traversal tracks directory identity, avoids following unapproved reparse points and reconciles updates by rescanning affected subtrees.

Use premultiplied surfaces at the compositor boundary and retain a straight-color working representation for edits. Apply EXIF orientation once, map viewport tiles back to source, transform the embedded profile into the editing space and publish appropriately tagged surfaces. The initial integer kernels cover an SDR subset. HDR and wide gamut require verified color-managed paths. Separate frame acquisition from paint so cancellation, decoding, indexing and export cannot block the UI thread.

## UI and packaging integration

Use checked ABI definitions derived from the selected Windows SDK and Windows App SDK metadata. The initial end-to-end gate is a WinUI 3 window created in `Application.Start`, UI-thread dispatch and at least one subscribed and revoked real WinRT event. That gate must establish activation, COM lifetime and callback ownership. After that, integrate the three photo views, system backdrops/theme and native file activation. Use signed x64 MSIX for distribution once a validated executable and framework dependency exist. Validate ARM64 only after XAX exposes a corresponding PE target. Keep default-app registration opt-in through Windows Settings.

## Implementation and release checklist

- [x] Verify the upstream checkout, exact seed and native editor availability.
- [x] Materialize and verify independent bounds, orientation and SDR processing kernels and their pre-build cases.
- [x] Author and verify WIC stream decoding, cached RGBA8 output, tile reads and COM cleanup from Windows SDK declarations.
- [x] Author and verify file stream acquisition, frame count, container and EXIF orientation metadata, the background worker, and the parent process and result reader functions.
- [x] Author and verify the bounded selection queue, generation-checked worker response, and genuine WinUI `Image` and `WriteableBitmap` presentation calls.
- [x] Implement an SDK-hosted WinUI picker and dispatcher path into the native viewer DLL with EXIF display transforms.
- [x] Build the x64 Debug viewer and exercise the live window with the PNG, orientation-6 TIFF and wide BMP fixtures.
- [ ] Establish SDK metadata-derived WinUI 3 ABI support, including delegate ownership and dispatch. [Upstream issue #474](https://github.com/MrxSiN/XAX/issues/474)
- [ ] Integrate decoding, rendering, gallery, editor, shell and settings.
- [ ] Audit every release feature, action, dependency, resource, ownership path and test before distribution.
- [ ] Build x64 debug and release, execute the tests, measure performance and validate signed installation and removal.

The [verification plan](verification.md) defines the acceptance cases and evidence requirements for the complete application and its test executables.
