# Background WIC decoding

The parent functions are in [photo-wic-file-checks.xax](../graph/photo-wic-file-checks.xax). The worker process entry is in [photo-decode-worker.xax](../graph/photo-decode-worker.xax). Both graphs replay and pass native XAX semantic verification. The live WinUI smoke run exercised process launch, child execution and the viewer's memory-backed native result reader. The worker harness checked exact serialized TIFF and BMP pixels. [Runtime results](handoff.md#windows-x64-build-and-smoke-run)

The worker is one native Windows process per request. It initializes a COM multithreaded apartment, opens and decodes on that thread, and serializes only passive pixel bytes and metadata. It releases the source, bitmap, file handle and COM apartment before exiting. OS process completion is the boundary between writing and reading. This keeps WIC objects owned by the worker apartment and avoids a shared XAX-memory protocol. The worker runs with the caller's normal account privileges. [COM initialization](https://learn.microsoft.com/en-us/windows/win32/learnwin32/initializing-the-com-library)

## Parent process

All functions use an exclusive initialized 4096-byte borrowed page, comprising pointer, view and memory effect. Each returns an HRESULT and the borrowed page. Use separate pages for the launch descriptor and response reader.

| Function | Function CID |
| --- | --- |
| `worker_start` | `f681e1a9f9c403007d108ab4ab5b637ab1c3931d29d32c03e39264045857afb9` |
| `worker_poll` | `4726854a5fac9092f922178a3f9c1e74a9530cedbcd62f1f893ca16f32e8896a` |
| `worker_close` | `f8c99a05e69fe66286cf617c5964b70bea7794abfad8568c22e24ad2b5bc5442` |
| `worker_open_response` | `9f5959d9762d0a17b2be4934bc95e8abdf329e8d50f6749341941444e9b736fc` |
| `worker_read_response` | `a4559f0812a78f074ddea3fd9a67937646e3353baf03caab78e1c93ba5c85d40` |
| `worker_close_response` | `f320ad4f40a42aa25efd5a0f6286effb57a021d6f86a6d8f02738f57464d47a5` |

For `worker_start`, put the installed worker's trusted drive-rooted absolute image path at byte 256 and the writable command line at byte 1024, both UTF-16LE with a terminating zero. The buffers support up to 383 and 1535 code units respectively before the terminator. Prepare `PhotosXWorker "<source image>" "<new result file>"` using Windows argument quoting. Use a unique new result path in a private per-request directory. The launcher supplies the application path explicitly to `CreateProcessW`, uses `CREATE_NO_WINDOW`, and disables handle inheritance. It stores the owned process handle at offset 0 and closes the primary thread handle. Offset 16 retains that handle only if immediate close fails. [CreateProcessW](https://learn.microsoft.com/en-us/windows/win32/api/processthreadsapi/nf-processthreadsapi-createprocessw)

`worker_poll` calls `WaitForSingleObject` with timeout zero. `S_FALSE` means the job is still running. `S_OK` means it exited and the child exit code is at offset 8. Open the result only for exit code zero and a request that is still current. `worker_close` closes a completed process and any retained thread handle. An active process returns `HRESULT_FROM_WIN32(ERROR_BUSY)` and keeps its handle. The [viewer queue](viewer.md) wraps these functions and retires stale completions. The host owns dispatcher polling and private directory cleanup. [WaitForSingleObject](https://learn.microsoft.com/en-us/windows/win32/api/synchapi/nf-synchapi-waitforsingleobject) · [GetExitCodeProcess](https://learn.microsoft.com/en-us/windows/win32/api/processthreadsapi/nf-processthreadsapi-getexitcodeprocess)

## Worker output and reader

The worker accepts a source path up to 895 UTF-16 code units and an output path up to 1023. The launcher command-line capacity and Windows path rules also apply. It extracts frame zero with a 64 MiB decoded RGBA budget. The output uses `CreateFileW` with `CREATE_NEW`, so an existing file is preserved. A write failure attempts to mark the incomplete file for deletion before closing it. The caller discards failed results and cleans up any incomplete file left after failure or interruption. [CreateFileW](https://learn.microsoft.com/en-us/windows/win32/api/fileapi/nf-fileapi-createfilew) · [FILE_DISPOSITION_INFO](https://learn.microsoft.com/windows/win32/api/winbase/ns-winbase-file_disposition_info)

The response is a 48-byte header followed by tightly packed straight RGBA8 in source orientation. The worker writes full-width strips where they fit and horizontal row chunks for wider images.

| Offset | Value |
| --- | --- |
| 0 | Four ASCII bytes `PXR8` |
| 4 | Version `1` |
| 8, 12 | Width and height in pixels |
| 16, 20 | Tight stride and payload size in bytes |
| 24, 28 | EXIF orientation and frame count |
| 32–47 | WIC container GUID in Windows memory layout |
| 48 onward | Pixel payload |

Numeric header fields are little-endian 32-bit values. For `worker_open_response(budget, page)`, put the result path at offset 256 on a fresh page and initialize COM on the reader's thread. It checks the version, dimensions, orientation, frame count, pitch, caller budget and exact file size. It stores the owned stream at offset 0, remaining bytes at offset 8 and header at offset 16. `worker_read_response(maxBytes, page)` accepts `1…3968` and returns the count at offset 64 and data at offset 128. A valid exhausted stream returns `S_FALSE`. A failed or short read closes the owned stream and clears its descriptor. `worker_close_response` clears and releases a live descriptor. Read and upload scheduling still belong to the viewer. [ISequentialStream::Read](https://learn.microsoft.com/en-us/windows/win32/api/objidl/nf-objidl-isequentialstream-read)

The [worker harness](../tests/worker-runtime.ps1) passed on Windows x64. It covers Unicode paths, TIFF orientation, exact payloads including wide rows, source corruption and protection of an existing result. `verify.ps1` replays and verifies the graphs.
