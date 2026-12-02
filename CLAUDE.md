# CLAUDE.md — bitcoin-resources

> For infrastructure context (hardware, networking, IPs, services) see ~/Git/CLAUDE.md

---

## Repository Overview

Pure documentation repository — no build system, no code, no tests.
A single curated Markdown resource list covering Bitcoin protocol, development,
Lightning Network, wallets, and related tooling.

---

## Structure

```
Bitcoin-Learning-Resources.md   # Main content — organised by topic
README.md                       # Project overview and quick links
```

---

## Contribution Guidelines

- Maintain existing section structure and heading hierarchy
- Each entry: resource name, one-line description, direct URL
- Prefer well-maintained and accurate resources over quantity
- Keep Table of Contents in sync when adding new top-level sections
- Update the "Last Updated" date at the bottom when making changes

---

## Bitcoin Node Context

Software this list is curated against, so entries stay relevant to a
self-hosted full-node setup (no deployment details — this repo is public):

- **Bitcoin Knots** by preference over Core — relevant when resources touch
  implementation differences, BIP-110, OP_RETURN policy, or relay debates
- **Electrs** as the index server
- **Mempool** as a block explorer front end
- **Sparrow Wallet** as the desktop wallet, pointed at the local Electrs

## Bitcoin Knowledge Areas (already covered — avoid duplication)

- UTXO model, mempool mechanics, relay policy vs consensus rules
- BIP activation mechanisms (BIP 9, BIP 8, Speedy Trial, Taproot)
- BIP-110, Core v30 OP_RETURN policy debates
- Post-quantum: BIP-360, ML-DSA (Dilithium), SLH-DSA (SPHINCS+)
- Ordinals, BRC-20, Stamps, Runes — technical mechanisms
- Lightning Network mechanics (LDK, channel management)
- Stateless signing devices (SeedSigner, Krux, Jade), PSBT workflows
- Sparrow Wallet, Electrs, self-hosted infrastructure

---

## License

MIT (since 2026-11-01), copyright mcps976; versions before that remain CC0 1.0.

## Git Remotes

- `github` → git@github.com:mcps976/bitcoin-resources.git (public remote)
- `origin` → a private self-hosted mirror (not reachable externally)
- **Never push `main` to `github`.** The public history was squashed and shares no ancestry with `main`;
  a forced push would publish the private history. Publish a fresh commit on top of it instead:
  `git fetch github`, then
  `new=$(git commit-tree "$(git rev-parse HEAD^{tree})" -p github/main -m "describe the change")`,
  then `git push github "$new":refs/heads/main`. Match the signing of the existing public commits
  (`git commit-tree -S` if they are signed). Run the public-exposure audit afterwards (see `~/Git/README.md`).
