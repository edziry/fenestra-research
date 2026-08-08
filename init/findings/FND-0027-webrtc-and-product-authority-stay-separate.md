# FND-0027: WebRTC transport and product authority stay separate

Status: complete
Scope disposition: retained external ecosystem evidence; implementation
recommendations deferred by ADR-0001
Questions: RQ-0032, RQ-0033, RQ-0050
Platform scope: WebRTC transport and application security boundary
Confidence: high

## Statement

A future selected WebRTC implementation should own RTP and RTCP, ICE, STUN and
TURN mechanics, DTLS-SRTP, packetization, pacing, congestion control, and loss
recovery. A future external media integration owns bounded raw-frame,
audio-frame, access-unit, and adaptation adapters. The application or service
owns signaling, user authentication, peer and session authorization,
capture-source authorization, TURN credential issuance, and trust policy.
Cryptographic channel authentication is not product authorization.

## Evidence

- SRC-0125 records the normative separation of application signaling, mandatory
  secure media transport, RTP and RTCP behavior, and congestion response.
- SRC-0123 and SRC-0124 document candidate implementations for the transport
  mechanics while leaving media encoding and product signaling outside.

## Analysis

Keeping product authority outside a replaceable transport prevents an adapter
from implicitly granting capture or session rights. Keeping protocol pacing and
congestion in one transport owner avoids an independent sender competing with
the WebRTC control loop. The external integration still needs a bounded bridge
from transport targets and recovery signals to capture and encoder controls.

## Counterevidence and limitations

- The RFCs do not prescribe Fenestra's internal module boundaries.
- An application can delegate signaling infrastructure or identity checks, but
  it remains responsible for the resulting authorization policy.
- TURN deployment, peer identity, signaling protocol, and credential lifecycle
  remain open product decisions.

## Architecture impact

- A future external goal must define separate transport-session and
  product-authorization interfaces.
- It should give one WebRTC adapter ownership of pacing and congestion control
  and bind capture or session authority to explicit application authorization.
