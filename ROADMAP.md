# BGP-4 roadmap

**Planning stage.** Start from an empty protocol implementation in this repository. Do not import another implementation, its test results or its proof status. The [design](DESIGN.md) separates the decoder from the session and routing policy. Each stage below needs its own reviewed evidence.

## 0.1.0 target · one message at a time

1. [ ] **Write the fixtures first.** Use the [KEEPALIVE cases](HANDOFF.md) below and [RFC 4271, sections 4.1 and 4.4](https://www.rfc-editor.org/rfc/rfc4271.html#section-4.1). Record the expected result before implementing the decoder.
2. [ ] **Decode the common header and KEEPALIVE in Qedran.** Return one frame and its consumed length, a request for more bytes, or a classified rejection. Validate the marker, length and type before reading the body. Enforce the initial 4096-byte limit even if the input buffer holds more than one frame.
3. [ ] **Add OPEN.** Check the fixed fields and every optional parameter boundary. Test a truncated parameter, a parameter that crosses the declared frame end and an unsupported capability. Document which decisions belong to session negotiation.
4. [ ] **Compare against an independent reference.** Feed the same byte sequences and split points to a small Go reference and the Qedran decoder. Compare fields, consumed lengths, incomplete inputs and rejection classes. Keep a minimal reproducer for any disagreement.
5. [ ] **Check the [first AnTT obligation](PROOFS.md).** Fix the capability set. Prove that appending bytes to a successfully decoded complete frame preserves its value and consumed length in the model. Record assumptions, checker output and a failing control. Track correspondence to executable code separately.

The first milestone ends with a reviewed fixture report and a separate proof report. A green documentation check establishes neither. Publication requires a separate decision.

## Later milestones

| Stage | Deliverable | Acceptance evidence |
| --- | --- | --- |
| Session | Explicit states, timers and events | Replay valid and out-of-order OPEN and KEEPALIVE events with a deterministic clock. Check disconnect and restart. |
| UPDATE | Parse attributes before applying any route change | Classify malformed attributes against the [standards matrix](docs/RFC.md). Show the resulting routing state for each error action. |
| Address families | Separate IPv4 withdrawals and IPv6 multiprotocol reachability | Replay announcements, replacement and withdrawal. Verify that one family cannot change the other. |
| Policy | Explicit import decisions, route selection and export decisions | Record accepted and rejected candidates and tie cases. Replay with a changed policy and compare the selected routes. |
| Interoperability | Compatibility matrix with peer versions and known gaps | Report trace replay and live sessions separately. Require a reviewed integration proposal before adding a dependency to Qedran NOS. |

Extended messages remain deferred. Protocol proofs do not establish global routing convergence.
