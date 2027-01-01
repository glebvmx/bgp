# First BGP-4 task

Start with a deterministic fixture for the [initial boundary](DESIGN.md). No network access or privileged host operation is required for the fixture.

A KEEPALIVE is 16 bytes of ff followed by 00 13 04. Feed every split of that frame and then two concatenated frames. A length of 18 is invalid. A valid prefix shorter than the declared length needs more input.

Write down the expected result and the first invalid input before implementing the operation. For each case record the input, expected and actual output or rejection, source revision and test command. Report [proof obligations](PROOFS.md) separately. Documentation CI does not run protocol tests.
