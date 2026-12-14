# tctc-mcp

[![npm version](https://img.shields.io/npm/v/tctc-mcp)](https://www.npmjs.com/package/tctc-mcp)

An MCP server exposing [ERC-7303](https://eips.ethereum.org/EIPS/eip-7303)
(Token-Controlled Token Circulation) roles to AI agents: agents check
their own on-chain permissions, and human principals grant/revoke them
by minting/burning control tokens — no permission server required.

Status: **v0.4.0** — adds agent identity: each agent is an EOA, and the
control tokens it holds are its permissions, shown to humans on the
dashboard through a link signed by the agent key (below). It builds on
v0.3's timed roles with gasless auto-expiry and v0.2's IERC7303
auto-discovery. Published on npm
([`tctc-mcp`](https://www.npmjs.com/package/tctc-mcp)) and unit-tested;
the grant → check → revoke → check and grant-for-75s → auto-expiry
flows were verified end-to-end against the Sepolia demo deployment
through a real MCP client.

## Demo video (6 minutes)

[![Watch the 6-minute demo video: Grant once. Revoke everywhere.](docs/tctc-ica2026-video-thumb.png)](https://www.youtube.com/watch?v=TfY5YMLWOZA)

*The demo part of the IEEE ICA 2026 talk “Grant Once, Revoke
Everywhere”. Mika grants her AI coding agent one token, and four
applications — two MCP servers, a web API and a smart contract — accept
it. Her employer adds a 30-minute pass that expires with no transaction.
When the agent drifts off task, one burn closes every door at once. The
dashboard scenes are recorded live on Sepolia, with waits for blocks sped
up.*

The earlier [60-second demo](https://www.youtube.com/watch?v=o547bwYT32A)
shows the same kill switch from inside an MCP client: the agent verifies
its role on-chain and mints an NFT, and refuses the next mint once the
role token is burned.

## Quick start

The package is published on npm, so no clone or build is needed — `npx`
fetches and runs it directly:

```bash
# 1. Get a config. The secret-free Sepolia demo config needs no API keys:
curl -fsSLO https://raw.githubusercontent.com/kofujimura/tctc-mcp/main/examples/config.sepolia.agent.json

# 2. Register with your MCP client, e.g. Claude Code
#    (read-only mode: only query tools are registered)
claude mcp add tctc -- npx -y tctc-mcp --config "$PWD/config.sepolia.agent.json"

# Admin mode (principal side): grant_role / revoke_role also registered.
# Provide the issuer key ONLY via the environment:
claude mcp add tctc-admin --env TCTC_ADMIN_PRIVATE_KEY=0x... \
  -- npx -y tctc-mcp --config "$PWD/config.sepolia.json"
```

Or in a project-scoped `.mcp.json`:

```json
{ "mcpServers": { "tctc": { "command": "npx",
    "args": ["-y", "tctc-mcp", "--config", "examples/config.sepolia.agent.json"] } } }
```

A fuller registration example is in
[examples/claude.mcp.json](examples/claude.mcp.json). The admin private
key is only ever read from the `TCTC_ADMIN_PRIVATE_KEY` environment
variable; configs containing anything that looks like a private key are
rejected at startup.

### Using tctc-mcp from your own app

The **only supported entry point is the `tctc-mcp` bin** — spawn it via
`npx --no-install tctc-mcp` (or `node_modules/.bin/tctc-mcp`). Never
reference the package's `dist/` files directly: they are internal,
their layout is unversioned, and the package's `exports` field refuses
deep imports. A minimal MCP-SDK client example (the pattern for a web
backend) is in
[examples/client-stdio.mjs](examples/client-stdio.mjs); the release
pipeline verifies the packed bin end-to-end
([scripts/verify-pack.mjs](scripts/verify-pack.mjs)).

## Web application starter

Want to see `tctc-mcp` protecting a real API route?

[`tctc-openai-starter`](https://github.com/kofujimura/tctc-openai-starter)
is a standalone Next.js starter that verifies wallet ownership with
Sign-In with Ethereum, checks the configured role through `tctc-mcp`,
and calls OpenAI only when the on-chain gate grants access.

Use it as a [GitHub template](https://github.com/new?template_name=tctc-openai-starter&template_owner=kofujimura).

## Token-gating any MCP server: tctc-gate

The reverse direction lives in this repo too:
[`tctc-gate`](gate/) ([npm](https://www.npmjs.com/package/tctc-gate)) is a
transparent stdio proxy that puts an ERC-7303 role check in front of **any
existing MCP server, unmodified** — deny comes back with a grant URL that
opens the dashboard pre-filled. tctc-mcp lets agents *ask* about roles;
tctc-gate *enforces* them at the boundary:

```sh
npx -y tctc-gate --config gate.json -- npx -y some-mcp-server …
```

## Tools

| Tool | Mode | Purpose |
|---|---|---|
| `whoami` | both | This agent's own EOA (from `.env.local`) + a signed dashboard link |
| `list_roles` | both | Configured roles and their control tokens |
| `check_role` | both | Does an account hold a role? (live `balanceOf`, with evidence) |
| `check_all_roles` | both | Session-start self-assessment across all roles |
| `discover_roles` | both | Introspect **any** contract via `IERC7303` — no role config needed |
| `resolve_agent` | both* | ERC-8004 `agentId` → owner / agentURI / agentWallet / ERC-6551 TBA |
| `grant_role` | admin | Mint the control token to a subject |
| `revoke_role` | admin | Burn the subject's control token — the kill switch |

\* registered only when the config has an `identity` section.

Subjects can be given as a raw `address`, as an ERC-8004 `agentId`
(resolved to its ERC-6551 Token Bound Account, the recommended binding
target), or omitted to use the agent's own key (below) or the config's
`self`.

## Agent identity: an agent is an EOA (v0.4)

Give each agent its own key in the folder it runs from, and its
permissions become visible to humans as tokens:

```bash
cd my-agent/                                # where the agent (e.g. Claude Code) starts
npx -y tctc-mcp agent init --name "Alice"   # writes .env.local: TCTC_AGENT_PRIVATE_KEY=… (mode 0600)
```

- When tctc-mcp starts in that folder it reads `.env.local`, and the
  agent's address becomes the default subject: `check_all_roles` with no
  arguments answers "what am **I** allowed to do?"
  (`subjectResolvedVia: "agent-key"`).
- It prints a **dashboard link signed by the agent key** (also via the
  `whoami` tool or `npx tctc-mcp agent link`). Open it once: the
  [dashboard](https://tctc-mcp.vercel.app/) verifies the signature and
  adds the agent under *Your agents*, which from then on shows the
  control tokens the agent holds — and what they let it do — live.
- Restart the agent in the same folder and it is the same account, so
  tokens it already holds are visible on the dashboard immediately.
- Only `TCTC_AGENT_PRIVATE_KEY`, `TCTC_AGENT_NAME` and
  `TCTC_DASHBOARD_URL` are read from `.env.local`; the admin key never
  is. The agent key only derives the address and signs the link — it
  never signs transactions, and is never logged or returned. Keep
  `.env.local` out of version control.

## IERC7303 auto-discovery (v0.2)

ERC-7303 now defines an introspection interface
([ethereum/ERCs#1872](https://github.com/ethereum/ERCs/pull/1872), merged
2026-07-11): compliant contracts expose `hasRole`, control-token getters,
configuration events, and ERC-165 detection (interfaceId `0x4ee69337`).
tctc-mcp uses it two ways:

- **`target` roles** — a role config names only the target contract;
  the server reads which control tokens gate the role *from the contract
  itself*, and the verdict is the target's own `hasRole()` answer:

  ```json
  "roles": { "MINTER_ROLE": {
      "target": { "address": "0x4C0a78803D47154B9C6F42EC4AEbab2D1C94c97D" } } }
  ```

- **`discover_roles`** — introspect any address at run time, with no
  role configuration at all. Non-compliant contracts report
  `supportsIERC7303: false`; static `controlTokens` configs remain the
  fallback for pre-IERC7303 deployments.

Working example: [examples/config.sepolia.discovery.json](examples/config.sepolia.discovery.json)
(secret-free, public RPC), verified live by `scripts/e2e-discovery.mjs`.

## Timed roles: gasless auto-expiry (v0.3)

Delegation to an agent is usually *short-term* — "mint for one hour",
"act for the duration of this task". With an **expiring control token**
([`ExpiringControlTokens`](https://sepolia.etherscan.io/address/0xb5abB6c060ed287e8B25aD121c8B46eE404fF09b#code)),
`balanceOf()` returns 0 once the holder's expiry passes, so the role
revokes **by itself, with no transaction** — even if the principal
forgets, goes offline, or loses keys. The ERC-7303 target contract
needs no changes at all (the Sepolia expiry demo target is a
byte-for-byte copy of `TCTCDemoToken`).

- **Granting:** a role whose grant template has `$expiresAt` requires
  an expiry — `grant_role` with `expiresInSeconds: 3600` is
  "grant MINTER_ROLE for one hour":

  ```json
  "admin": { "grant": { "function": "mint(address,uint256,uint64)",
                        "args": ["$subject", "$typeId", "$expiresAt"] } }
  ```

- **Checking:** `check_role` evidence reports `expiresAt` (unix
  seconds) when the control token exposes it, so an agent can
  self-report "this permission expires in 5 minutes".
- **Kill switch unchanged:** expiry is a fail-safe, not a replacement —
  `revoke_role` (issuer burn) still revokes immediately within the
  validity window.

Working example: the `TIMED_MINTER_ROLE` in
[examples/config.sepolia.json](examples/config.sepolia.json), verified
live by `scripts/e2e-expiry.mjs` (grant for 75 s → watch it expire with
no further transaction).

## Human dashboard

**Live: <https://tctc-mcp.vercel.app/>** — while tctc-mcp exposes ERC-7303
roles to AI agents, the [TCTC Dashboard](dashboard/) exposes the same
on-chain state to the humans who manage them. Its first screen shows who
holds what: you (the connected wallet) and your agents, each with the
control tokens it holds and what they open, live; an issuer can grant
and revoke right on an agent's card. Under *Manage* you can inspect any
IERC7303 target, watch `hasRole` verdicts and per-control-token
`balanceOf` evidence live, grant/revoke as the issuer (with timed grants
and countdowns for expiring control tokens), and deploy new
control-token collections straight from a browser wallet. Two clients of
one source of truth: the chain. See
[dashboard/README.md](dashboard/README.md) for details and try-it links.

[![TCTC Dashboard — Mika and her agent Kit; each card is a control token that names its issuer, what it opens and how long it lasts](docs/tctc-dashboard-agents.png)](https://tctc-mcp.vercel.app/?story=ica2026&scene=3)

*The first screen, in story mode (`?story=ica2026`, sample data): Mika's
own Employee ID at the top, and her agent Kit below, holding two tokens
from two issuers that share no administrator.*

*Not just for AI-agent delegation: any ERC-7303 contract works, so the
dashboard doubles as a general-purpose on-chain permission manager —
issue certificate collections, grant and revoke roles, and audit who
holds what, all from a browser wallet.*

## Documents

- [docs/CONCEPT.md](docs/CONCEPT.md) — background and rationale: TCTC as
  the authorization layer for AI agents, its relationship to ERC-8004
  (Trustless Agents) and ERC-6551 (Token Bound Accounts), recommended
  ERC-7303 spec updates, and the adoption strategy.
- [docs/MCP_SERVER_SPEC.md](docs/MCP_SERVER_SPEC.md) — v1 design
  specification (architecture, config, tools, security, roadmap).
- [docs/ERC_DRAFT_EXPIRABLE_1155.md](docs/ERC_DRAFT_EXPIRABLE_1155.md) —
  working draft of a planned ERC, "Expirable ERC-1155 Tokens": the
  standard behind the timed roles above (per-holder expiry, time-aware
  `balanceOf`, `expiresAt`/`ExpiryUpdated`, interface ID `0x300e616b`).
  Not yet submitted to ethereum/ERCs; feedback welcome.
- [docs/TEST_REPORT.md](docs/TEST_REPORT.md) — v1 test report: 24 unit
  tests and the live Sepolia E2E (on-chain kill-switch cycle through a
  real MCP client).
- [examples/config.sepolia.json](examples/config.sepolia.json) —
  concrete config for the Sepolia demo deployment (primary roles,
  static bindings) and the TCTC repo's `MyComplexToken` sample
  (`COMPLEX_*` roles, resolved via IERC7303 `target` discovery).
- [examples/config.sepolia.agent.json](examples/config.sepolia.agent.json)
  — secret-free agent-side config for the same demo deployment (public
  RPC, no API keys); the one used in the Quick start above.
- [examples/config.sepolia.discovery.json](examples/config.sepolia.discovery.json)
  — IERC7303 auto-discovery variant: no control tokens configured, the
  target contract explains its own role structure.
- [examples/contracts/](examples/contracts/) — sources of the demo
  contracts deployed on Sepolia (`AgentControlTokens`,
  `TCTCDemoToken`, `ERC7303`, `IERC7303`).

## Demo deployment (Sepolia, Etherscan-verified)

- `AgentControlTokens` (soulbound, issuer-burnable ERC-1155):
  [`0x12342A7F0190B3AF3F4b47546D34006EDA54eE0B`](https://sepolia.etherscan.io/address/0x12342A7F0190B3AF3F4b47546D34006EDA54eE0B#code)
- `TCTCDemoToken` (ERC-721 + ERC-7303 target, implements the
  [`IERC7303` introspection interface](https://github.com/ethereum/ERCs/pull/1872)
  — `hasRole`, control-token getters, ERC-165 detectable via interfaceId
  `0x4ee69337`):
  [`0x4C0a78803D47154B9C6F42EC4AEbab2D1C94c97D`](https://sepolia.etherscan.io/address/0x4C0a78803D47154B9C6F42EC4AEbab2D1C94c97D#code)
- `ExpiringControlTokens` (soulbound, issuer-burnable ERC-1155 with
  per-holder expiry; time-aware `balanceOf` — the basis of timed roles):
  [`0xb5abB6c060ed287e8B25aD121c8B46eE404fF09b`](https://sepolia.etherscan.io/address/0xb5abB6c060ed287e8B25aD121c8B46eE404fF09b#code)
- Expiry demo target (unmodified `TCTCDemoToken` bytecode bound to the
  expiring control tokens):
  [`0x3eAb11DE9655817A2e2977A486d9D33eBD10c9Ce`](https://sepolia.etherscan.io/address/0x3eAb11DE9655817A2e2977A486d9D33eBD10c9Ce#code)

## Development

```bash
git clone https://github.com/kofujimura/tctc-mcp.git && cd tctc-mcp
npm install && npm run build
node dist/index.js --config examples/config.sepolia.agent.json

npm test                  # unit tests (vitest)
node scripts/e2e-live.mjs # live E2E: spawns the server via MCP stdio client
                          # (needs ALCHEMY_API_KEY; admin phase additionally
                          #  TCTC_ADMIN_PRIVATE_KEY and E2E_SUBJECT)
```

## Related

- Human dashboard (this repo, [`dashboard/`](dashboard/)):
  <https://tctc-mcp.vercel.app/>
- npm package: <https://www.npmjs.com/package/tctc-mcp>
- [`tctc-gate`](gate/) — token-gate any existing MCP server, no
  modification: <https://www.npmjs.com/package/tctc-gate>
- [`tctc-openai-starter`](https://github.com/kofujimura/tctc-openai-starter)
  — Next.js starter for token-gated OpenAI access.
- Agent skill (teaches agents to use TCTC safely; install with
  `npx skills add kofujimura/tctc-skills`):
  <https://github.com/kofujimura/tctc-skills>
- TCTC reference implementation: <https://github.com/kofujimura/TCTC>
