# wacrm: your own WhatsApp CRM

> Published by **Manish Yadav ([MrRaoAI](https://mrraoai.com))**. A self-hosted CRM for WhatsApp with a shared inbox,
> contacts, sales pipelines, broadcasts, no-code automations and AI replies, on Meta's official WhatsApp Business API.

[![License: MIT](https://img.shields.io/badge/License-MIT-violet.svg)](./LICENSE)

**Full setup guide, in English and Hinglish: [mrraoai.com](https://mrraoai.com/resources/whatsapp-crm-free-wacrm-setup-guide)**

## What you get out of the box

- **Shared inbox** on the official WhatsApp Business API — multiple
  agents working one number, per-conversation assignment, status, and
  notes.
- **Contacts + tags + custom fields**, CSV import, deduplication.
- **Sales pipelines** (Kanban) with deals linked to conversations.
- **Broadcasts** with Meta-approved templates, delivery + read
  tracking, per-recipient variable substitution.
- **No-code automations** — triggers on inbound messages, new
  contacts, keywords, or schedule; conditional branches, waits,
  tags, webhooks. Visual builder.
- **AI reply assistant** — bring your own OpenAI or Anthropic key
  (stored encrypted; no per-seat AI fee, your data stays yours).
  One-click AI-drafted replies in the inbox, plus an optional
  auto-reply bot with a per-conversation cap and clean human handoff.
  Add a **knowledge base** (FAQs, policies, product docs) and it
  answers from your own content — hybrid retrieval (Postgres full-text,
  or semantic pgvector when an embeddings key is set).
- **Real-time dashboard** — response times, daily volume, pipeline
  value, cross-module activity feed.
- **Team accounts** — invite teammates by link, role-based access
  (owner / admin / agent / viewer), ownership transfer. Every install
  is account-scoped, so one shared inbox can be staffed by a whole
  team. Solo use stays single-user with zero setup.
- **Account management** — email, password, avatar, global sign-out.
- **Public REST API** (`/api/v1`) with scoped, revocable API keys —
  build your own automations on top of your CRM. See
  [docs/public-api.md](./docs/public-api.md).
- **MCP server** — drive your CRM from Claude, Cursor, and other AI
  assistants over the [Model Context Protocol](https://modelcontextprotocol.io).
  Read-only by default, opt-in writes. See [docs/mcp.md](./docs/mcp.md)
  (server in [`mcp-server/`](./mcp-server)).

## Quick start

You need Node.js 22.12 or newer, a Supabase project and a Meta for Developers app.

```bash
git clone https://github.com/AgentMrX/whatsapp-crm.git
cd whatsapp-crm
npm install
cp .env.example .env.local   # fill in your Supabase and Meta values
npm run dev
```

Open <http://localhost:3000/signup>. The [setup guide](https://mrraoai.com/resources/whatsapp-crm-free-wacrm-setup-guide)
covers the database, the WhatsApp connection and putting it online.

It runs on any host that supports Node.js 22. For containers, see [docs/docker.md](./docs/docker.md).

## What it costs

The software has no monthly fee. Hosting, larger Supabase plans, Meta's message charges and any AI key you add are separate.

## More docs

- [WhatsApp connection troubleshooting](./docs/whatsapp-connection-troubleshooting.md)
- [Several WhatsApp Business Accounts on one install](./docs/multi-waba.md)
- [Auth emails](./docs/auth-emails.md)
- [Rotating the encryption key](./docs/encryption-key-rotation.md)
- [Public API](./docs/public-api.md) and [MCP server](./docs/mcp.md)

## Stack

Next.js 16, React 19, TypeScript, Tailwind v4, Supabase and the Meta Cloud API.

## Follow

Instagram: [@mrraoai](https://instagram.com/mrraoai) (English) and [@aibymrrao](https://instagram.com/aibymrrao) (Hindi)

## License

[MIT](./LICENSE). You can use it, change it, brand it and sell it. Keep the LICENSE file, including its copyright notices.

Not made or approved by Meta or WhatsApp.
