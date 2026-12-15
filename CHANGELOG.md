# Changelog

All notable changes to Spactanis get written down here. No silent edits — same rule we hold our members to.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [Unreleased]

### Changed

- **Discussions moved to the organization.** The link now points at `https://github.com/orgs/spactanis/discussions` instead of a single repo's board. One place for the whole network to argue, propose, and settle things — not five boards nobody reads.
- **New contact details, and a key to check them against.** The website moved to `https://procyberian.xyz`, press and partnerships now goes to `abuse@qbnetworks.xyz`, and the README publishes our GPG key ID, `0xA45FAA3685170E38`. If a message claims to come from us and doesn't verify against that key, it didn't come from us.
- **Relicensed the spec to CC BY-SA 4.0.** It used to be plain CC BY 4.0. That let anyone fork the specification, twist it into a private dialect, and walk away clean. Share-alike fixes that: if you build on the spec, your version stays open too. No exceptions, no side deals.
- **Relicensed the reference code to AGPL-3.0-or-later.** It was Apache-2.0. Fine for libraries, wrong for a network. Under the AGPL, if you run a modified Spactanis node and serve journalism off it, your changes come back to the commons. Take the network, give back the improvements. That's the whole bargain.
- Clarified the license section of the README so the reasoning sits next to the terms, not buried in a footer.

---

## [0.1.0] - 2026-12-15

### Added

- **Organization README.** Written once, shipped twice: `README.md` at the repo root and `profile/README.md` for the GitHub organization profile. Covers what Spactanis is, why centralized distribution is a dead end, and how the federation actually works.
- **Problem statement.** Distribution is rented, provenance is an afterthought, archives rot, moderation is a black box, and readers are the product. We spelled it out instead of dancing around it.
- **Capability matrix.** Publishing, content-addressed archiving, signed provenance, portable identity, federated moderation, reader-chosen feeds, and correction handling — each mapped to the mechanism that delivers it.
- **Node model.** Newsroom, reporter, relay/index, archive, and reader nodes. Every one of them replaceable. That's the point.
- **Architecture overview.** Mermaid diagram plus the core component list: `spactanis-core`, `spactanis-federation`, `spactanis-identity`, `spactanis-provenance`, `spactanis-relay`, and `spactanis-client`.
- **Protocol surface.** ActivityPub, WebFinger, `did:web`, C2PA, CIDv1 content addressing, and an optional AT Protocol bridge.
- **Seven principles.** Your domain, your story. Verify, don't trust. Portability or it didn't happen. Chronological by default. Moderation in the open. No silent edits. Boring standards over clever ones.
- **Getting started guide.** Clone, configure, `docker compose up`, then publish and verify with signed, pinned dispatches.
- **Roadmap.** Six phases from spec to multi-region relays, with honest status marks.
- **Governance section.** Open RFC process, no single owner, editorial independence charter, and exit rights in writing.

---

[Unreleased]: https://github.com/spactanis/.github/compare/v0.1.0...HEAD
[0.1.0]: https://github.com/spactanis/.github/releases/tag/v0.1.0
