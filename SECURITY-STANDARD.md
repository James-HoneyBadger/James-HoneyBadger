# Honey Badger Universe LLC Security Standard (HBSS) 1.0

Status: adopted engineering baseline; adoption is not certification.

Security and privacy are engineering requirements, not marketing claims. Apply controls proportionately to actual trust boundaries and exposure. Keep software usable and maintainable by a small FOSS team.

## Controls

- HBSS-01: Local-first where practical. Document data flows; make optional network and AI services explicit.
- HBSS-02: Secure defaults, least privilege, fail closed at authorization boundaries.
- HBSS-03: Never commit secrets or real private data. Scan source and history where practical; rotate exposed credentials promptly, even after removal.
- HBSS-04: Audit locked dependencies and build tools with ecosystem-appropriate scanners. Record actionable findings, affected versions and dispositions.
- HBSS-05: Validate untrusted files, URLs, paths, inputs and resource limits. Test rejection and safe failure.
- HBSS-06: Protect sensitive data, backups, caches, exports and keys; assess encryption at rest and document what is and is not protected.
- HBSS-07: Explicitly authorize AI/MCP access, authenticate clients where applicable, scope read/write and execution authority, and provide revocation. Treat external content as untrusted instructions.
- HBSS-08: Prefer loopback for local services; validate TLS, authenticate network access and document exposure. Never silently disable certificate validation.
- HBSS-09: Use least-privilege CI, reviewed dependencies/actions, reproducible builds where practical and SHA-256 release checksums. Checksums alone do not establish authenticity.
- HBSS-10: Maintain regression tests for security boundaries, including negative cases; record exact scope and results.
- HBSS-11: Document threat model, trust boundaries, residual risks and unsupported configurations. Do not promise unverified protections.
- HBSS-12: Provide a private vulnerability reporting route, supported-version policy and realistic response expectations; do not promise an SLA.

## Risk tiers

0: informational content — repository hygiene, link integrity, no personal data or secrets.
1: general software — tier 0 plus dependency checks, input validation, release integrity and applicable regression tests.
2: elevated trust — tier 1 plus threat model, execution/network boundaries, malformed input and resource exhaustion tests as applicable.
3: sensitive or privileged — tier 2 plus explicit authorization, credentials, data protection and backup/recovery qualification as applicable.

Tiers guide review depth, not vulnerability severity. Reassess when features or exposure change. An unavailable scanner or platform is a recorded gap, not a passing result.

## Repeatable workflow

At design/change: identify affected assets and boundaries, choose controls, and add tests. Before release: run relevant checks, review dependencies and secret-scan results, record commit/tool versions, failures and exceptions, verify distribution integrity and obtain maintainer approval. Block release of affected functionality for unresolved exploitable critical/high issues; document and explicitly approve other residual risks. Never silently waive failures. Review on significant changes, dependency advisories and periodically as capacity permits.

Record evidence in project security notes or release qualification. Keep sensitive findings private until responsibly remediated. Do not automatically publish vulnerability details, credentials or sensitive test data. Preserve existing project-specific protections; stronger controls take precedence.

This baseline is prospective: a repository referencing it is adopting a process, not asserting that all controls already pass.
