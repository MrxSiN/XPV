# Windows platform findings

The local XAX checkout matched upstream `main` at the commit in the [toolchain pin](../xax-toolchain.json). The SHA-256 of the checked-in Windows compiler seed matched the validated release 0060-2 record. This host has the Windows 11 SDK 10.0.26100 WIC headers and x64 Windows App Runtime packages installed. [XAX release records](https://github.com/MrxSiN/XAX/blob/8960ccc8f9a7adab113817bbdb0a40e1407d5611/compiler/bootstrap/RELEASES)

| Requirement | Status at the pin |
| --- | --- |
| Native Windows PE generation | The pinned x64 seed built the PhotosX viewer DLL, decode worker and viewer check executable. The SDK host loaded the DLL and displayed the three fixtures on native Windows. [Runtime results](handoff.md#windows-x64-build-and-smoke-run) |
| COM consumption | The documented `win64-c` COM declarations call a vtable slot of a foreign interface handle. Upstream records Windows DXGI coverage. PhotosX's [WIC decode and tile-copy graph](wic.md) passed native semantic verification and awaits runtime validation. |
| Callback entry | `win64-c` exposes an XAX function address. `win64-c-effect` adds non-memory effects for entry functions such as a WNDPROC. The upstream fixture uses a predefined Win32 window class and OS-managed state. |
| WinRT and WinUI 3 | Supported since release 0060. A native XAX program starts WinUI 3, creates windows and handles events through delegates it builds itself ([ADR-518](https://github.com/MrxSiN/XAX/blob/8960ccc8f9a7adab113817bbdb0a40e1407d5611/XAX_DECISIONS.md)). XPV uses this for its whole window. [Results](handoff.md#move-to-xax-release-0060-2026-12-25) |
| Verified concurrent ownership | `BLOCKED` for claims that the verifier checks cross-thread ownership, races or deadlock. Upstream #350 tracks the thread and shared-memory model. |
| Windows ARM64 PE | `BLOCKED`. The platform matrix has x64 Windows PE and AArch64 targets for other environments. It has no native Windows ARM64 PE target. |

The [Windows ABI specification](https://github.com/MrxSiN/XAX/blob/8960ccc8f9a7adab113817bbdb0a40e1407d5611/docs/11_ABI_PLATFORM.md#175-win64-callbacks-and-thread-handles), [COM specification](https://github.com/MrxSiN/XAX/blob/8960ccc8f9a7adab113817bbdb0a40e1407d5611/XAX_SPEC.md#219h-windows-x86-64-hosted-profile-dlls-imports-com), [concurrency issue](https://github.com/MrxSiN/XAX/issues/350) and [platform matrix](https://github.com/MrxSiN/XAX/blob/8960ccc8f9a7adab113817bbdb0a40e1407d5611/XAX_REPLACEMENT_MATRIX.json) record the upstream scope.

## Native XAX WinUI delegates

`Microsoft.UI.Xaml.Application.Start` takes an `ApplicationInitializationCallback` and runs the application's message pump. A WinRT delegate is a COM object with the SDK-defined IID, a vtable and reference counting, and it must stay valid for as long as the host holds it. XAX release 0060 documents how a program builds one. [Microsoft Application.Start](https://learn.microsoft.com/en-us/windows/windows-app-sdk/api/winrt/microsoft.ui.xaml.application.start) · [WinRT delegate issue, closed](https://github.com/MrxSiN/XAX/issues/474) · [Windows ABI specification](https://github.com/MrxSiN/XAX/blob/8960ccc8f9a7adab113817bbdb0a40e1407d5611/docs/11_ABI_PLATFORM.md)

The verifier does not check COM reference counts or raw memory copies, so tests must cover balanced `AddRef` and `Release`, normal exit and startup failure. An unpackaged program initializes the Windows App SDK before any XAML call and shuts it down after XAML and its delegates are released. [Windows App SDK initialization](https://learn.microsoft.com/en-us/windows/apps/windows-app-sdk/use-windows-app-sdk-run-time)

## Codec work

WIC decoding uses a separate outbound COM path. The [WIC graph](wic.md) opens read-only file streams, checks HRESULT before consuming an output handle, checks decoded dimensions and byte budget, reads frame count, container and orientation metadata, materializes a cached RGBA bitmap, bounds tile copies and releases acquired references. The separate [worker graph](background-decoding.md) keeps WIC and its buffers in one process and returns pixel data through a checked file response. ICC profiles, other EXIF fields, animation timing and export remain to be integrated. [Microsoft WIC decoder workflow](https://learn.microsoft.com/en-us/windows/win32/wic/-wic-decoder-howto-createusingfilename)
