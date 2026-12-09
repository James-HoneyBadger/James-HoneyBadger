# CODE RED - stabilization freeze

Status: ACTIVE, effective 2026-12-08. Owner: Honey Badger Universe maintainer.
Scope: all repositories under HoneyBadgerUniverseLLC and James-HoneyBadger, including local development worktrees.

Until the maintainer explicitly lifts the freeze:

- No new projects, repositories, features, discretionary releases or broad refactoring.
- Only defect repair, security remediation, test/build reliability, documentation corrections, dependency compatibility, and already-approved consolidation or recovery work.
- Start from the current canonical default branch; preserve local work and use one authoritative integration branch per fix. Never force-push, discard uncommitted changes, or delete source history to resolve conflicts.
- Reproduce a failure, determine whether it also affects the default branch, repair the root cause, and run the applicable local checks before opening or updating a PR.
- Review the remote CI result after pushing. A failed, cancelled, missing, or pending required check is not a pass. Do not bypass branch protection, weaken security checks, loosen resource budgets, or skip real tests just to obtain a green status.
- Close a duplicate or obsolete PR only after preserving unique work and documenting why. Keep archived repositories read-only; maintain upstream forks without unnecessary divergence.
- Prefer small compatible dependency updates and security fixes; defer nonessential breaking upgrades until qualified. Do not suppress security advisories.
- Record every unresolved failure, its evidence, and the next repair step. Do not claim a release or portfolio is qualified without evidence.

Exit criteria: all active default-branch failures investigated and repaired or explicitly dispositioned; open PRs merged, superseded, or documented with a justified blocker; applicable local and remote checks pass; maintainer explicitly lifts the freeze.
