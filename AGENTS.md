# Public Authority Repository Operating Guidelines

---

## 1. Clean-Room & Zero-Leak Standards

- **Synthetic Data Only**: All demonstrations, sample payloads, and diagrams must use strictly fictional, mathematically generated, or standard open domain fixtures (RFC 1918 / RFC 5737 / `contoso.com` / `example.com`).
- **Zero-Leak Invariant**: Never commit secrets, API keys, webhook URLs, personal credentials, private infrastructure addresses, or non-public endpoints.
- **Silo Endeavours Policy**: Never include internal numeric sequence tags in public URLs, titles, filenames, or documentation.
- **British English Orthography**: Use British English spelling (`standardise`, `prioritise`, `optimise`, `artefact`) across documentation and comments.

---

## 2. Definition of Done (The 6 Structural Pillars)

1. **Production Implementation**: Runnable, domain-idiomatic code, policy, or IaC solving the specific architectural problem.
2. **Deterministic Verification Matrix**: Native offline test suite (Pester, Pytest, Go test, Vitest) validating positive paths and negative veto boundaries with zero failures.
3. **Structured Sample Fixtures**: Concrete test payloads (`sample-data/`, `fixtures/`) driving assertions.
4. **Observability & Telemetry**: Production telemetry artefacts (KQL queries, OpenTelemetry spans, or Prometheus metrics).
5. **Dark Azure Architecture Stencils (`#0a1128`)**: Bespoke architectural diagrams illustrating topology and protocol data flow.
6. **Operational Runbook & Governance**: Realistic L2/L3 troubleshooting runbook (`docs/`), MIT `LICENSE`, standard `.gitignore`, and domain-specific `README.md`.

---

## 3. Workflow, Testing & Notification Hygiene

1. **Node 24 Native Actions**: Pin GitHub Actions to Node 24 native versions (`actions/checkout@v7.0.1`, `actions/setup-node@v7.1.0`, etc.) with explicit top-level `permissions:`.
2. **Pester 5/6 Execution Standard**: Set `$config.Run.PassThru = $true` inside `$config` rather than passing `-PassThru` alongside `Invoke-Pester -Configuration $config`.
3. **Zero-Leak Self-Scanner Exclusion**: Security scans must exclude `.githooks` (`--exclude-dir={.git,node_modules,.githooks}`) to avoid matching hook pattern definitions.
4. **4-Gate Notification Hygiene**: Never hardcode webhook URLs or emit unthrottled routine-green pings; require actionable value, cooldown/sustain controls, domain channel fit, and environment-injected secret names.
