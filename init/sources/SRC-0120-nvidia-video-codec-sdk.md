# SRC-0120: NVIDIA Video Codec SDK and NVENC

Status: complete
Scope disposition: retained external ecosystem evidence; implementation
recommendations deferred by ADR-0001
Source tier: official vendor documentation and maintained sample source
Publisher: NVIDIA
Version: Video Codec SDK 13.1; samples commit aa3544dcea2fe63122e4feb83bf805ea40e58dbe
License: NVIDIA DesignWorks SDK terms; codec patent rights are not granted
Accessed: 2026-08-07
URLs:

- https://docs.nvidia.com/video-technologies/video-codec-sdk/13.1/index.html
- https://docs.nvidia.com/video-technologies/video-codec-sdk/13.1/nvenc-video-encoder-api-prog-guide/index.html
- https://docs.nvidia.com/video-technologies/video-codec-sdk/13.1/license/index.html
- https://github.com/NVIDIA/video-sdk-samples/tree/aa3544dcea2fe63122e4feb83bf805ea40e58dbe

## Relevance

NVENC is an optional NVIDIA-specific hardware encoder path for a future external
Windows and Linux media integration.

## Documented facts

- The API is loaded through the NVIDIA driver and provides runtime queries for
  supported codecs, input formats, rate-control features, dimensions, and other
  encoder capabilities.
- The documentation covers H.264, HEVC, and AV1 where supported by the GPU and
  driver.
- Applications can register and map supported external input resources. The
  documented resource paths include DirectX on Windows and CUDA on Windows and
  Linux, with additional platform-specific interoperability.
- The encoder can reconfigure selected settings such as bitrate, frame rate, and
  resolution within session constraints. Other settings require a new session,
  and resolution changes can require a forced IDR.
- Asynchronous encode output is documented for supported Windows configurations;
  Linux uses synchronous operation.
- Encoder rate control manages produced video bits. It is not a network
  congestion controller.
- The SDK license explicitly says that it does not grant patent rights that may
  be needed to implement or distribute video codecs.

## Inferences for a future external integration

- NVENC can be a vendor fast path behind the external integration's
  encoded-access-unit contract used by native and software fallbacks.
- Registered GPU resources reduce possible copies only when format, device,
  synchronization, and lifetime constraints line up end to end.

## Limitations

- Behavior and session limits vary by GPU generation, driver, OS, codec, and
  concurrent workload.
- A proprietary SDK and driver path needs explicit packaging, redistribution,
  update, and failure-policy review.
- This record does not establish codec patent clearance or legal authorization.
