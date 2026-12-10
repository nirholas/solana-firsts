# AGENTS.md

Operating notes for AI coding agents (Claude Code, Codex, Cursor, Copilot and others) working in this repository. Everything here is derived from the files actually in the tree, so trust it over guesses, and update it when the facts change.

## What this repository is

Firsts is a non-custodial browser studio (Vite, React 19, TypeScript) that publishes files, images, agents and text as `firsts/1` envelopes in Solana Memo transactions, and launches Token-2022 coins whose name, artwork and links live in the mint account. A small Cloudflare Pages Functions resolver reads chain state and serves it to wallets and social cards. There is no database or backend of record.

- Homepage: https://solana-firsts.pages.dev
- Source: https://github.com/nirholas/solana-firsts
- License: Apache License 2.0 (see the LICENSE file)
- Wire format: `PROTOCOL.md` (`firsts/1` artifacts, `firsts/token/2` coin metadata)

## Repository layout

- `src/App.tsx`, `src/components/`: the studio UI (Inscribe, Verify, Launch, Vanity keys).
- `src/lib/`: protocol code with colocated `*.test.ts` (`artifacts`, `reader`, `transactions`, `launch`, `chain-read`, `vanity`, `wallets`, `config`).
- `src/workers/`: browser workers (vanity key search).
- `functions/`: Cloudflare Pages Functions. `api/token/[cluster]/[mint]`, `api/artifact/[cluster]`, and `t/[cluster]/[mint]` (token page with rewritten social tags). They import `src/lib/chain-read.ts`, so the browser and the resolver cannot disagree.
- `public/`: `_headers` (CSP and security headers), `robots.txt`, `sitemap.xml`, `llms.txt`, manifest and favicon.
- `scripts/`: `devnet-simulate.ts` and `devnet-smoke.ts`.
- `docs/`: architecture, resolver, RPC and indexing, deployment, operations, testing, user guide.
- `PROTOCOL.md`, `AUDIT.md`, `CHANGELOG.md`, `SECURITY.md`, `CONTRIBUTING.md`.

## Setup

Node.js 22.20+ (or 24.5+). Use `npm ci`; the repo is locked by `package-lock.json`.

```bash
npm ci
```

## Commands

| Task | Command |
|---|---|
| dev | `npm run dev` |
| build | `npm run build` |
| test | `npm test` |
| lint | `npm run lint` |
| check (lint, tests, tsc, build) | `npm run check` |
| simulate every real transaction on devnet, no funds | `npm run smoke:simulate` |

Run the test and lint commands above before you consider a change finished. If a command fails on code you did not touch, say so in your report instead of silently skipping it.

## Conventions

- `.env` files are gitignored; never commit credentials, and read configuration from environment variables.
- Commit messages follow Conventional Commits (`type(scope): summary`), matching the existing history.
- Read `CONTRIBUTING.md` before opening a pull request.
- User-visible changes get an entry in `CHANGELOG.md`.
- Changing the envelope or coin metadata format means changing `PROTOCOL.md`, `src/lib/reader.ts` and its tests together; independent readers depend on the wire format.
- Update `public/_headers` (the CSP `connect-src`) whenever an RPC endpoint origin changes.
- Never put a secret in a `VITE_*` variable; they are shipped to the browser. Resolver secrets are Pages environment variables (`SOLANA_RPC_MAINNET`, `SOLANA_RPC_DEVNET`).
- Onchain bytes are untrusted. The resolver serves them sandboxed and never renders HTML inline.
- Production deploys are manual (`npm run build`, then `npx wrangler pages deploy dist --project-name solana-firsts`).
- Read the surrounding code before adding to it, and match its naming, file organisation and error-handling style.
- Keep `README.md` accurate: if a change alters behaviour, commands or configuration, update the docs in the same commit.
- Do not leave TODO comments, stub functions, placeholder data or commented-out code behind. Finish what you start or leave it out.
- Small, focused commits with a subject line that describes the change, not the act of committing.

## Where to raise things

- Bugs and feature requests: https://github.com/nirholas/solana-firsts/issues
- Questions and ideas: https://github.com/nirholas/solana-firsts/discussions
- Security issues: follow `SECURITY.md`, never a public issue.
