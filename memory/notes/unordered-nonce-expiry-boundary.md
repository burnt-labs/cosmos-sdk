---
title: Unordered transaction acceptance must exclude the nonce-pruning boundary
type: gotcha
scope: "x/auth/**"
confidence: 0.99
sources: [53]
updated: 2026-12-12
---
Unordered transactions require `timeout_timestamp > ctx.BlockTime()`, not equality.
`SigVerificationDecorator.verifyUnorderedNonce` in `x/auth/ante/sigverify.go` enforces this with `!timeoutTimestamp.After(blockTime)`.
Auth's `AppModule.PreBlock` calls `AccountKeeper.RemoveExpiredUnorderedNonces` when unordered transactions are enabled.
The keeper uses `collections.NewPrefixUntilPairRange` on the block's Unix nanoseconds, pruning timeouts **at or before** block time despite its “before” doc comment.
Accepting equality would allow a previously executed transaction to replay after PreBlock removed its per-signer nonce.
Review timeout validation and nonce pruning as one boundary contract; preserve nanosecond precision.
`TestUnorderedTx_NoReplayAtExactTimeout` covers execute → prune at equality → reject resubmission; the table test also accepts a timeout one nanosecond later.
