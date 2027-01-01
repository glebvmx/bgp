# Proposed BGP-4 properties

**Open.** No AnTT proof or runtime result is available.

## First obligation

One successful decode consumes exactly the first declared message. Appending a suffix to that complete message leaves the decoded value and consumed length unchanged.

Specify the valid inputs and error cases from the [design](DESIGN.md). Model the transition with explicit inputs and no hidden effects. Show a failing negative control by changing one premise or expected result. Keep the original statement and checker output alongside the exact source revision.

## Limits

TCP connection behavior, policy correctness and global convergence remain outside this obligation. A successful replay would be test evidence only. An AnTT result for a model would still require a correspondence argument for the implementation.
