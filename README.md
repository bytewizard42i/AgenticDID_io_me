<div align="center">

# AgenticDID

### *The Identity Layer for the Agentic Web*

**Privacy-preserving identity, authority, and bounded delegation for Ai agents, powered by zero-knowledge proofs on [Midnight Network](https://midnight.network).**

[![Built on Midnight](https://img.shields.io/badge/Built_on-Midnight_Network-6C3FC5?style=for-the-badge)](https://midnight.network)
[![Powered by DIDz](https://img.shields.io/badge/Powered_by-DIDz.io-3B82F6?style=for-the-badge)]()
[![Status](https://img.shields.io/badge/Status-Prototype_and_Architecture-D97706?style=for-the-badge)]()
[![License](https://img.shields.io/badge/License-Apache_2.0-D97706?style=for-the-badge)](./LICENSE)

**Domains**: AgenticDID.io · AgenticDID.me

</div>

> **🏛️ DIDzM Pillar Repo** — This repository stands alone, but it is one of the three pillars of the [DIDzMonolith](https://github.com/bytewizard42i/DIDzMonolith) ecosystem — **[DIDz](https://github.com/bytewizard42i/didz-dapp-system)** (root identity) · **AgenticDID** (agent authority, this repo) · **[RWAz](https://github.com/bytewizard42i/RWAz)** (asset identity) — sharing one kernel (didz-kernel), one conformance suite, and one philosophy: *prove without revealing*, on Midnight.
>
> **Already real at the kernel seam:** the didz-kernel's Midnight adapter backs its `AuthorityProvider` with compiled **scoped-grant v2 circuits** — two-cap spend budgets, attenuation-only delegation (a delegate can never hold more authority than its delegator), on-chain budget reservation, and cascade revocation — passing the same conformance suite the identity seam passes.
>
> **Repo history note (Sept 15, 2026):** The predecessor repo `AgenticDID_io_me_MAIN` (the Google Cloud Run hackathon build) was deleted from GitHub by John. Its content was already merged into this repo in May 2026 (commit `659c7d4`). The `agentic-did/` subdirectory here is the salvaged code from that merge — it carries the older "Fi ecosystem" / Google ADK framing and is not the canonical DIDzM-aligned codebase. The canonical AgenticDID code is in `protocol/` + `demo-proof-of-authority/` + the didz-kernel's AuthorityProvider seam.

> **Midnight technical rule:** Follow the [DIDzM technical reference policy](../DIDzMonolith-docs/midnight/MIDNIGHT_TECHNICAL_REFERENCE_POLICY.md) for version-matched Compact syntax, SDK behavior, and evidence labels.

Stage: DemoLand / TestWired (kernel seam via `midnight-modules/scoped-grant` v2). See [`ROADMAP.md`](ROADMAP.md) for active items and ZKIR baselines.

---

## Delegation in the Constellation Protocol

The proposed [DIDz holder experience](https://github.com/bytewizard42i/didz-dapp-system#the-constellation-protocol)
lets a person choose what to prove and what an agent may do. The distinction
matters when the same person holds a qualification and manages a property.

**Example** · A manager asks an agent to request a quote for work order
48319 by Friday. The agent may request that quote from the named contractor.
Approving the work, paying the invoice and accessing other properties all
fall outside that permission.

- **DIDz** would present the minimum evidence the manager agrees to share.
  [RWAz](https://github.com/bytewizard42i/RWAz) supplies the relevant asset facts.
- **AgenticDID** would check the agent, permitted action, recipient, work order
  and deadline. Reject a different order, an expired grant or a revoked grant.
- **Midnight Passport** is a proposed sign-in option. A successful sign-in
  grants the agent no authority. Spending would require separate approval.

The [existing scoped-grant work](ROADMAP.md) and this proposed cross-engine
example have different evidence. The combined Passport flow remains untested.

[Agent authority design](docs/ENGINE_REFERENCE.md) · [Passport planning](docs/PASSPORT_AGENTIC_COMMERCE_ALIGNMENT.md)

## The Problem

AI agents are everywhere, shopping, scheduling, negotiating, managing portfolios. But how do you know the agent contacting your bank is *actually authorized by you*? How does the bank verify that without learning everything about you?

Traditional identity systems authenticate in one direction and expose everything. In an agentic world, that's a disaster.

---

## The DIDzM Premise

The world's digital verification system is on its head. You must submit large
amounts of personal information to prove a single thing — something that is
really just a yes-or-no question:

> *Does this person meet this minimum (or maximum) requirement?*

Midnight flips this by answering **only the necessary question** with
mathematical certainty of truthfulness for the asker:

- Are you old enough?
- Are you a non-felon?
- Do you have an XYZ degree?
- Do you have a valid driver's license?
- Do you live within X miles of the job you are applying for?
- Do you have allergies?
- Do you have medical insurance?
- Do you qualify for this loan?
- Do you have a reputation for XYZ?
- Do you rightfully own this asset?
- Do you have the authority to open this door?

Every question above is a **yes or no**. Today, answering any one of them
requires surrendering your full identity, your documents, your history, and your
privacy to a stranger who will store it in a database that will eventually be
breached. DIDzM answers each with a zero-knowledge proof — mathematically
certain, cryptographically verifiable, and revealing **nothing** beyond the
answer itself. AgenticDID extends this same principle to **AI agents**: an agent
can prove it is authorized to act, without revealing by whom, for what, or how
much.

**Design principle — authority is a receipt, not a session.** An agent is never
"logged in as" its principal. Each action carries its own scoped-grant proof
(`per_action_cap`, `cumulative_cap`), and each action — allowed or denied —
leaves a signed receipt an auditor can replay. The leash is only trustworthy if
every tug leaves a receipt. Canon:
[AUTHORITY_IS_A_RECEIPT.md](https://github.com/bytewizard42i/DIDzMonolith/blob/main/DIDzMonolith-docs/standards/AUTHORITY_IS_A_RECEIPT.md).

---

## The Solution

AgenticDID gives every participant, human, AI agent, or smart object, a **cryptographically verifiable decentralized identifier (DID)** with zero-knowledge delegation proofs.

- A human authorizes an agent with a **delegation credential**
- The agent proves authority to any verifier via **ZK proof**, without revealing the human's identity
- **Multi-party mutual authentication**, both sides verify each other
- **Spoof transaction system**, 80% noise queries make it impossible for adversaries to distinguish real verifications
- **Listen In Mode**, toggle transparency to hear agent-to-agent communications in real-time

## Position in the Four-Engine DIDzM System

AgenticDID is the agent-authority engine in DIDzM. It consumes root identity and
issuer primitives from DIDz, then owns scoped grants, delegation, attenuation,
revocation, and proof of authority for autonomous agents. It does not redefine
the DIDz root, RWAz ownership semantics, or HelixCTW data-layer behavior.

| Tier | Subject | Vertical |
|------|---------|----------|
| **Human** | Individual people | DIDz.io, KYCz |
| **Organization** | Businesses, institutions, governments | DIDz.io org tier |
| **Agent** | Autonomous Ai agents | **AgenticDID** *(this repo)* |
| **Animal** | Living non-human subjects | PetProData, EquinePro |
| **Object / RWA** | Real-world assets and instruments | cross-cutting (Edda Labs RWA patterns) |

The Trust Triangle (Holder ↔ Trusted Issuer ↔ Verifier) is identical across all tiers. What changes per tier is the **binding primitive** (biometrics for humans, microchip/RFID for animals, serial number or cryptographic anchor for objects, delegation credentials chained from a principal for agents) and the **assertion vocabulary** (age and residency for humans, lineage and provenance for animals, capability and authority for agents). AgenticDID inherits trust from a DIDz human or organization principal via ZK delegation proofs, so an agent's authority is provably bounded by what its principal granted.

> One system, four engines. AgenticDID owns agent identity and authority.
> Shipping and implementation claims below refer to repository prototypes unless
> a reproducible build, test, and deployment record is linked.

See [DIDz Subjects table](https://github.com/bytewizard42i/didz-dapp-system#subjects-of-didz--who-or-what-can-have-an-identity) for the canonical tier definitions.

## What Makes AgenticDID Unique

The status labels in this table describe repository feature implementations and
demos. They are not, by themselves, evidence of audited or production deployment.

| Feature | Description | Status (evidence label) |
|---------|-------------|--------|
| **Spoof Transactions** | 80% fake verification queries mask real activity, no other DID system has this | 🎭 DemoLand (MOCK) — UI demo, simulated crypto |
| **Listen In Mode** | Toggle real-time TTS of agent communications for full transparency | 🎭 DemoLand (MOCK) — UI demo |
| **Results-Focused UX** | Users state goals ("Send $50"), system auto-selects the right agent | 🎭 DemoLand (MOCK) — UI demo |
| **Mutual Authentication** | Bidirectional trust chains: User ↔ Agent ↔ Service | 🎭 DemoLand (MOCK) — string-matching mock adapter, not cryptographic |
| **ZK Delegation Proofs** | Prove agent authority without revealing the delegator | ✅ TestWired via `demo-proof-of-authority` (real scoped-grant circuits in-process) + midnight-modules `scoped-grant` on compactc 0.31.1 |

> **Honesty note (Aug 2, 2026):** statuses above use the DIDzM build-stage
> convention (`DIDzMonolith-docs/standards/BUILD_STAGES.md`). The
> `packages/midnight-adapter` in this repo is an explicit MOCK; nothing in
> the web demo generates real proofs. Real agent-authority circuits live in
> midnight-modules (`scoped-grant`), consumed by the didz-kernel
> AuthorityProvider seam (adapter planned).

## The Two Agent Paths (canonical — do not document agents as an issuer privilege)

> Per `DIDzMonolith-docs/standards/LIFECYCLE_PHASES.md` (Aug 2, 2026):
> agents are ONE tier with ONE leash mechanism, born on BOTH sides of the
> counter.
>
> | | **Personal agents** | **Service agents** |
> |---|---|---|
> | Custodian | a PERSON's DIDz | an ORGANIZATION's DIDz |
> | Example | Rosa's shopping agent | "the Amazon agent", a hospital's intake agent |
> | Who grants authority | the person | the organization |
> | Requires trusted-issuer status? | **No — permissionless**, like identity itself | No for existence; issuer approval gates ATTESTING, never agent creation |
>
> Identical mechanics either way: agent-tier DIDz (non-transferable),
> custodian anchor, scoped grants with per-action + cumulative caps,
> attenuation-only delegation with budget reservation, cascade revocation.
>
> Marketplace/payments integration for both paths (Masumi Network):
> `docs/MASUMI_INTEGRATION_ARCHITECTURE.md` — identity + leash on Midnight,
> discovery + escrow on Cardano, bound by the didzAgentBinding hash.

## Architecture

```
AgenticDID
├── agentic-did/                    # Core application
│   ├── contracts/                  # Compact smart contracts
│   │   ├── AgenticDIDRegistry.compact
│   │   ├── CredentialVerifier.compact
│   │   └── ProofStorage.compact
│   ├── docs/                       # Comprehensive documentation
│   │   ├── VISION_SUMMARY.md       # 3-minute overview
│   │   ├── AGENT_DELEGATION_WORKFLOW.md
│   │   ├── MIDNIGHT_INTEGRATION_PLAN.md
│   │   └── TWO_REPO_STRATEGY.md
│   ├── ai-studio-generated/        # Frontend components
│   ├── scripts/                    # Build, deploy, test
│   └── package.json
├── docs/
│   └── SELECTCONNECT_INTEGRATION.md
├── KYCZ_BINDING_STACK.md           # KYCz integration architecture
├── KYCZ_BIOMETRIC_VERIFICATION.md  # Biometric ZK proof design
└── PP_DIDZ_VISION_MANIFESTO.md     # DIDz Protocol vision
```

## Smart Contracts (Compact)

> **⚠️ SUPERSEDED (see `contracts/README.md`):** the three monolithic
> contracts below are hackathon-era (Compact v0.26 pragmas, cross-contract
> calls TODO'd) and do NOT compile on the current toolchain. The live
> architecture anchors agent identity in DIDz-io's `DIDzRegistry`
> (agent = EntityType 1) with authority via midnight-modules
> `scoped-grant` — both verified on compactc 0.31.1.

Historical monolithic contracts (archived):

- **AgenticDIDRegistry**, Register and manage DIDs for humans, agents, and objects
- **CredentialVerifier**, Verify delegation credentials with ZK proofs
- **ProofStorage**, Store and retrieve proof attestations on-chain

## Quick Start

```bash
git clone git@github.com:bytewizard42i/AgenticDID_io_me.git AgenticDID
cd AgenticDID/agentic-did
./docker-quickstart.sh
# Frontend: http://localhost:5175
# API: http://localhost:8787
```

**Try it:**
1. Click "Send $50" → Banker agent → ✅ Verified
2. Click "Book Flight" → Traveler agent → ✅ Verified
3. Toggle "Listen In Mode" → Hear agents communicate via TTS
4. Select Rogue agent → Any action → ❌ Revoked credential detected

## Roadmap

| Phase | What | When | Status |
|-------|------|------|--------|
| **Phase 1** | AI agent identity, spoof transactions, Listen In Mode | Q3 2025 | ✅ Complete (DemoLand/MOCK) |
| **Phase 2** | Human identity via DIDz, biometric ZK proofs, QR verification | 2026 (rescoped) | 🔄 In Progress — human identity now TestWired via DIDz-io + didz-kernel (localnet, real proofs) |
| **Phase 3** | Agentic commerce, declarative intents, agent marketplace | Q2 2026 | 📋 Planned |
| **Phase 4** | Cross-chain universal identity layer | Q3 2026 | 📋 Planned |
| **Phase 5** | Complete Fi ecosystem infrastructure | 2027+ | 🔮 Vision |

## Ecosystem Integration

AgenticDID is part of the **DIDz ecosystem**, 22 privacy-preserving products on Midnight:

| Integration | How |
|-------------|-----|
| **[DIDz.io](https://github.com/bytewizard42i/didz-dapp-system)** | Foundation identity protocol, AgenticDID extends DIDs to AI agents |
| **[KYCz](https://github.com/bytewizard42i/KYCz_us_app)** | Biometric verification layer for human-agent binding |
| **[realVote](https://github.com/bytewizard42i/realVote)** | Agents can vote on behalf of humans with delegation proofs |
| **[SelectConnect](https://github.com/bytewizard42i/selectConnect_app_pro)** | Safe contact sharing between agents and humans |
| **[DIDzMonolith](https://github.com/bytewizard42i/DIDzMonolith)** | Master orchestration repo for the full ecosystem |
| **NIGHTGATE** | Planned CAP/OData service edge that transports operations after AgenticDID authority has been established |
| **NIGHTGATE-MCP** | Planned Ai tool bridge to NIGHTGATE; its bearer grant is a transport credential, not an AgenticDID scoped grant or ZK delegation proof |

Neither component becomes a fifth DIDzM engine or an authority source.
AgenticDID remains authoritative for agent identity, scoped grants,
attenuation, delegation lineage, and revocation. The planned bridge must not
store or log wallet seeds, bearer tokens, private documents, private claims, or
ZK witnesses.

## Documentation

- **[Vision Summary](./agentic-did/docs/VISION_SUMMARY.md)**, 3-minute overview of AgenticDID and the Fi ecosystem
- **[Agent Delegation Workflow](./agentic-did/docs/AGENT_DELEGATION_WORKFLOW.md)**, How humans delegate to agents
- **[Midnight Integration Plan](./agentic-did/docs/MIDNIGHT_INTEGRATION_PLAN.md)**, Real Midnight SDK integration
- **[Current Scope](./agentic-did/docs/CURRENT_SCOPE.md)**, What works now vs. what's coming
- **[KYCz Biometric Verification](./KYCZ_BIOMETRIC_VERIFICATION.md)**, Biometric ZK proof design for human-agent binding
- **[Authority-Tiered Data Access](docs/AUTHORITY_TIERS_DATA_ACCESS.md)**, Authority sources and the planned NIGHTGATE transport boundary

---

**Built by**: [EnterpriseZK Labs LLC](https://enterprisezk.com) · John Santi
**Built with**: Alice 🌟, Cassie 💜, Cara ✨, Casie 🌙, and Penny 🎀

---

## DIDz Ecosystem

This project is part of the DIDz ecosystem, a suite of privacy-preserving
identity, credential, and application tools built on Midnight Network.

![DIDz Ecosystem Map](docs/DIDz-ecosystem-map.png)

See the full ecosystem map above, or visit [didz.io](https://didz.io) for details.

---

## The Existential Threat

![The Existential Threat](docs/media/existential-threat.jpg)

The convergence of autonomous Ai, mass surveillance, and centralized identity databases creates an existential threat to human autonomy. Every digital interaction becomes a data point in someone else's database. Every Ai agent operates without verifiable accountability. Every centralized identity system is a breach waiting to happen.

**DIDzMonolith is the architectural answer.** Four engines, one ecosystem, zero-knowledge proofs on Midnight Network:

| Engine | Role | What It Proves |
|--------|------|----------------|
| **DIDz** | Root identity layer | Who you are, without revealing who you are |
| **AgenticDID** | Agent authority layer | That an Ai agent is authorized, without revealing by whom |
| **RWAz** | Object/asset identity layer | What an asset is and who owns it, without exposing ownership data |
| **HelixCTW** | Data-layer engine | Query and manage private data, without exposing raw facts |

**This project** is part of the DIDzMonolith ecosystem, built on these four engines. The existential threat is real. The architecture is ready.

---

## Regulatory Compliance

This project is part of the DIDzMonolith ecosystem and inherits the four-engine ZK architecture (DIDz + AgenticDID + RWAz + HelixCTW) that provides privacy-by-design advantages for regulatory compliance.

**Applicable frameworks**: SOC 2, ISO 27001, PCI DSS, HIPAA, MiCA — depending on product function and jurisdiction.

**Full compliance deep dive**: [`DIDzMonolith-docs/compliance/REGULATORY_COMPLIANCE_DEEP_DIVE.md`](../DIDzMonolith-docs/compliance/REGULATORY_COMPLIANCE_DEEP_DIVE.md) — engine-by-engine control mappings, product compliance matrix, and implementation roadmap.

**MiCA regulatory notes**: [`DIDzMonolith-docs/compliance/MICA_REGULATORY_NOTES.md`](../DIDzMonolith-docs/compliance/MICA_REGULATORY_NOTES.md) — EU crypto-asset regulation product-by-product matrix.

---


## Shared sign-in options

See [the shared sign-in module pointer](SIGN_IN_SELECTIONS.md) for reusable choice
configuration and this repository's integration boundaries. This documentation
pointer does not activate authentication.
