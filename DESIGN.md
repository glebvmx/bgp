# BGP-4 design

## First boundary

Accept a byte slice and a negotiated capability set. Return NeedMore, Invalid or one message with its consumed length. Start with the 19-byte common header, KEEPALIVE and OPEN. Validate type-specific sizes before slicing. Limit the initial profile to 4096 bytes and report unsupported extensions explicitly.

## Host interface

TCP supplies ordered bytes. After session validation and explicit import policy, a peer may submit route candidates to the RIB.

Represent each input explicitly and return a result or a classified error. Keep clocks, sockets and writes to the operating system outside the Qedran core. A malformed input must leave the caller's last accepted state intact.

## Integration

Classify malformed UPDATE attributes before applying any route change. Test IPv4 withdrawals and IPv6 MP_REACH separately. Keep peer state, policy and route selection separate from stream framing.

The current Qedran NOS static router has no dependency on this proposal. Record replay results and live interoperability separately before considering integration. See the [standards matrix](docs/RFC.md).
