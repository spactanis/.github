# Changelog

Every notable change to Spactanis, from the first commit to the latest. No silent edits — same rule we hold our members to.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [Unreleased]

Nothing yet. When something lands, it shows up here first.

---

## [2026.12.15] - 2026-12-15

The paperwork release. No code, no half-finished features — just the organization's public face, its terms, its mirrors, and a license file you can actually hand to a lawyer. Shipped as `v20261215`, `v20261215-latest-01`, and `v20261215-latest-02`.

### Added

- **Organization README, shipped twice.** `README.md` at the repo root and `profile/README.md` for the GitHub organization profile. Same content, two doors, so nobody lands on a blank page.
- **The problem, stated plainly.** Distribution is rented, provenance is an afterthought, archives rot, moderation is a black box, and readers are the product. We named the failures instead of dancing around them.
- **Capability matrix.** Publishing, content-addressed archiving, signed provenance, portable identity, federated moderation, reader-chosen feeds, and correction handling — each one mapped to the mechanism that actually delivers it.
- **Node model.** Newsroom, reporter, relay/index, archive, and reader nodes. Every one of them replaceable, and that's the whole design.
- **Architecture overview.** A Mermaid diagram plus the component list: `spactanis-core`, `spactanis-federation`, `spactanis-identity`, `spactanis-provenance`, `spactanis-relay`, and `spactanis-client`.
- **Protocol surface.** ActivityPub, WebFinger, `did:web`, C2PA, CIDv1 content addressing, and an optional AT Protocol bridge for reach into the wider fediverse.
- **Seven principles.** Your domain, your story. Verify, don't trust. Portability or it didn't happen. Chronological by default. Moderation in the open. No silent edits. Boring standards over clever ones.
- **Getting started guide.** Clone, configure, `docker compose up`, then publish and verify signed, pinned dispatches. Commands you can run today, not a diagram of someday.
- **Roadmap.** Six phases from spec to multi-region relays, with honest status marks instead of optimistic ones.
- **Governance section.** Open RFC process, no single owner, an editorial independence charter, and exit rights written down where people can hold us to them.
- **Mirrors on six forges.** GitHub, GitLab, SourceHut, Disroot, Codeberg, and MassCollabs. One story, six doors. If a host goes down, sells out, or changes the rules mid-game, the work doesn't go with it. Clone from two, compare the hashes — that's not paranoia, that's the job.
- **`LICENSE`, the real thing.** The full GNU Affero General Public License v3.0 text, checked in at the repo root. No more pointing at a URL and asking people to take our word for it.
- **Copyright and warranty notice.** `Copyright (C) 2026-2027 PSD Authors`, followed by the standard AGPL warranty disclaimer, right in the README's license section where a reader will actually see it.
- **This changelog.** So the record of what changed lives in the repo, not in someone's memory.

### Changed

- **Relicensed the spec to CC BY-SA 4.0.** It started as plain CC BY 4.0, which let anyone fork the specification into a private dialect and walk away clean. Share-alike ends that: build on the spec, and your version stays open too. No exceptions, no side deals.
- **Relicensed the reference code to AGPL-3.0-or-later.** It started as Apache-2.0. Fine for a library, wrong for a network. Under the AGPL, if you run a modified Spactanis node and serve journalism off it, your changes come back to the commons. Take the network, give back the improvements.
- **Rewrote the Contact block with details that hold up.** The website moved from the placeholder `spactanis.org` to `https://procyberian.xyz`, press and partnerships now routes to `abuse@qbnetworks.xyz`, and the GPG key ID `0xA45FAA3685170E38` is published in the README. If a message claims to come from us and doesn't verify against that key, it didn't come from us.
- **Pointed Discussions at the organization board.** The link now goes to `https://github.com/orgs/spactanis/discussions` instead of a single repo's board. One place for the whole federation to argue, propose, and settle things — not five boards nobody reads.
- **Added the reasoning next to the terms.** The license section now explains the split between spec and code, so the logic sits beside the fine print instead of buried in a footer.
- **Consolidated this changelog into one honest record.** The split `Unreleased` / `0.1.0` entries are gone. What's here now covers the whole history, from the first README to the license file, with nothing rounded off.

### Fixed

- **Kept the two READMEs from drifting.** Every edit lands in both `README.md` and `profile/README.md`. Two copies, one truth.

---

[Unreleased]: https://github.com/spactanis/.github/compare/v20261215-latest-02...HEAD
[2026.12.15]: https://github.com/spactanis/.github/releases/tag/v20261215-latest-02
