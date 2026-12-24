# X application family — performance and evidence contract

## 1. Shared release budgets

Aggressive owner-requested targets, not measured results or guarantees. Use p95 as the timed workload acceptance gate, median and p99 also reported. Stretch is optional research. Retain genuine WinUI 3 even if its overhead exceeds a budget; only the owner may approve a documented exception. Missed mandatory budgets block performance qualification.

| Metric | Mandatory | Stretch |
|---|---:|---:|
| Cold process launch to visible responsive empty window | <=100 ms | <=50 ms |
| Warm new-process launch to visible responsive empty window | <=30 ms | <=15 ms |
| Empty idle private working set, total application process tree | <=15 MiB | <=5 MiB |
| Empty idle private committed memory, total application process tree | <=20 MiB | <=8 MiB |
| Application-owned executable code across production binaries | <=512 KiB | <=128 KiB |
| Application-owned installed core distribution | <=2 MiB | <=512 KiB |
| Input processing CPU time | <=200 us | <=100 us |
| Application-owned command dispatch CPU time | <=100 us | <=50 us |
| CPU-side UI frame submission when UI changes | <=500 us | <=200 us |
| Normal idle shutdown to process exit | <=20 ms | <=5 ms |
| Managed application runtime, managed JIT or GC | 0 | 0 |
| Periodic idle polling and idle background work | 0 | 0 |
| Avoidable allocations and unnecessary copies on hot paths | 0 | 0 |
| Resource leaks and persistent growth after warmup | 0 | 0 |

Core distribution excludes separately installed OS/framework/external dependencies, never hides their size. Report all application-owned binaries, optional modules, installer sizes, dependency download and installed size separately. Report total session CPU, memory and power, not just core metrics. Use native display refresh rate where supported for interactive scrolling/zoom/pan. No artificial 60 FPS cap or constant redraw when static. Video must preserve intended frame cadence, not be forced to render UI at video rate.

## 2. Freeze the benchmark protocol before optimizing

Record CPU, cores, clocks/power profile, RAM, storage, Windows build, Windows App SDK version, GPU/driver, display resolution/refresh/HDR, antivirus configuration, external tool versions, exact app/compiler commits and build flags. Do not disable normal protections solely to improve numbers. Select a representative, versioned corpus with content hashes and legal test sources, documented output equivalence and tolerance. Define mandatory primary workloads before observing results; no cherry-picking.

Separate cold filesystem-cache/new process, warm filesystem-cache/new process, already-running app, cached content and first-ever install/initialization. Describe exact cache preparation and reboot strategy; do not call a new process alone a cold-cache test. Measure on otherwise comparable stable systems; interleave competitor runs and report sample counts, raw timings, median/p95/p99, variance/uncertainty and failures. Aim for at least 100 repetitions for warm micro/latency workloads and sufficient independent cold runs to estimate p95; label p99 as weak evidence for small samples. Record outliers rather than silently dropping them. Use release builds, identical workloads, no instrumentation that materially distorts timings without reporting it.

Start at a common external event (process launch or input), distinguish input dequeue, command submission, first paint/frame, ready for interaction, actual presentation and final equivalent-quality output. Use high-resolution monotonic clocks, ETW/PresentMon or other validated presentation instrumentation; use high-speed display capture if actual photon timing is required. A property assignment, successful COM call, command acknowledgement or splash window is not proof of actual display.

Memory: report private commit and private working set distinctly, total working set and shared pages, process tree including helpers, GPU dedicated/shared allocations, caches and peak values; avoid double-counting shared physical pages. Empty idle excludes active content, not framework initialization. Also measure loaded idle, active and stress sessions. CPU: report core-normalized time (one logical core = 100%), total CPU time, idle wakeups, disk I/O and GPU utilization. Energy: measure joules per equivalent workload or average watts during fixed-duration playback, with display/device settings fixed; report measurement method and baseline. Track stability with handle/allocation trends, not just one snapshot.

## 3. Competitive and correctness gates

Target at least 20% lower p95 latency (<=0.8x) than the fastest equivalent competitor for agreed primary application-controlled workloads; stretch <=0.5x. Report per-workload ratios and regressions, not a cherry-picked aggregate. Require a meaningful difference outside measurement uncertainty. For shared external decoding/rendering components target parity and no additional player-induced overhead. Compare same-stack XVP against MPC-HC and report unlike backends separately. Do not equate low quality, omitted features, smaller buffers or approximate results to equivalent work.

XPV: JPEGView, IrfanView, qView, ImageGlass, Microsoft Photos and codec references. XVP: MPC-HC, MPC-BE, PotPlayer, mpv, VLC, plus Windows player where useful. XCS: VS Code, VSCodium, Sublime Text, Notepad++, Zed, and equivalent text workloads in Helix/Neovim. Match versions/platform availability and note unsupported comparator cases.

Verify correctness, security, accessible behavior, full release functionality and stable ownership before performance qualification. Test malformed inputs and cancellation, repeated open/close, long-running use, fault handling and recovery. New features must not silently regress the established baseline. No target is automatically waived by framework limitations or external delays. Show profiles, separate attribution and request owner decision.

## 4. Evidence ledger and final report

For every requirement record ID, target, exact revision, test command/fixture, environment, raw artifact path/hash, status and result. Use EXECUTED for a real run (pass/fail separately), MEASURED for actual numerical data, VERIFIED for documented static/conformance evidence with scope, NOT RUN for unexecuted checks, BLOCKED with reason and upstream link. Static verification is not a runtime pass. Never fabricate logs, tests or benchmark values or treat historical results as current.

Report failed targets, unresolved compiler gaps, exceptions requiring owner approval, measured vs. estimated values, old vs. new evidence, feature compatibility, security findings, dependency licensing, binaries and install/uninstall results. Include both app-owned and total runtime footprint. Report XAX R5/R6 contribution evidence according to the current official replacement criteria; no automatic R5/R6 claim just because an executable runs or wins one benchmark.
