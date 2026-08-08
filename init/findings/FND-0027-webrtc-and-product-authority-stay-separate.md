# FND-0027: WebRTC transport and product authority stay separate

Status: complete
Questions: RQ-0032, RQ-0033, RQ-0034, RQ-0035, RQ-0050
Platform scope: WebRTC transport and application security boundary
Confidence: high

## Statement

The selected WebRTC implementation should own RTP and RTCP, ICE, STUN and TURN
mechanics, DTLS-SRTP, packetization, pacing, congestion control, and loss
recovery. Fenestra owns bounded raw-frame, audio-frame, access-unit, and
adaptation adapters. The application or service owns signaling, user
authentication, peer and session authorization, capture-source authorization,
TURN credential issuance, and trust policy. Cryptographic channel authentication
is not product authorization.

## Evidence

- SRC-0125 records the normative separation of application signaling, mandatory
  secure media transport, RTP and RTCP behavior, and congestion response.
- SRC-0123 and SRC-0124 document candidate implementations for the transport
  mechanics while leaving media encoding and product signaling outside.

## Analysis

Keeping product authority outside a replaceable transport prevents an adapter
from implicitly granting capture or session rights. Keeping protocol pacing and
congestion in one transport owner avoids an independent Fenestra sender
competing with the WebRTC control loop. Fenestra still needs a bounded bridge
from transport targets and recovery signals to capture and encoder controls.

## Counterevidence and limitations

- The RFCs do not prescribe Fenestra's internal module boundaries.
- An application can delegate signaling infrastructure or identity checks, but
  it remains responsible for the resulting authorization policy.
- TURN deployment, peer identity, signaling protocol, and credential lifecycle
  remain open product decisions.

## Architecture impact

- Define separate transport-session and product-authorization interfaces.
- Give one WebRTC adapter ownership of pacing and congestion control.
- Bind capture start, source changes, remote control, and session continuation to
  explicit application authorization.
