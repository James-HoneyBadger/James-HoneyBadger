# Portfolio readiness - CODE YELLOW

Status: CODE YELLOW portfolio-wide, authorized by the maintainer on 2026-12-08. The portfolio-wide CODE RED freeze is lifted; targeted CODE RED restrictions remain in effect for the projects listed below. Scope: all repositories under HoneyBadgerUniverseLLC and James-HoneyBadger and their local worktrees.

## CODE YELLOW - controlled recovery

- Maintenance and qualification remain the priority. Small, controlled changes and normal development are permitted outside the targeted lockdowns.
- Keep PRs manageable, run relevant local checks, and verify remote CI before merging. No new repository proliferation or unnecessary infrastructure. Releases require appropriate qualification and maintainer approval.
- HBCI 1.0 remains in force: no Dependabot-generated PRs, no duplicate automation, no bypass of security or correctness checks.

## Targeted CODE RED - stabilization only

| Project | Outstanding focus |
| --- | --- |
| Pico/OS | Firmware size regression, older PR reconciliation, hardware qualification |
| Mellivora/OS | Filesystem integrity and outstanding performance/CI regression qualification |
| HB Continuum | Archive export repair qualification, stale PRs, release verification |
| Honey Ledger / HB SunRise | Reconcile divergent Money decoder implementations, verify data integrity |

For these projects, no new features, discretionary releases or broad refactoring. Only defect repair, security remediation, test/build reliability, documentation corrections, dependency compatibility and previously approved consolidation or recovery work. Keep the restrictions until the maintainer explicitly lifts them.

## Standing safeguards

- Start from the current canonical default branch; preserve local work and use one authoritative integration branch per fix. Never force-push, discard uncommitted changes, or delete source history to resolve conflicts.
- Reproduce a failure, determine whether it also affects the default branch, repair the root cause, and run the applicable local checks before opening or updating a PR.
- Review the remote CI result after pushing. A failed, cancelled, missing, or pending required check is not a pass. Do not bypass branch protection, weaken security checks, loosen resource budgets, or skip real tests just to obtain a green status.
- Close a duplicate or obsolete PR only after preserving unique work and documenting why. Keep archived repositories read-only; maintain upstream forks without unnecessary divergence.
- Prefer small compatible dependency updates and security fixes; defer nonessential breaking upgrades until qualified. Do not suppress security advisories.
- Record every unresolved failure, its evidence, and the next repair step. Do not claim a release or portfolio is qualified without evidence.

Exit criteria for targeted CODE RED: outstanding defects investigated and repaired or explicitly dispositioned; applicable local and remote checks pass; maintainer explicitly lifts the restriction. Portfolio CODE GREEN requires remaining failures and consolidation issues to be resolved or explicitly dispositioned and maintainer approval. A readiness level is a development policy, not a certification or technical access restriction.
