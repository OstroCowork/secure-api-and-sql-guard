# Zero-Trust API, SQL & Secret Security Guard (`secure-api-and-sql-guard`)

[![License: Apache-2.0](https://img.shields.io/badge/License-Apache--2.0-blue.svg)](https://www.apache.org/licenses/LICENSE-2.0)
[![Version](https://img.shields.io/badge/Version-v1.0.0-brightgreen.svg)](./CHANGELOG.md)
[![Type](https://img.shields.io/badge/Type-skills-7c3aed.svg)](https://marketplace.ostrojs.com/skills/secure-api-and-sql-guard)
[![Category](https://img.shields.io/badge/Category-security-f59e0b.svg)](https://marketplace.ostrojs.com/skills/secure-api-and-sql-guard)
[![Marketplace](https://img.shields.io/badge/Marketplace-Ostro%20Cowork-0ea5e9.svg)](https://marketplace.ostrojs.com/skills/secure-api-and-sql-guard)
[![Team](https://img.shields.io/badge/Team-%40OstroCowork%2Fskills-1f2937.svg)](https://github.com/OstroCowork/secure-api-and-sql-guard)

Audits and hardens code against SQL injection, path traversal, SSRF, secret leakage, and privilege escalation.

---

## Package Files

| File | Purpose |
| :--- | :--- |
| [`ostro.manifest.json`](./ostro.manifest.json) | Canonical skill package manifest, governance metadata, and repository links |
| [`SKILL.md`](./SKILL.md) | Primary skill instructions, frontmatter metadata, and zero-trust security controls |
| [`scripts/check-secret-patterns.mjs`](./scripts/check-secret-patterns.mjs) | Helper Node script outputting JSON reminder to verify zero hardcoded `sk-` / `Bearer` / `private_key` literals |
| [`CHANGELOG.md`](./CHANGELOG.md) | Release history (`1.0.0` baseline) |
| [`README.md`](./README.md) | Package overview and documentation |

---

## Scope & Activation

- **Extension Type:** `skills`
- **Category:** `security`
- **Publisher Tier:** `official_default`
- **Audience:** `agent_callable`
- **Removable:** `true`
- **Activation Tags:** `security`, `owasp`, `sql`, `secrets`, `sandbox`

---

## Core Rules & Checklists (`SKILL.md`)

Enforce these mandatory security controls across every backend, IPC, CLI, and database change:

1. **Input & Boundary Validation**
   - Validate all external payloads (HTTP, IPC, CLI, archive paths) with strict schemas before execution.
   - Resolve filesystem paths inside workspace roots and reject `..` or symlink escapes.
2. **SQL & Secret Isolation**
   - Escape/parameterize every SQL literal; enforce `plugin_<slug>__` table prefixes for extensions.
   - Store API keys and tokens exclusively in AES-256-GCM encrypted Vault storage — never log or hardcode secrets.
3. **Outbound Network & Subprocess Safety**
   - Block cloud metadata endpoints (`169.254.169.254`, `metadata.google.internal`) and avoid shell interpolation of untrusted strings.

---

## Included Scripts (`scripts/`)

- **[`scripts/check-secret-patterns.mjs`](./scripts/check-secret-patterns.mjs)** — Executable Node.js ESM helper (`#!/usr/bin/env node`) that outputs `{ ok: true, rule: "Verify zero hardcoded sk- / Bearer / private_key literals in staged diff." }` as a structured pre-commit/audit check reminder.

---

## Install & Links

- **Ostro Marketplace:** [https://marketplace.ostrojs.com/skills/secure-api-and-sql-guard](https://marketplace.ostrojs.com/skills/secure-api-and-sql-guard)
- **Repository:** [https://github.com/OstroCowork/secure-api-and-sql-guard](https://github.com/OstroCowork/secure-api-and-sql-guard)
- **Issues:** [https://github.com/OstroCowork/secure-api-and-sql-guard/issues](https://github.com/OstroCowork/secure-api-and-sql-guard/issues)

---

Copyright © 2026 Amar Kumar Singh (OstroJS / Ostro Cowork) — Apache-2.0
