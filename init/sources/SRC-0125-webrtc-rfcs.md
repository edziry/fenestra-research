# SRC-0125: WebRTC transport and security requirements

Status: complete
Scope disposition: retained external ecosystem evidence; implementation
recommendations deferred by ADR-0001
Source tier: official Internet standards
Publisher: IETF
Versions: RFC 8825, RFC 8827, RFC 8834, and RFC 8836
License: IETF Trust Legal Provisions apply; these are not software dependencies
Accessed: 2026-08-07
URLs:

- https://www.rfc-editor.org/rfc/rfc8825.html
- https://www.rfc-editor.org/rfc/rfc8827.html
- https://www.rfc-editor.org/rfc/rfc8834.html
- https://www.rfc-editor.org/rfc/rfc8836.html

## Relevance

These standards bound the ownership of signaling, encrypted media transport,
RTP and RTCP behavior, and congestion response in a future external WebRTC
adapter.

## Documented facts

- RFC 8825 describes signaling as application-defined and outside the WebRTC
  protocol suite rather than prescribing one signaling protocol.
- RFC 8827 requires WebRTC media channels to use SRTP and SRTCP with the defined
  keying model and prohibits plain RTP and RTCP for WebRTC media.
- RFC 8834 requires RTP and RTCP behavior and requires endpoints to adapt media
  traffic. A circuit breaker is not a substitute for congestion control.
- RFC 8834 requires aggregate traffic from retransmission and forward error
  correction to remain under congestion control.
- RFC 8836 states congestion-control requirements for WebRTC media transports.

## Inferences for a future external integration

- The selected WebRTC engine should own protocol encryption, packetization,
  RTCP feedback, retransmission accounting, pacing, and congestion behavior.
- The application or service should own signaling, user authentication,
  authorization to capture sources and sessions, TURN credential policy, and
  peer trust decisions.
- The external application or media coordinator should own bounded raw and
  encoded queues, clock correlation, encoder control, fallback, and the adapter
  boundary between transport feedback and capture or encoder policy.

## Limitations

- The RFCs define interoperable requirements, not the future integration's
  internal module graph or a choice between str0m, webrtc-rs, GStreamer, or
  another stack.
- Encryption mechanics do not automatically authenticate an application user or
  authorize capture of a local source.
- These sources do not resolve codec patent, binary distribution, TURN service,
  signaling service, or deployment policy.
