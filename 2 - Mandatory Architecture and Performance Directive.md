# XPV — Mandatory Architecture and Performance Directive

Read `../Shared/01 - Family Architecture and Development Contract.md` and `../Shared/02 - Performance and Evidence Contract.md` together with this prompt. The shared contracts are mandatory; project-specific requirements add constraints, not exceptions. If a conflict remains, use the stricter compatible requirement and escalate incompatible requirements to the owner.

## Objective

Build XPV as an ultra-fast, lightweight Windows photo viewer implemented entirely in XAX. XPV must demonstrate the practical viability and performance potential of XAX as a native application programming language.

XPV is not a hybrid application and must not become one.

## Language requirements

All production application logic must be authored as canonical XAX semantic graphs and compiled directly using the native XAX compiler.

Prohibited production dependencies and implementation paths include:

- C# and .NET
- CLR, JIT and managed garbage collection
- C or C++ application shims
- Rust or other foreign-language application implementations
- Foreign-language fallback implementations introduced to circumvent XAX limitations

Official operating-system APIs and platform libraries are permitted through verified XAX ABI bindings. Third-party codec dependencies require explicit approval.

## Correct the existing architecture

Replace all production C# implementation in the existing PhotosX project (now XPV) with XAX, including startup, UI lifecycle, file operations, JPEG decoding, caching, scheduling, memory management and rendering.

Preserve existing verified XAX graphs and correctness evidence wherever applicable.

The existing hybrid application may be retained separately as a regression reference, but it must not be shipped as the XAX-native product.

## Compiler blockers

When a required capability is missing from XAX:

1. Inspect the latest upstream specification and implementation.
2. Identify the precise missing semantic, ABI or compiler capability.
3. Search upstream for an existing issue.
4. Document a minimal reproducible graph and acceptance fixture.
5. Resolve the capability through an upstream XAX implementation or report the component as blocked.
6. Verify the solution using the native compiler.
7. Pin the validated compiler revision.

Never silently substitute another programming language to bypass a compiler limitation.

## Performance requirements

The shared budgets apply. Additional XPV p95 release targets and stretch goals on the pinned reference corpus:

| Metric | Mandatory | Stretch |
|---|---:|---:|
| Cold launch with ordinary JPEG to first presented preview | <=150 ms | <=75 ms |
| Warm launch with ordinary JPEG to first presented preview | <=60 ms | <=30 ms |
| 2 MP JPEG decode, agreed output | <=5 ms | <=2 ms |
| 12 MP JPEG screen-sized decode | <=20 ms | <=8 ms |
| 24 MP JPEG screen-sized decode | <=35 ms | <=15 ms |
| 48 MP JPEG screen-sized decode | <=60 ms | <=25 ms |
| ~198 MP progressive JPEG first preview | <=50 ms | <=20 ms |
| ~198 MP JPEG equivalent-quality screen refinement | <=500 ms | <=200 ms |
| Cached image or preloaded adjacent image CPU submission | <=1 ms | <=200 us |
| Logical request invalidation | <=100 us | <=50 us |
| Cancellation at an application-owned bounded checkpoint | <=5 ms | <=1 ms |
| In-memory signature detection / dispatch (each) | <=5 us | <=2 us |
| Warm codec initialization | <=100 us | <=50 us |
| Common bounded header parsing | <=50 us | <=20 us |
| Cached lookup | <=10 us | <=5 us |
| Native GPU-path avoidable full-frame copies | 0 | 0 |
| Temporary decoded-pixel files | 0 | 0 |

Measure decode-only, first preview, final-quality output, CPU submission and actual visible presentation independently. Pin input encoding, dimensions, bit depth, color profile, output dimensions, scaling algorithm, cache state, thread count and quality tolerance. Use a bounded representative corpus, not just a favorable file. Never substitute DC-only previews for required detail or color accuracy. A missed budget blocks performance qualification unless the owner approves a documented exception.

## Rendering and architecture

Use explicit ownership, bounded allocations, event-driven scheduling, persistent workers where appropriate and native GPU presentation.

Eliminate avoidable memory copies, process creation, temporary disk I/O and unnecessary synchronization.

Genuine WinUI 3 is mandatory for the application shell. Use native Direct2D/Direct3D/DXGI for the image surface through verified interoperability. Do not substitute a Win32-only shell. Benchmark framework costs rather than concealing them.

Progressive previews must not silently replace higher-quality final images.

## Competitive performance

Benchmark against JPEGView, IrfanView, qView, ImageGlass and Microsoft Photos.

Benchmark the XAX JPEG implementation against libjpeg-turbo.

Use equivalent image quality, identical hardware and reproducible test conditions. Record median, p95 and p99 latency, peak memory, CPU usage, GPU allocations and actual presentation timing.

Target at least 20% lower latency than the fastest equivalent competitor on the primary viewing workloads.

## Completion criteria

XPV must be a complete, usable, native XAX application with verified semantic transaction history and independently reproducible performance evidence.

Pursue XAX R5 application completeness and contribute evidence toward R6 performance leadership.

A hybrid implementation, an unverified native executable, or a viewer that achieves speed through reduced correctness is not an acceptable completed deliverable.

## Existing project migration and release staging

- Preserve PhotosX's existing verified XAX graphs, transaction replay, native worker, geometry, EXIF and pixel-operation tests as historical baseline evidence. Record old hashes and compiler revisions before migration.
- Replace C# startup, UI lifecycle, JPEG DC parsing, PhotoSauce integration, scheduling, cache and bitmap presentation with verified XAX modules. No production C# or .NET runtime.
- Native readiness first; then core viewer; then broader formats; then owner-approved gallery/editor release milestones. Do not ship the hybrid reference as XPV.
- Enforce bounds before allocation, including progressive JPEG component grids; cancel CPU-heavy scan and rendering loops, bound cleanup retry, scale large non-JPEG images, and reject stale frame publication. Use persistent workers or direct ownership transfer where verified; do not force-terminate in-process threads.
