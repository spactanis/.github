# Spactanis

**A federated network for news gathering and journalism.**

Spactanis is an open protocol and a reference network that lets newsrooms, freelancers, wire services, archives, and readers publish, syndicate, and verify journalism across independent servers — without handing the distribution layer to a single platform.

Think of it as the newsroom's answer to the walled garden. Your reporting lives on your own domain. Your audience follows it from anywhere. The record stays intact even if a server goes dark. Nobody gets to de-rank the story because it made somebody uncomfortable.

---

## The problem we're done apologizing for

- **Distribution is rented, not owned.** Reach is a favor granted by an algorithm that can be revoked overnight.
- **Provenance is an afterthought.** Nobody can tell you, with cryptographic confidence, who shot that video or when.
- **Archives rot.** Links die, embeds break, and the public record evaporates on someone else's billing cycle.
- **Moderation is centralized and opaque.** One company decides what a billion people see, and the reasoning is a black box.
- **Readers are the product.** Attention gets harvested, packaged, and sold back to the highest bidder.

Spactanis is built on the premise that journalism is infrastructure, and infrastructure shouldn't belong to one landlord.

---

## What Spactanis actually does

| Capability | How |
|---|---|
| **Publish once, federate everywhere** | Stories are served from your node and delivered to followers via ActivityPub. |
| **Permanent, verifiable archive** | Every article and asset is content-addressed (CIDs), so the record can be re-fetched from any mirror. |
| **Signed provenance** | Authors, editors, and media are signed with Ed25519 keys bound to `did:web`; images carry C2PA manifests. |
| **Portable identity** | Your handle is anchored to your domain. Move hosts, keep your followers. |
| **Federated moderation** | Shared blocklists, transparent editorial trust marks, and a documented appeal path. |
| **Reader-chosen feeds** | Chronological by default. Ranking, if you want it, runs on your client, not our servers. |
| **No silent edits** | Corrections are appended and signed. The original stays on the record. |

---

## Node types

Spactanis is a network of small, boring, replaceable servers. That's the point.

| Node | Who runs it | Job |
|---|---|---|
| **Newsroom node** | A publication | Publishes articles, manages staff keys, federates outbound. |
| **Reporter node** | An individual journalist | Publishes scoops and dispatches; can relay to a newsroom for editing. |
| **Relay / index node** | Community or consortium | Aggregates public feeds, powers discovery, never owns the content. |
| **Archive node** | Libraries, NGOs, volunteers | Pins CIDs and serves historical copies. |
| **Reader node** | Anyone | Follows feeds, verifies signatures, renders stories. Runs on a laptop. |

Any node can disappear. The network routes around it.

---

## Architecture

```mermaid
flowchart LR
    subgraph Newsroom
        A[Newsroom Node<br/>CMS + signing] --> B[(Content Store<br/>CIDs)]
    end
    subgraph Reporters
        C[Reporter Node] --> A
    end
    A -->|ActivityPub| R1[Relay Node]
    A -->|ActivityPub| R2[Relay Node]
    R1 --> D[Reader Node]
    R2 --> D
    A -.->|pin| E[Archive Node]
    R1 -.->|pin| E
    D -->|verify did:web + C2PA| F[Trust & Provenance Layer]
```

### Core components

- **`spactanis-core`** — data model for stories, authors, corrections, and editions.
- **`spactanis-federation`** — ActivityPub actor implementation, inbox/outbox, delivery queue.
- **`spactanis-identity`** — `did:web` resolution, key rotation, delegation (reporter → editor → publication).
- **`spactanis-provenance`** — C2PA signing and verification for text and media.
- **`spactanis-relay`** — feed aggregation and discovery index.
- **`spactanis-client`** — reference reader with chronological feed and signature badges.

### Protocol surface

- **ActivityPub** for the social graph and delivery.
- **WebFinger** for handle discovery.
- **`did:web`** for domain-anchored identity.
- **C2PA** for media provenance.
- **Content addressing (CIDv1)** for immutable, mirrorable artifacts.
- **Optional AT Protocol bridge** for cross-network reach. We play nice with the neighbors.

---

## Principles

1. **Your domain, your story.** The canonical copy lives where the publisher put it.
2. **Verify, don't trust.** Every claim carries a signature. Every image carries a manifest.
3. **Portability or it didn't happen.** If you can't leave with your audience, it isn't a network — it's a trap.
4. **Chronological by default.** Ranking is opt-in and client-side.
5. **Moderation in the open.** Rules are published, decisions are logged, appeals get answered.
6. **No silent edits.** Corrections are part of the record, not a cleanup crew.
7. **Boring standards over clever ones.** We ship on specs that other people can implement.

---

## Getting started

### Run a node

```bash
git clone https://github.com/spactanis/spactanis-core.git
cd spactanis-core
cp .env.example .env      # set your domain and keys
docker compose up -d
```

Your node comes up at `https://newsroom.example` with a WebFinger endpoint at `/.well-known/webfinger` and an actor at `/@newsroom`.

### Publish

```bash
spactanis publish ./dispatch.md \
  --author did:web:newsroom.example:reporters:jdoe \
  --sign \
  --pin
```

The story is signed, content-addressed, pinned to your archive, and federated to every follower — in that order, so nothing ships unverified.

### Follow and verify

Point any compatible reader at `https://newsroom.example`. The client resolves `did:web`, checks C2PA manifests, and shows a verification badge per asset. If a signature doesn't check out, the badge says so. Loudly.

---

## Roadmap

| Phase | Focus | Status |
|---|---|---|
| **0 — Spec** | Data model, identity, provenance schemas | ✅ Done |
| **1 — Reference** | Core, federation, and client reference implementations | 🚧 In progress |
| **2 — Relay** | Discovery index, blocklist sharing, trust marks | 🚧 In progress |
| **3 — Archive** | Library-grade pinning, retention policy, legal holds | 📋 Planned |
| **4 — Interop** | AT Protocol bridge, RSS/JSON Feed adapters | 📋 Planned |
| **5 — Scale** | Multi-region relays, load testing, audit | 📋 Planned |

---

## Governance

Spactanis is a specification first and a product second.

- **Open spec, open process.** Changes land through public RFCs with a comment period.
- **No single owner.** The network is stewarded by a small council drawn from member newsrooms, archives, and the developer community.
- **Editorial independence charter.** Infrastructure providers — including the stewards — have no say over what a member publishes.
- **Exit rights.** Fork the spec, fork the code, take your followers with you. That's not a bug; that's the guarantee.

---

## Contributing

We want implementations, audits, and arguments — in that order.

- Read [`CONTRIBUTING.md`](./CONTRIBUTING.md) and the [Code of Conduct](./CODE_OF_CONDUCT.md).
- File bugs and RFC proposals in the relevant repository's issue tracker.
- Security disclosures: see [`SECURITY.md`](./SECURITY.md). Please don't open public issues for vulnerabilities.
- If you run a newsroom and want to pilot a node, open an issue titled `pilot: <your publication>`.

---

## License

- **Specification:** Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0)
- **Reference code:** GNU Affero General Public License v3.0 or later (AGPL-3.0-or-later)

The split is deliberate. The spec stays share-alike so nobody forks it into a private dialect. The code stays copyleft at the network level, because if you run a modified Spactanis node and serve journalism off it, your changes go back to the commons. That's the deal. Take the network, give back the improvements.

Copyright (C) 2026-2027 PSD Authors

This program is free software: you can redistribute it and/or modify
it under the terms of the GNU Affero General Public License as published
by the Free Software Foundation, either version 3 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU Affero General Public License for more details.

You should have received a copy of the GNU Affero General Public License
along with this program. If not, see <https://www.gnu.org/licenses/>.

Full text ships in [LICENSE](./LICENSE).

---

## Mirrors

Spactanis lives on more than one forge, on purpose. If a host goes down, sells out, or changes the rules mid-game, the work doesn't go with it.

| Forge | Where |
|---|---|
| **GitHub** | `https://github.com/spactanis` |
| **GitLab** | `https://gitlab.com/spactanis` |
| **SourceHut** | `https://git.sr.ht/~mertgor/spactanis` |
| **Disroot** | `https://git.disroot.org/spactanis` |
| **Codeberg** | `https://codeberg.org/spactanis` |
| **MassCollabs** | `https://source.masscollabs.xyz/spactanis` |

Pick the one you trust. Clone from two. Compare the hashes. That's not paranoia — that's the job.

---

## Contact

- Web: `https://procyberian.xyz`
- Discussions: `https://github.com/orgs/spactanis/discussions`
- Press and partnerships: `abuse@qbnetworks.xyz`
- GPG Key ID: `0xA45FAA3685170E38`

Verify before you trust. Signed releases, signed commits, and signed dispatches all trace back to that key. If a message claims to be from us and doesn't check out against `0xA45FAA3685170E38`, it isn't from us.

---

*Journalism doesn't need a bigger platform. It needs a sturdier one. Build it with us.*
