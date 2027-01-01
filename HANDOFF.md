# First BGP-4 task

Write deterministic input fixtures before writing the decoder. No socket, peer or privileged operation is needed. Use the [decoder contract](DESIGN.md) and [RFC 4271 §4.4](https://www.rfc-editor.org/rfc/rfc4271.html#section-4.4).

Let `K` be sixteen `ff` bytes followed by `00 13 04` in hexadecimal. Offsets are zero-based. These are **expected** outcomes, with no execution claimed.

| Input | Expected outcome |
| --- | --- |
| Every prefix `K[:n]` for n = 0 through 18 | `NeedMore`. Retain the entire prefix. |
| Each prefix followed by its missing suffix, including the split at 19 | Exactly one KEEPALIVE, 19 bytes consumed in total. Do not deliver it twice at the final split. |
| `K` followed by another `K` | First call consumes 19 bytes. Decode the untouched remainder as the second KEEPALIVE. |
| `K` followed by a single `ff` | First call consumes 19 bytes. The next call needs more input. |
| Replace bytes 16–17 with `00 12` | Reject the length below the common header size. |
| Replace bytes 16–17 with `00 14` and append one byte | Reject a KEEPALIVE with a body. |
| Corrupt marker byte 0 in a complete `K` | Reject the marker. No message is delivered. |

For every split, give the stateless decoder the retained prefix plus the new bytes, discarding only a successfully consumed frame. Stop a failing case on its first rejection. Keep session recovery outside this harness.

Record the fixture bytes, split point, expected result, actual result, source revision, toolchain identity and command. Compare the same cases with an independent reference. Report [proof obligations](PROOFS.md) separately. Documentation CI does not run protocol tests.
