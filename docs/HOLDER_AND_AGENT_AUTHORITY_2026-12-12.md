# Delegating a credential-backed action

Design note, 12 December 2026. Source baseline `c5fc83c4b30f`. See the [engine reference](ENGINE_REFERENCE.md).

A holder's eligibility and an agent's permission answer different questions. Require both when a policy needs both. Holding a shielded item or receiving its transfer never creates delegated authority by itself.

## First test case

One synthetic member authorizes one agent to request a membership check from one verifier. The agent may deliver a holder-approved presentation for that request. It cannot sign as the member, alter the destination, repeat the operation or obtain the underlying claims.

1. Authenticate agent and principal separately. Select a current grant for the intended agent, audience, action, resource, limits and expiry. Reject a grant for a different operation even if it belongs to the same agent.
2. Bind the holder-approved presentation to the same request digest, network, verifier, purpose, challenge and deadline. Validate issuer authority and status independently. Recheck the holder binding after account recovery.
3. Atomically consume the request and account for grant usage. Keep a receipt with decision, scoped request reference and policy version. Keep reusable credential proofs, globally stable subject identifiers and secrets out of logs.
4. Reject changed audience, expired credential, revoked grant, stale recovery epoch, exhausted allowance and concurrent replay. An outage must not create a grant. Require an explicit separate approval for a transfer.

[Midnight's proof semantics](https://github.com/midnightntwrk/midnight-verifiable-credentials/blob/937827f6d7bb3fa928a70ed81805bdecb77907b9/spec/proof-semantics.md) separate signed context from application freshness. A future [Passport integration](https://github.com/midnightntwrk/midnight-passport-sdk) could authenticate an account operation. The product still owns delegation limits and revocation. This is a proposed test, with no new runtime behavior or deployment.
