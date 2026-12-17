---
name: Zero-Trust API, SQL & Secret Security Guard
slug: secure-api-and-sql-guard
version: 1.0.0
category: security
tags: [security, owasp, sql, secrets, sandbox]
description: Audits and hardens code against SQL injection, path traversal, SSRF, secret leakage, and privilege escalation.
---

# Zero-Trust API, SQL & Secret Security Guard

Enforce these mandatory security controls across every backend, IPC, CLI, and database change:

1. **Input & Boundary Validation**:
   - Validate all external payloads (HTTP, IPC, CLI, archive paths) with strict schemas before execution.
   - Resolve filesystem paths inside workspace roots and reject `..` or symlink escapes.
2. **SQL & Secret Isolation**:
   - Escape/parameterize every SQL literal; enforce `plugin_<slug>__` table prefixes for extensions.
   - Store API keys and tokens exclusively in AES-256-GCM encrypted Vault storage — never log or hardcode secrets.
3. **Outbound Network & Subprocess Safety**:
   - Block cloud metadata endpoints (`169.254.169.254`, `metadata.google.internal`) and avoid shell interpolation of untrusted strings.
