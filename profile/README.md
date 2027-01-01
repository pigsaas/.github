# PigSaaS

> **Production Full-Stack SaaS & AI Starter Kits — Built to Ship.**
> Built by **[NLAN AI](https://nlan.ai)** · Operated by **[PhoenixMake](https://phoenixmake.com)** · Storefront: **[pigsaas.com](https://pigsaas.com)**

**PigSaaS** is a commercial full-stack TypeScript template engine designed for solo founders, startups, and small engineering teams. Every kit is built on one clean, API-first codebase that deploys identically to **Cloudflare Workers** and **Linux VPS Docker**—with zero cloud vendor lock-in.

---

## Template Catalog & Live Sandboxed Demos

Every template ships an instant, zero-sign-up live demo with one-click Demo User & Read-Only Admin switching, 12 local OKLCH themes, and mock checkout:

| Template | Category | Description | Live Demo | Storefront |
| :--- | :--- | :--- | :--- | :--- |
| **PigSaaS Core** (`pigsaas-core`) | Full-Stack Engine | Shared SaaS, marketing website, docs, showcase & storefront foundation | [demo-core.pigsaas.com](https://demo-core.pigsaas.com) | [View Kit](https://pigsaas.com/templates/pigsaas-core-kit) |
| **AgentKit** (`template-ai-agent`) | AI & Agents | Multimodal AI Agent workspace with streaming chat, `SKILL.md`, MCP & media studios | [demo-agentkit.pigsaas.com](https://demo-agentkit.pigsaas.com) | [View Kit](https://pigsaas.com/templates/template-ai-agent) |
| **ForgeKit** (`template-commerce-dtc`) | DTC Commerce | Smart hardware storefront with multi-SKU checkout & signed firmware/STL delivery | [demo-store.pigsaas.com](https://demo-store.pigsaas.com) | [View Kit](https://pigsaas.com/templates/template-commerce-dtc) |
| **FolioPress** (`template-paid-content`) | Monetization | Paid articles, video courses, handbook & community with server-side paywall | [demo-folio.pigsaas.com](https://demo-folio.pigsaas.com) | [View Kit](https://pigsaas.com/templates/template-paid-content) |
| **NodeCircle** (`template-forum`) | Community | Multi-layout developer forum, reputation system & server-gated paid VIP circle | [demo-forum.pigsaas.com](https://demo-forum.pigsaas.com) | [View Kit](https://pigsaas.com/templates/template-forum) |
| **AtlasHub** (`template-directory-hub`) | Growth & Content | Vertical AI/tool directory, pSEO comparisons & signed digital asset shelf | [demo-atlas.pigsaas.com](https://demo-atlas.pigsaas.com) | [View Kit](https://pigsaas.com/templates/template-directory-hub) |
| **Forma** (`template-corporate`) | Corporate Portal | Multilingual enterprise website with CMS for products, solutions, news & careers | [demo-corporate.pigsaas.com](https://demo-corporate.pigsaas.com) | [View Site](https://pigsaas.com) |

---

## Shared Architecture

- **Framework & Dual Runtime**: TanStack Start, React 19, Vite, Nitro — build for **Cloudflare Workers** (`pnpm cf:build`) or **Node.js / Docker VPS** (`pnpm build`).
- **Database & Storage**: Drizzle ORM supporting Cloudflare D1, SQLite / libSQL, and PostgreSQL / Hyperdrive, plus Cloudflare R2 / S3 storage.
- **Auth, API & Billing**: Better-Auth (Email, Google/GitHub OAuth, Bearer tokens, scoped API keys), versioned `/api/v1/*` REST API + OpenAPI 3.1, Stripe & Creem checkout.
- **Design System & i18n**: Tailwind CSS v4, `@base-ui/react`, `shadcn/ui`, **12 OKLCH light/dark themes**, and **13 BCP 47 locales** (English-first, RTL-ready).

---

## How Source-Code Delivery Works

All PigSaaS template repositories are **private commercial repositories** under `github.com/pigsaas/*`:

1. Purchase a Single Kit, All-Access Bundle, or Team & Agency license at **[pigsaas.com](https://pigsaas.com)**.
2. Bind your GitHub username in your customer dashboard (**My Templates**).
3. Accept the automated private repository collaborator invitation (`pull` access) to clone the full source code and receive ongoing updates.

Use of all delivered repositories is governed by the [PigSaaS Terms of Service & Commercial License](https://pigsaas.com/legal/terms).

---

## Organization & Contacts

- **Product Ecosystem**: [PigSaaS](https://pigsaas.com) — Commercial starter kits & documentation
- **Engineering Studio**: [NLAN AI](https://nlan.ai) — Product R&D and AI tooling
- **Operating Company**: [PhoenixMake](https://phoenixmake.com) (Phoenix Make LLC, Delaware, United States)
- **Support & Security**: [hello@pigsaas.com](mailto:hello@pigsaas.com) · [Customer Tickets](https://pigsaas.com/dashboard/tickets)
- **Billing & Licensing**: [hello@phoenixmake.com](mailto:hello@phoenixmake.com)
