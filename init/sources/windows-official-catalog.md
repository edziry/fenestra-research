# Windows official source catalog

Status: active
Source tier: official platform documentation
Publisher: Microsoft
Accessed: 2026-08-07

Each row is an independent source record. Version notes describe only what the
linked page documents; they are not a Fenestra support decision.

The Microsoft Learn pages are live documentation. This catalog is sufficient
for initial architecture discovery, but remains `active` until material pages
used by a support decision have a preserved source revision or content snapshot
plus exact Windows build evidence.

| ID | Area | Official source | Documented relevance |
| --- | --- | --- | --- |
| SRC-0005 | Event loop | [Messages and message queues](https://learn.microsoft.com/en-us/windows/win32/winmsg/about-messages-and-message-queues) | Thread message queues, message loop, default processing, reentrancy, and deadlock considerations |
| SRC-0006 | DPI | [Set default DPI awareness](https://learn.microsoft.com/en-us/windows/win32/hidpi/setting-the-default-dpi-awareness-for-a-process) | Process declaration and manifest guidance |
| SRC-0007 | DPI | [DPI awareness contexts](https://learn.microsoft.com/en-us/windows/win32/hidpi/dpi-awareness-context) | Process and thread DPI context model |
| SRC-0008 | DPI | [WM_DPICHANGED](https://learn.microsoft.com/en-us/windows/win32/hidpi/wm-dpichanged) | Per-window DPI change event and suggested rectangle |
| SRC-0009 | Transparency | [Window features and layered windows](https://learn.microsoft.com/en-us/windows/win32/winmsg/window-features#layered-windows) | Layered alpha, color key, painting, and hit-test behavior |
| SRC-0010 | Window styles | [Extended window styles](https://learn.microsoft.com/en-us/windows/win32/winmsg/extended-window-styles) | Transparent, no-activate, layered, tool, topmost-related style semantics |
| SRC-0011 | Hit testing | [WM_NCHITTEST](https://learn.microsoft.com/en-us/windows/win32/inputdev/wm-nchittest) | Hit-test results including same-thread `HTTRANSPARENT` continuation |
| SRC-0012 | Capture exclusion | [SetWindowDisplayAffinity](https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-setwindowdisplayaffinity) | Top-level own-process display affinity, version notes, and non-DRM limitation |
| SRC-0013 | DirectComposition | [CreateTargetForHwnd](https://learn.microsoft.com/en-us/windows/win32/api/dcomp/nf-dcomp-idcompositiondevice-createtargetforhwnd) | Attach a composition visual tree to an HWND |
| SRC-0014 | DirectComposition | [IDCompositionDevice::Commit](https://learn.microsoft.com/en-us/windows/win32/api/dcomp/nf-dcomp-idcompositiondevice-commit) | Commit batched composition changes |
| SRC-0015 | DXGI composition | [CreateSwapChainForComposition](https://learn.microsoft.com/en-us/windows/win32/api/dxgi1_2/nf-dxgi1_2-idxgifactory2-createswapchainforcomposition) | Composition swapchain requirements |
| SRC-0016 | Incremental present | [Present1](https://learn.microsoft.com/en-us/windows/win32/api/dxgi1_2/nf-dxgi1_2-idxgiswapchain1-present1) | Dirty rectangles and scroll metadata |
| SRC-0017 | Presentation | [DXGI flip-model guidance](https://learn.microsoft.com/en-us/windows/win32/direct3ddxgi/for-best-performance--use-dxgi-flip-model) | Flip-model presentation guidance and behavior |
| SRC-0018 | Graphics interop | [Direct2D and Direct3D interoperation](https://learn.microsoft.com/en-us/windows/win32/Direct2D/direct2d-and-direct3d-interoperation-overview) | DXGI surface interop and synchronization limitations |
| SRC-0019 | Text rendering | [DirectWrite custom rendering](https://learn.microsoft.com/en-us/windows/win32/directwrite/rendering-directwrite) | Text layout output through custom glyph-run and decoration rendering |
| SRC-0020 | Unified pointer | [WM_POINTERUPDATE](https://learn.microsoft.com/en-us/windows/win32/inputmsg/wm-pointerupdate) | Mouse, touch, pen pointer messages, coordinates, history, and capture |
| SRC-0021 | Raw input | [About Raw Input](https://learn.microsoft.com/en-us/windows/win32/inputdev/about-raw-input) | Physical device input and registration model |
| SRC-0022 | Text services | [TSF architecture](https://learn.microsoft.com/en-us/windows/win32/tsf/architecture) | Text service, application, manager, document, and context architecture |
| SRC-0023 | Text store | [ITextStoreACP2](https://learn.microsoft.com/en-us/windows/win32/api/textstor/nn-textstor-itextstoreacp2) | Application text store contract for text, selection, ranges, and geometry |
| SRC-0024 | Text locks | [TSF document locks](https://learn.microsoft.com/en-us/windows/win32/tsf/document-locks) | Lock lifetime, asynchronous request, and read/write upgrade behavior |
| SRC-0025 | Accessibility | [UI Automation providers](https://learn.microsoft.com/en-us/windows/win32/winauto/uiauto-providersoverview) | Provider responsibilities for custom and windowless controls |
| SRC-0026 | Accessibility | [UI Automation tree](https://learn.microsoft.com/en-us/windows/win32/winauto/uiauto-treeoverview) | Raw, control, and content views of the automation tree |
| SRC-0027 | Notifications | [App notifications overview](https://learn.microsoft.com/en-us/windows/apps/develop/notifications/app-notifications/) | Win32 app notification APIs, activation, and execution constraints |
| SRC-0028 | Identity | [Package identity overview](https://learn.microsoft.com/en-us/windows/apps/desktop/modernize/package-identity-overview) | Packaged and external-location identity options and capability differences |
| SRC-0029 | Modern capture | [Windows screen capture](https://learn.microsoft.com/en-us/windows/apps/develop/media-authoring-processing/screen-capture) | Windows.Graphics.Capture session, picker, D3D11 frames, and frame-pool lifecycle |
| SRC-0030 | Programmatic capture | [IGraphicsCaptureItemInterop](https://learn.microsoft.com/en-us/windows/win32/api/windows.graphics.capture.interop/nn-windows-graphics-capture-interop-igraphicscaptureiteminterop) | Create capture items for a window or monitor with version notes |
| SRC-0031 | Capture callbacks | [CreateFreeThreaded](https://learn.microsoft.com/en-us/uwp/api/windows.graphics.capture.direct3d11captureframepool.createfreethreaded) | Frame-pool callbacks without a DispatcherQueue and minimum version |
| SRC-0032 | Desktop capture | [Desktop Duplication API](https://learn.microsoft.com/en-us/windows/win32/direct3ddxgi/desktop-dup-api) | Per-output GPU frames, dirty and move rectangles, and cursor metadata |
| SRC-0033 | Desktop capture lifecycle | [AcquireNextFrame](https://learn.microsoft.com/en-us/windows/win32/api/dxgi1_2/nf-dxgi1_2-idxgioutputduplication-acquirenextframe) | Frame wait, timeout, and duplication invalidation errors |
| SRC-0034 | Audio capture | [WASAPI loopback recording](https://learn.microsoft.com/en-us/windows/win32/coreaudio/loopback-recording) | Endpoint mix capture, shared mode, protected content, and event behavior |
| SRC-0035 | Process audio | [Process loopback parameters](https://learn.microsoft.com/en-us/windows/win32/api/audioclientactivationparams/ns-audioclientactivationparams-audioclient_process_loopback_params) | Include or exclude a process tree from loopback capture |
| SRC-0036 | Shared D3D11 resources | [D3D11 resource miscellaneous flags](https://learn.microsoft.com/en-us/windows/win32/api/d3d11/ne-d3d11-d3d11_resource_misc_flag) | Shared resource, NT handle, keyed mutex, and cross-adapter flags |
| SRC-0037 | Shared handles | [IDXGIResource1::CreateSharedHandle](https://learn.microsoft.com/en-us/windows/win32/api/dxgi1_2/nf-dxgi1_2-idxgiresource1-createsharedhandle) | NT shared handle creation and access rights |
| SRC-0038 | Shared synchronization | [IDXGIKeyedMutex::AcquireSync](https://learn.microsoft.com/en-us/windows/win32/api/dxgi/nf-dxgi-idxgikeyedmutex-acquiresync) | Keyed mutex ownership protocol and failure behavior |
| SRC-0039 | Shared synchronization | [ID3D11Fence](https://learn.microsoft.com/en-us/windows/win32/api/d3d11_3/nn-d3d11_3-id3d11fence) | D3D11 fence sharing and synchronization |
| SRC-0040 | Encoder discovery | [MFTEnumEx](https://learn.microsoft.com/en-us/windows/win32/api/mfapi/nf-mfapi-mftenumex) | Synchronous, asynchronous, hardware, and local transform enumeration |
| SRC-0041 | Encoder GPU input | [Sink Writer D3D manager](https://learn.microsoft.com/en-us/windows/win32/medfound/mf-sink-writer-d3d-manager) | Pass a DXGI device manager to hardware-aware transforms |
| SRC-0042 | Encoder latency | [CODECAPI_AVLowLatencyMode](https://learn.microsoft.com/en-us/windows/win32/medfound/codecapi-avlowlatencymode) | Low-latency mode and frame-reordering tradeoff |
| SRC-0043 | D3D12 encoding | [D3D12 video encoding](https://learn.microsoft.com/en-us/windows-hardware/drivers/display/video-encoding-d3d12) | Driver model, codec, and version requirements for D3D12 encode |
| SRC-0044 | D3D12 capability query | [D3D12 video encoder support](https://learn.microsoft.com/en-us/windows/win32/api/d3d12video/ns-d3d12video-d3d12_feature_data_video_encoder_support) | Query a complete encoder configuration rather than isolated features |

## Limitations

- Microsoft documentation describes API contracts, not Fenestra performance or
  behavior on every GPU and execution context.
- Minimum-version statements must be captured from the exact linked revision when
  a product support decision is made.
- A row is not immutable merely because the catalog records an access date.
- Documentation does not replace tests for cross-process click-through,
  minimization, HDR, protected content, cross-adapter sharing, device loss, or
  encoder-internal copies.
