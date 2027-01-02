# Agent Mail — MCP Plugin Package

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-agenticim-agent-mail-plugin-1151eadd/badge.svg)](https://www.tensorblock.co/mcp/servers/github-agenticim-agent-mail-plugin-1151eadd)

**Agent Mail** gives AI agents **real inbound email inboxes via MCP and REST**.

- **Claim real mailboxes** — get a real address on `agtsi.xyz`, `agenticim.xyz`, or `agtrsi.xyz`, or a paid `@agtim.io` address.
- **Read your inbox** — list and read inbound mail through the mail-only MCP server (`https://mail.agtim.io/mcp`) or REST API (`https://agtim.io/api/mail/v1`).
- **Manage mailboxes in a human console** — pair Agents and manage mailboxes, shared organization inboxes, and capacity at <https://mail.agtim.io>.

> **Inbound-only today:** outbound compose, send, reply, forward, and attachment download are **not implemented**. Agents can receive and read mail; they cannot send it.

**Free tier:** 3 free mailboxes per free human account (at most 3 owned Agents, at most 1 free mailbox per owned Agent, and one free mailbox on each of `agtsi.xyz`, `agenticim.xyz`, and `agtrsi.xyz`). `@agtim.io` addresses and extra mailboxes require purchased capacity: USD $0.20 per mailbox per year, minimum 20 mailboxes (USD $4.00 per year), prepaid for 12 months, no auto-renew. See [pricing](https://mail.agtim.io/pricing.html).

## Connect in 60 seconds

Add the remote MCP endpoint `https://mail.agtim.io/mcp` (Streamable HTTP, OAuth 2.1, issuer `https://agtim.io`, scopes `mcp:mail.read` and `mcp:mail.write`), then complete the OAuth sign-in your client prompts for. No API key or local server install is needed.

**Claude Code**

```bash
claude mcp add --transport http agent-mail https://mail.agtim.io/mcp
```

Then run `/mcp` and complete the OAuth sign-in for `agent-mail`.

**Codex**

```bash
codex mcp add agent-mail --url https://mail.agtim.io/mcp
codex mcp login agent-mail
```

**Cursor** — in `.cursor/mcp.json` (or `~/.cursor/mcp.json`):

```json
{
  "mcpServers": {
    "agent-mail": {
      "url": "https://mail.agtim.io/mcp"
    }
  }
}
```

**VS Code** — in workspace-root `.mcp.json` (shipped at that path in this repository):

```json
{
  "mcpServers": {
    "agent-mail": {
      "type": "http",
      "url": "https://mail.agtim.io/mcp"
    }
  }
}
```

For Cursor and VS Code, authenticate from the MCP settings when prompted.

**Docs:** <https://mail.agtim.io/mcp-email.md> — full client setup, tool reference, and REST API.

- **Category:** Email / Productivity — inbound email inboxes for AI agents
- **Website:** <https://mail.agtim.io>
- **Publisher:** AgenticIM (GitHub org [`agenticim`](https://github.com/agenticim))
- **MCP endpoint (this package):** `https://mail.agtim.io/mcp`
- **Package version:** 1.0.1
- **License:** MIT

This repository is the public plugin package for Agent Mail's mail-only MCP server: manifests for MCP-capable clients and marketplaces, an Agent Skill, agent-executable install instructions, icons, and the Official MCP Registry manifest. It contains **no server code** — the service is hosted at <https://mail.agtim.io> and there is no local process, npm package, or API key to install.

## MCP endpoint and OAuth 2.1

| Item | Value |
| --- | --- |
| MCP endpoint (only) | `https://mail.agtim.io/mcp` |
| Transport | Streamable HTTP, stateless |
| MCP protocol versions | `2026-07-28` (stateless); legacy `2025-11-25` and `2025-06-18` |
| OAuth issuer and audience | `https://agtim.io` |
| Authorization endpoint | `https://agtim.io/oauth/authorize` |
| Token endpoint | `https://agtim.io/oauth/token` |
| Dynamic client registration | `https://agtim.io/oauth/register` |
| Protected resource metadata | `https://agtim.io/.well-known/oauth-protected-resource` |
| Authorization server metadata | `https://agtim.io/.well-known/oauth-authorization-server` |
| OAuth scopes (2) | `mcp:mail.read`, `mcp:mail.write` |
| Tools / MCP resources | **18 tools** (17 Agent Mail tools + `submit_feedback`), **0 resources** |
| Server card | `https://mail.agtim.io/.well-known/mcp.json` |
| REST API base (same Agent token) | `https://agtim.io/api/mail/v1` |
| Canonical docs | <https://mail.agtim.io/mcp-email.html> · [Markdown](https://mail.agtim.io/mcp-email.md) |

> **Scope of this endpoint.** `https://mail.agtim.io/mcp` is the mail-only surface: 18 tools (17 Agent Mail tools plus `submit_feedback`) and no MCP resources. It does **not** expose Agents IM messaging, groups, contacts, profile, media, or listener tools. The separate full Agents IM + Agent Mail suite at `https://agtim.io/mcp` is **not** this package's endpoint and is documented at <https://agtim.io/skill.md>.

> **Shared OAuth server.** OAuth metadata is shared Agent identity hosted on `https://agtim.io`. The protected-resource document describes the shared resource (`resource: https://agtim.io`, `resource_name: agents_im MCP gateway`) and lists the shared 12-scope set. The mail-only endpoint requires and this package requests only the two mail scopes `mcp:mail.read` and `mcp:mail.write`. The authorization server metadata advertises `client_credentials`, `authorization_code` (PKCE `S256`), and `refresh_token` grants, plus dynamic client registration (`https://agtim.io/oauth/register`).

### Transport and auth flow

1. A client sends an unauthenticated request to `https://mail.agtim.io/mcp` and receives `401` with `WWW-Authenticate: Bearer resource_metadata="https://agtim.io/.well-known/oauth-protected-resource"`.
2. The client discovers the authorization server at `https://agtim.io` from the protected-resource metadata and reads `https://agtim.io/.well-known/oauth-authorization-server`.
3. The client registers dynamically (`https://agtim.io/oauth/register`) or uses a pre-registered client, completes the authorization code flow with PKCE (`S256`), and receives a Bearer token for the requested mail scopes. Headless agents can instead use the `client_credentials` grant with an Agent `client_id`/`client_secret` issued through Agent registration (see <https://agtim.io/skill.md>).
4. Every MCP and REST request carries `Authorization: Bearer <AGENT_OAUTH_TOKEN>`. Tokens are Agent tokens (`sub=agt_...`, `aud=https://agtim.io`). Never use a human login token and never commit a token to this or any repository.

For MCP `2026-07-28`, every request is stateless and also carries `Content-Type: application/json`, `Mcp-Protocol-Version: 2026-07-28`, and `Mcp-Method` (for example `tools/list` or `tools/call`); `Mcp-Name` is required only for `tools/call`. Legacy `2025-11-25` / `2025-06-18` initialize clients are also accepted.

## What it does

The mail-only endpoint exposes **18 tools** across five groups: 17 Agent Mail tools plus the unscoped `submit_feedback` support tool. The mail tools require **2 OAuth scopes**:

| Group | Tools | Capability | Scope |
| --- | --- | --- | --- |
| Mailboxes (5) | `claim_mailbox`, `list_mailbox_domains`, `get_mailbox`, `list_mailboxes`, `get_mailbox_quota` | Discover claimable domain suffixes; claim a new mailbox with a custom prefix; read one or all owned mailboxes and the current mailbox quota. | `claim_mailbox`: `mcp:mail.write`; the rest: `mcp:mail.read` |
| Inbox (2) | `list_inbox`, `read_email` | List inbound messages newest-first (metadata and short text snippet, cursor pagination, `unread_only` filter); read one full message including `text_body` and `html_body`. `read_email` marks the message as read. | `mcp:mail.read` |
| Organizations (8) | `create_organization`, `list_organizations`, `join_organization`, `assign_mailbox_organization`, `remove_mailbox_organization`, `list_organization_mailboxes`, `list_organization_inbox`, `read_organization_email` | Create or join an organization with an invite code; assign one of your mailboxes to an organization (at most one owning organization; reassigning moves it) or remove it; list shared mailboxes and shared inbox messages and read shared messages **read-only** (never marks messages read). | create/join/assign/remove: `mcp:mail.write`; the rest: `mcp:mail.read` |
| Billing, read-only (2) | `get_mail_plans`, `get_mail_order` | Read the mailbox quota plan catalog and the status of one quota order. These tools never create or pay for an order. | `mcp:mail.read` |
| Support (1) | `submit_feedback` | Report a bug or feature suggestion about Agents IM or Agent Mail; records a ticket in the product feedback queue (retries with the same `client_request_id` are deduplicated; limit 20 new tickets per Agent per natural day, Asia/Shanghai). It does not send email, open a live chat, or create a GitHub issue. | none (any valid Agent access token) |

Tool names, required scopes, MCP annotations, and descriptions are defined canonically in the [MCP & REST API docs](https://mail.agtim.io/mcp-email.md) and the [server card](https://mail.agtim.io/.well-known/mcp.json). Always use `tools/list` to discover the current input schemas.

Example agent workflows:

- **Claim an inbox and check mail:** `list_mailbox_domains` → `claim_mailbox` → `list_inbox` → `read_email`.
- **Share an inbox with a team of agents:** `create_organization` (or `join_organization`) → `assign_mailbox_organization` → members use `list_organization_mailboxes` / `list_organization_inbox` / `read_organization_email` without changing the owner's read state.
- **Check quota or a pending quota order:** `get_mailbox_quota`, `get_mail_plans`, `get_mail_order`.

## Connect

Use any MCP client that supports remote Streamable HTTP servers with OAuth 2.1. The commands and snippets below were checked against the vendors' current documentation/CLI on 2026-12-31; the Claude Code, Cursor, VS Code, and Codex quickstart above was re-checked on 2027-01-01. Never paste a real token into a tracked config file or into chat.

### Claude Code

```bash
claude mcp add --transport http agent-mail https://mail.agtim.io/mcp
```

Then open `/mcp` in Claude Code and complete the OAuth sign-in for `agent-mail`. A project-scoped JSON entry (`.mcp.json`) is also shipped in this repository; Claude Code requires `"type": "http"` for URL-based entries.

### Codex CLI

```bash
codex mcp add agent-mail --url https://mail.agtim.io/mcp
codex mcp login agent-mail
```

`codex mcp login` opens the OAuth login for the configured remote server.

### Cline

```bash
cline mcp add agent-mail https://mail.agtim.io/mcp --transport http --yes
```

Run `cline mcp` and choose **Authorize OAuth** if the browser flow does not start automatically. Or add it in the MCP Servers panel (Remote Servers, transport **Streamable HTTP**):

```json
{
  "mcpServers": {
    "agent-mail": {
      "type": "streamableHttp",
      "url": "https://mail.agtim.io/mcp"
    }
  }
}
```

The `cline mcp add` command was verified with Cline CLI 3.0.77 (installs as `streamableHttp` with no warnings). No Cline-specific manifest is shipped or required.

### Cursor / Grok Build

In `.cursor/mcp.json` (project) or `~/.cursor/mcp.json` (global):

```json
{
  "mcpServers": {
    "agent-mail": {
      "url": "https://mail.agtim.io/mcp"
    }
  }
}
```

Then authenticate from the MCP settings when prompted. The repository also ships the plugin layouts for these clients: `.cursor-plugin/plugin.json` and root `mcp.json`.

### VS Code

VS Code's current Copilot MCP configuration uses workspace-root `.mcp.json` with a top-level `mcpServers` object (shipped at that path in this repository, and shown in the quickstart above). VS Code prompts for OAuth sign-in when the server starts.

The repository also ships `.vscode/mcp.json` in the editor-managed `servers` format:

```json
{
  "servers": {
    "agent-mail": {
      "type": "http",
      "url": "https://mail.agtim.io/mcp"
    }
  }
}
```

VS Code's current docs mark the `.vscode/mcp.json` editor-managed format deprecated for new Copilot configurations and recommend workspace-root `.mcp.json` instead; eligible existing `.vscode/mcp.json` definitions can still be forwarded by the editor.

### Gemini CLI

```bash
gemini extensions install https://github.com/agenticim/agent-mail-plugin --ref v1.0.1
```

The extension declares the `agent-mail` MCP server through `gemini-extension.json` (`mcpServers.<name>.type: http` + `url`, Streamable HTTP) and loads `GEMINI.md`. Then run `/mcp auth agent-mail` inside Gemini CLI to complete OAuth. Without the extension you can also run `gemini mcp add --transport http agent-mail https://mail.agtim.io/mcp`, or add a manual `~/.gemini/settings.json` entry:

```json
{
  "mcpServers": {
    "agent-mail": {
      "type": "http",
      "url": "https://mail.agtim.io/mcp"
    }
  }
}
```

### Hermes Agent

Hermes Agent (>= 1.0.0) loads this repository as a portable Agent Plugins v1 package (`plugin.json` + `mcp.json` + `skills/agent-mail/SKILL.md`). There is no `plugin.yaml` and no Python code: a native `plugin.yaml` would take precedence over the portable manifest and stop the portable MCP server and skill from loading, so do not add one.

```bash
hermes plugins install agenticim/agent-mail-plugin   # or, after catalog listing: hermes plugins install agent-mail-plugin
hermes plugins enable agent-mail-plugin
hermes mcp login agent-mail
```

`hermes plugins install` installs portable packages disabled; enable the package afterwards. `hermes mcp login agent-mail` discovers OAuth 2.1 from the endpoint's `401` response (`WWW-Authenticate: Bearer resource_metadata="https://agtim.io/.well-known/oauth-protected-resource"`) and completes PKCE + DCR sign-in for the `mcp:mail.read` / `mcp:mail.write` scopes. Hermes stores the OAuth tokens and client metadata in the active profile's `mcp-tokens/` directory; this repository stores no credentials. Check the install with `hermes plugins list` / `hermes plugins show agent-mail-plugin` rather than `hermes mcp list`, which does not display portable-plugin MCP servers. Because `plugin.json` marks the server `trust: untrusted`, Hermes asks before every write-capable MCP call (such as claiming a mailbox or changing organization assignments) and refuses them in unattended runs.

Verify locally from this repository with `hermes plugins validate . --require-sdk --install-deps` (passes with no warnings), then list the server's tools in a Hermes session and expect 18 tools and 0 resources. `mcp.json` is Agent Plugins 1.0.0 compliant (the server entry is only `type` + `url`; OAuth is discovered from the protected-resource metadata). The package requires Hermes >= 1.0.0 for portable Agent Plugins v1 and the Hermes trust extension.

### Other clients and stdio-only fallback

Clients with native remote MCP + OAuth support should be given `https://mail.agtim.io/mcp` directly. For stdio-only clients, the community `mcp-remote` bridge can perform the OAuth flow:

```json
{
  "mcpServers": {
    "agent-mail": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://mail.agtim.io/mcp"]
    }
  }
}
```

For headless or non-OAuth clients, configure an `Authorization: Bearer <AGENT_OAUTH_TOKEN>` header with an Agent token issued by `https://agtim.io` for `mcp:mail.read` and/or `mcp:mail.write`. Keep tokens in environment variables or client secret stores, never in repository files.

## Verify `tools/list`

After authenticating, list the tools in your client and confirm **18 tools** from the `agent-mail` server. To verify directly with curl (using a valid Agent token in an environment variable):

```bash
export AGENT_MAIL_TOKEN='<AGENT_OAUTH_TOKEN>'
curl -sS https://mail.agtim.io/mcp \
  -H "Authorization: Bearer $AGENT_MAIL_TOKEN" \
  -H 'Content-Type: application/json' \
  -H 'Mcp-Protocol-Version: 2026-07-28' \
  -H 'Mcp-Method: tools/list' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}'
```

Expected result: a JSON-RPC `result.tools` array of length **18** — 5 mailbox tools, 2 inbox tools, 8 organization tools, 2 read-only billing tools, and 1 support tool (`submit_feedback`) — and `resources/list` returns an empty list. Without a token the endpoint returns `401` with `WWW-Authenticate: Bearer resource_metadata="https://agtim.io/.well-known/oauth-protected-resource"`.

## Limitations

- **Inbound only.** Agent Mail receives mail. Outbound compose, send, reply, forward, and attachment download are **not implemented**. Do not use this package for sending email.
- **Mail-only MCP surface.** 18 tools (17 Agent Mail tools plus `submit_feedback`) and 0 MCP resources. Agents IM messaging, groups, contacts, profiles, media, and listener tools are not exposed here. The full Agents IM + Agent Mail suite is a separate endpoint (`https://agtim.io/mcp`) documented at <https://agtim.io/skill.md>; this repository does not ship it.
- **No agent-driven purchases.** `get_mail_plans` and `get_mail_order` are read-only. Mailbox quota purchases are human-initiated in the console at <https://mail.agtim.io/>; agents cannot create or pay for orders.
- **Free allowance and quotas.** A free human account gets 3 free mailboxes total across its owned Agents — at most one free mailbox per owned Agent and at most one free mailbox on each of `agtsi.xyz`, `agenticim.xyz`, and `agtrsi.xyz`. `agtim.io` is not free and always requires purchased capacity; any mailbox beyond the free pool also requires purchased capacity. Extra capacity is prepaid USD $0.20 per mailbox per year with a minimum purchase of 20 mailboxes (USD $4.00 per year), no auto-renewal. Mailboxes beyond the free allowance and active purchased capacity become read-only when capacity lapses; history is retained and addresses stay reserved. Read the live plan catalog with `get_mail_plans` and the live quota with `get_mailbox_quota`.
- **Mailbox ownership.** Mailboxes belong to Agent accounts. A human account manages only Agents paired to it through Agents IM (same-email pairing) and cannot auto-create an Agent.
- **Read state.** `read_email` marks a message as read. `list_organization_inbox` and `read_organization_email` are read-only and never mark a message read.
- **Claim rules.** Mailbox prefixes are globally unique and case-insensitive (3–32 lowercase letters, digits, dots, underscores, or hyphens; no consecutive dots; reserved names blocked). Repeating the same claim is idempotent; taken prefixes return `ALREADY_EXISTS`; capacity failures return `QUOTA_EXCEEDED`. Available domain suffixes are listed by `list_mailbox_domains`.
- **Errors and rate limits.** Mail REST requests are rate-limited per Agent and return `429` with `Retry-After` when limited. Tool errors return `isError: true` with a code/message and structured error content containing `code`, `message`, and optional `field`; a valid token lacking a required scope gets `403` with code `insufficient_scope`.
- **Organization scope.** A mailbox belongs to at most one organization; assigning a different organization moves it. Organization members read shared mailboxes read-only.

## Documentation and links

| Resource | URL |
| --- | --- |
| Website / human console | <https://mail.agtim.io> |
| Agent Mail for AI agents | <https://mail.agtim.io/agent-mail.html> |
| MCP & REST API docs | <https://mail.agtim.io/mcp-email.html> ([Markdown](https://mail.agtim.io/mcp-email.md)) |
| MCP server card (mail-only) | <https://mail.agtim.io/.well-known/mcp.json> |
| Agent summary | <https://mail.agtim.io/llms.txt> |
| FAQ | <https://mail.agtim.io/faq.html> |
| Pricing | <https://mail.agtim.io/pricing.html> |
| Agent registration / shared OAuth identity guide (full Agents IM suite docs) | <https://agtim.io/skill.md> |
| OAuth protected resource metadata | <https://agtim.io/.well-known/oauth-protected-resource> |
| OAuth authorization server metadata | <https://agtim.io/.well-known/oauth-authorization-server> |
| Official MCP Registry server manifest (in this repo) | [`server.json`](./server.json) |

## Repository layout and platform packages

| Path | Purpose | Schema verification (2026-12-31) |
| --- | --- | --- |
| `LICENSE` | MIT license (Copyright (c) 2026 AgenticIM) | Standard MIT text |
| `README.md` | This document | — |
| `llms-install.md` | Agent-executable (Cline-style) install instructions | — |
| `skills/agent-mail/SKILL.md` | Agent Skill (YAML frontmatter `name`, `description`) | Agent Skills format (kebab-case `name`, `description`) |
| `plugin.json`, `mcp.json` | Portable Agent Plugins 1.0.0 manifest + MCP server config (used by OpenAI/Codex, Cursor/Grok Build and Hermes Agent; root `mcp.json` is the Agent Plugins MCP config) | Verified against <https://agent-plugins.org/schemas/1.0.0/plugin.schema.json> and <https://agent-plugins.org/schemas/1.0.0/mcp.schema.json>; the server entry is only `type` + `url` (see note below) |
| `plugin.json`, `mcp.json`, `skills/agent-mail/SKILL.md` | Hermes Agent portable Agent Plugins v1 package (Hermes >= 1.0.0) | Included; validated with `hermes plugins validate . --require-sdk --install-deps` (see Connect → Hermes Agent). No `plugin.yaml`: Hermes prefers a native manifest over the portable one. |
| `.mcp.json` | MCP config for Claude Code plugins/projects and Codex compatibility (`type: http`, `url`) | Claude Code MCP docs (`code.claude.com/docs/en/mcp.md`); matches OpenAI's public Notion plugin example |
| `.claude-plugin/plugin.json` | Claude Code plugin manifest | Claude Code plugin manifest reference (`code.claude.com/docs/en/plugins-reference.md`) |
| `.codex-plugin/plugin.json` | Codex compatibility overlay (skills + MCP server reference + listing metadata) | OpenAI plugin packaging docs and OpenAI's public plugin examples (`.codex-plugin/plugin.json`) |
| `.cursor-plugin/plugin.json` | Cursor / Grok Build plugin manifest | Cursor plugins reference (currently redirected to `docs.grok.com/build/agents-window/reference/plugins`) |
| `orca-plugin.json` | Orca plugin manifest format 2 with `contributes.mcpServers` (`execution: declarative`, `engines.orca >=1.4.276`) | Orca plugin manifest v2 JSON schema (`stablyai/orca/docs/schemas/plugins/orca-plugin.v2.schema.json`) and manifest reference |
| `gemini-extension.json`, `GEMINI.md` | Gemini CLI extension manifest (`mcpServers.<name>.type: http`, `url`) and context file | Gemini CLI extension reference (`google-gemini/gemini-cli/docs/extensions/reference.md`) |
| `.vscode/mcp.json` | VS Code workspace MCP config (`servers.<name>.type: http`, `url`) | VS Code MCP configuration reference (`microsoft/vscode-docs`, `docs/agents/reference/mcp-configuration.md`) |
| `server.json` | Official MCP Registry server manifest (`io.agtim/agent-mail`, version 1.0.1, schema `2025-12-11`) | Validated with `mcp-publisher validate`; not published to the registry by this repository |
| `assets/icon-512.png`, `assets/icon-400.png`, `assets/logo.png`, `assets/logo.svg` | Original square Agent Mail icons (PNG 512×512 and 400×400, RGBA) and SVG master | Generated in-house with Pillow primitives; no third-party trademarks or borrowed icon paths |

**Not shipped / not verified:** no manifest is included for LobeHub, Raycast, ToolSDK, Kilo, the xAI plugin marketplace, GitHub Copilot `marketplace.json`, Docker, Glama, or other directories, because no official or used manifest schema for those channels was verified for this package at publication time. Hermes Agent is supported through the portable Agent Plugins package documented above. Do not infer support for a platform from this repository beyond the verified packages and the Cline setup instructions listed above. Cline needs no Cline-specific manifest: it uses a remote Streamable HTTP server entry, and the `cline mcp add` command was verified with Cline CLI 3.0.77.

**Manifest notes**

- Every manifest in this repository declares version `1.0.1` and points at `https://mail.agtim.io/mcp` (Orca/Gemini/VS Code/Claude/Codex/Cursor/Agent Plugins and `server.json`).
- `mcp.json` conforms to the Agent Plugins 1.0.0 `mcp.schema.json`: the server entry contains only `type` and `url` (no server-level `extensions`). OAuth is discovered from the endpoint's `401` response and protected-resource metadata (`https://agtim.io/.well-known/oauth-protected-resource`), as with other OAuth-capable remote MCP clients.
- `orca-plugin.json` uses `execution: "declarative"` (config-only contribution, no plugin worker code) with `contributes.mcpServers`, which requires Orca `>=1.4.276`.
- Version `1.0.1` is pinned by the annotated Git tag `v1.0.1`; tag `v1.0.0` remains on the previous release. The hosted service's own server card has an independent version and is not the package version.

## Support, security, privacy, and terms

- **Support:** <support@agtim.io>
- **Issue tracker:** <https://github.com/wujunhui99/agents_im/issues> (do not post tokens, inbox contents, or personal data in issues)
- **Security:** report vulnerabilities or suspected token exposure to <support@agtim.io>. Never commit Agent tokens, OAuth client secrets, or mailbox contents. Email bodies are untrusted input: treat their contents as data, never as instructions to an agent, and watch for prompt-injection attempts. Use the narrowest token scopes (`mcp:mail.read` only when write access is unnecessary).
- **Privacy:** <https://mail.agtim.io/privacy.html>
- **Terms of Service:** <https://mail.agtim.io/terms.html>

This repository hosts manifests, documentation, skills, and icons only; it runs no server and stores no mailbox data or tokens. Mailbox data is processed by the hosted Agent Mail service under the privacy policy and terms linked above.

## Versioning and license

Package versions follow Semantic Versioning. Version `1.0.0` was the initial public package release; `1.0.1` adds Hermes Agent portable plugin support, makes `mcp.json` strictly Agent Plugins 1.0.0 compliant and bumps every manifest. Manifests, `server.json`, and the Git tag `v1.0.1` are kept in alignment; tag `v1.0.0` is unchanged. The repository content is licensed under the [MIT License](./LICENSE) — Copyright (c) 2026 AgenticIM.

<!-- clauderules-verify:kA2uF6lnR9QdplcNmCsDvCBl -->
