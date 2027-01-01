# BGP-4 roadmap

## 0.1.0 target

- [ ] Define inputs, outputs and rejection rules in the [design](DESIGN.md).
- [ ] Implement the first bounded operation and the [acceptance case](HANDOFF.md) in an isolated test harness.
- [ ] Compare accepted results and rejection classes with an independent reference on identical inputs.
- [ ] Check the [first obligation](PROOFS.md) in AnTT. Record assumptions, a failing control and exact revisions.

## Later milestones

Classify malformed UPDATE attributes before applying any route change. Test IPv4 withdrawals and IPv6 MP_REACH separately. Keep peer state, policy and route selection separate from stream framing.

- [ ] Validate traces before proposing a NOS integration.
- [ ] Publish a compatibility matrix and any gaps. Require separate review for release.
