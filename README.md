# Firsts

<!-- three.ws:badges -->
[![GitHub stars](https://img.shields.io/github/stars/nirholas/solana-firsts?style=flat&logo=github)](https://github.com/nirholas/solana-firsts/stargazers) [![License](https://img.shields.io/github/license/nirholas/solana-firsts?style=flat)](https://github.com/nirholas/solana-firsts/blob/HEAD/LICENSE) [![Last commit](https://img.shields.io/github/last-commit/nirholas/solana-firsts?style=flat)](https://github.com/nirholas/solana-firsts/commits) [![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen?style=flat)](https://github.com/nirholas/solana-firsts/pulls) [![AI agent friendly](https://img.shields.io/badge/AI%20agents-AGENTS.md%20%2B%20llms.txt-6d5dfc?style=flat)](https://github.com/nirholas/solana-firsts/blob/HEAD/AGENTS.md)
<!-- /three.ws:badges -->

Firsts is a non-custodial browser studio that publishes files, images, agents, and text as bytes inside Solana Memo transactions, and launches Token-2022 coins that carry their own name, artwork, story, and links in the mint account. Nothing is uploaded to a server, IPFS, or a pinning service, and there is no Firsts backend to read any of it back. Try it at [solana-firsts.pages.dev](https://solana-firsts.pages.dev).

> **Status:** production release `0.2.0`. Mainnet is the default. Mainnet writes are real, public, and generally irreversible; use devnet for rehearsals.

## What works

- Text, JSON, images, HTML, agent manifests, and arbitrary files up to 256 KB
- Content-addressed `firsts/1` envelopes with SHA-256 integrity
- Coin launches whose metadata and artwork live onchain, with optional fixed supply and frozen metadata
- A complete v1 launch in one atomic 4,096-byte transaction, or two or more on a legacy wallet
- Artwork re-encoded in the browser to fit the transaction budget you pick
- A shareable token page at `/t/<cluster>/<mint>`, rebuilt from chain state with a verified artwork digest
- A resolver serving Metaplex-style JSON and the artwork for wallets that only read a metadata URI
- Wallet Standard discovery and capability-aware v1 signing, with legacy fallback
- Multi-core vanity address grinding in the browser, usable as the mint address of the next launch
- Resuming a launch that was interrupted partway, with the same mint and artwork
- RPC-only recovery, ordering, and digest verification

Firsts does **not** create a bonding curve, liquidity pool, or market, and makes no promise of value. Read [PROTOCOL.md](./PROTOCOL.md) for the wire format and [SECURITY.md](./SECURITY.md) before operating it. The release verification and resolved findings are in [AUDIT.md](./AUDIT.md).

Detailed guides cover the [user workflow](./docs/user-guide.md), [architecture](./docs/architecture.md), [resolver API](./docs/resolver.md), [RPC and indexing](./docs/rpc-and-indexing.md), [deployment](./docs/deployment.md), [operations](./docs/operations.md), and [testing](./docs/testing.md). Release history is in [CHANGELOG.md](./CHANGELOG.md).

## Quick start

Requirements: Node.js 22+ and a modern browser with WebCrypto.

```bash
npm ci
npm run dev
```

Open `http://localhost:4173`. The default cluster is mainnet. No API keys or server are required.

## Quality gates

```bash
npm run check          # lint, unit tests, TypeScript, production build
npm run smoke:simulate # simulate every real transaction on devnet, no funds needed
npm run smoke:devnet   # full funded devnet round trip: inscribe, launch, read back
```

`smoke:simulate` borrows a live validator address as the fee payer, because simulation never verifies signatures. It writes nothing and needs no key. `smoke:devnet` does spend devnet SOL, from a throwaway key it generates and funds from the faucet, or from `SMOKE_KEYPAIR` when the faucet is rate-limited.

## Architecture

Firsts is deliberately static and non-custodial:

1. The browser hashes and chunks the selected bytes.
2. Each chunk becomes a self-describing Memo Program payload.
3. The connected Wallet Standard wallet signs and sends each transaction.
4. A recovery manifest is the ordered list of transaction signatures.
5. Any client can fetch those transactions, reconstruct the bytes, and verify SHA-256.

A launch adds one step: the artwork is inscribed first, then its digest and transaction list are written into the mint's own metadata, so the coin and its image stay verifiable against each other forever.

Transaction v1 is used only when the wallet advertises version `1` through `supportedTransactionVersions`. V1 messages set compute-unit and loaded-account-data limits as message properties; the network defaults both to zero when omitted. Each memo requests a compute limit sized to its own bytes, because the Memo program charges per byte. See the [official Solana upgrade guide](https://solana.com/upgrades/larger-transaction-sizes).

## Deploy

The output is a static `dist/` directory plus the Cloudflare Pages Functions in `functions/`, which serve the token resolver and share cards.

```bash
npm run build
npx wrangler pages deploy dist --project-name solana-firsts
```

Cloudflare Pages is the supported production target. The reference client uses PublicNode for mainnet and Solana's public endpoint for devnet. For sustained traffic, configure browser-safe RPC endpoints using [.env.example](./.env.example); public endpoints are rate-limited. Never place a secret in a `VITE_*` variable. See [docs/deployment.md](./docs/deployment.md) for CSP, resolver configuration, and private proxy guidance.

## Operational boundaries

- Do not publish secrets, personal information, or content you do not have rights to.
- Do not treat fee estimates as quotes; the wallet is authoritative.
- Back up vanity keypairs immediately. Firsts cannot recover them.
- A launched coin is a token with metadata, not liquidity, a market, or a promise of value.
- Large artifacts require several transactions and are not atomic as a group.
- Onchain content is untrusted. The resolver serves it sandboxed and never renders it inline as HTML.

## FAQ

### How do I store a file, image, or text permanently on Solana?

Open **Inscribe**, pick text, JSON, an image, an agent manifest, HTML, or a file up to 256 KB, connect a Wallet Standard wallet, and approve each transaction. The bytes are split into `firsts/1` envelopes, one per Memo Program instruction, and the SHA-256 digest of the original bytes is the artifact ID. Keep the recovery manifest (the ordered transaction signatures) the studio shows you. See [PROTOCOL.md](./PROTOCOL.md) for the envelope format.

### How do I get an inscribed artifact back out?

Open **Verify**, choose the cluster, and paste one transaction signature per line. Firsts fetches the transactions over RPC, requires every chunk from `0` to `n - 1` exactly once, reassembles the bytes, and compares SHA-256 against the digest in chunk zero before it lets you download. Any client can do the same with the seven steps in [PROTOCOL.md](./PROTOCOL.md#recovery-algorithm); the reference reader is `src/lib/reader.ts`.

### What is the difference between a v1 and a legacy transaction here?

A v1 transaction can be up to 4,096 bytes and carries a memo of up to 3,890 bytes. A legacy transaction is capped at 1,232 bytes and carries a memo of up to 1,010 bytes. Firsts uses v1 only when the connected wallet advertises version `1` through Wallet Standard `supportedTransactionVersions`, and replans with legacy chunks otherwise. A multi-chunk publish is not atomic as a group in either format.

### How do I launch a coin whose name and artwork live onchain?

Open **Launch**, enter the name, ticker, and supply, and optionally a story, links, and artwork. The coin is a Token-2022 mint with the `MetadataPointer` and `TokenMetadata` extensions pointed at itself, so there is no Metaplex account, off-chain JSON of record, or pinning service. The artwork is inscribed first and linked to the mint by its SHA-256 digest and transaction signatures. On a v1 wallet the whole launch is one atomic transaction.

### Can I lock the supply and the metadata?

Yes, with two switches on the Launch screen. **Fixed supply** revokes the mint authority and **Frozen metadata** revokes the update authority. Both revocations are written last, in the same sequence that mints the supply and writes the fields. A reader shows `mintAuthority: null` as a fixed supply and `updateAuthority: null` as permanent metadata.

### Does Firsts create liquidity, a bonding curve, or a market?

No. A launched coin is a token with metadata. Firsts creates no pool, bonding curve, or market and makes no promise of value.

### Why do wallets and explorers show my coin if there is no metadata server?

`TokenMetadata.uri` points at the resolver in `functions/`, which reads the mint account on request and renders Metaplex-style JSON. It stores nothing. For example `curl https://solana-firsts.pages.dev/api/token/mainnet/<mint>` returns the JSON and `/api/token/mainnet/<mint>/image` returns the artwork only after its digest matches. A client that distrusts the resolver can rebuild every field from chain data. See [docs/resolver.md](./docs/resolver.md).

### Does Firsts ever see my private key?

No. Your Wallet Standard wallet signs every transaction and Firsts never asks for a seed phrase. The vanity address generator runs in your browser, offers the found key for one download, and cannot recover it later, so back it up before funding it.

### How do I run it locally?

Use Node.js 22 or newer: `npm ci`, then `npm run dev`, then open `http://localhost:4173`. No API keys are needed. `npm run check` runs lint, unit tests, TypeScript, and the production build. Use devnet for rehearsals, since mainnet writes are real and generally irreversible.

## License

Apache-2.0. See [LICENSE](./LICENSE).

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=nirholas/solana-firsts&type=Date)](https://www.star-history.com/#nirholas/solana-firsts&Date)

<!-- three.ws:growth -->
## Support the project

If solana-firsts saves you time, **[star it on GitHub](https://github.com/nirholas/solana-firsts)**. Stars are how other developers and AI agents find the repositories worth trusting, and they cost you one click.

Know someone who would use it? [Post on X](https://twitter.com/intent/tweet?text=solana-firsts%3A%20Publish%20verifiable%20artifacts%20and%20create%20SPL%20tokens%20directly%20on%20Solana%20transaction%20v1&url=https%3A%2F%2Fgithub.com%2Fnirholas%2Fsolana-firsts) · [Share on Bluesky](https://bsky.app/intent/compose?text=solana-firsts%3A%20Publish%20verifiable%20artifacts%20and%20create%20SPL%20tokens%20directly%20on%20Solana%20transaction%20v1%20https%3A%2F%2Fgithub.com%2Fnirholas%2Fsolana-firsts) · [Share on LinkedIn](https://www.linkedin.com/sharing/share-offsite/?url=https%3A%2F%2Fgithub.com%2Fnirholas%2Fsolana-firsts) · [Submit to Hacker News](https://news.ycombinator.com/submitlink?u=https%3A%2F%2Fgithub.com%2Fnirholas%2Fsolana-firsts&t=solana-firsts%3A%20Publish%20verifiable%20artifacts%20and%20create%20SPL%20tokens%20directly%20on%20Solana%20transaction%20v1) · [Share on Reddit](https://www.reddit.com/submit?url=https%3A%2F%2Fgithub.com%2Fnirholas%2Fsolana-firsts&title=solana-firsts%3A%20Publish%20verifiable%20artifacts%20and%20create%20SPL%20tokens%20directly%20on%20Solana%20transaction%20v1)

## Built for AI agents too

Coding agents and LLM tooling can read this repo directly: [AGENTS.md](./AGENTS.md), [llms.txt](./llms.txt), [llms-full.txt](./llms-full.txt). Point an agent at `https://github.com/nirholas/solana-firsts` and it has the context it needs.

## More from the same author

- [All repositories by nirholas](https://github.com/nirholas/nirholas#readme): the full catalog, grouped by topic
- [three.ws](https://three.ws): the platform for 3D AI agents with Solana wallets, a skill marketplace and x402 payments
- Questions or ideas: [open an issue](https://github.com/nirholas/solana-firsts/issues) or [start a discussion](https://github.com/nirholas/solana-firsts/discussions)

## Contributors

[![Contributors](https://contrib.rocks/image?repo=nirholas/solana-firsts)](https://github.com/nirholas/solana-firsts/graphs/contributors)

<!-- /three.ws:growth -->

<!-- nirholas:watermark -->

---

<p align="center">
  Built by <a href="https://github.com/nirholas"><b>nirholas</b></a> · <a href="https://x.com/nichxbt">@nichxbt</a> · <a href="https://github.com/nirholas">github.com/nirholas</a>
</p>

<!-- /nirholas:watermark -->
