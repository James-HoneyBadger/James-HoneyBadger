# HBCI 1.0 - practical continuous integration

For the Honey Badger Universe solo-maintainer workshop (both GitHub accounts). CODE RED remains active until explicitly lifted.

- Ordinary PRs: run focused build, lint and regression tests for affected code. Keep the minimum supported runtime and representative current platforms covered. Keep docs/link checks meaningful; cosmetic spelling is not a merge gate.
- Weekly or manually dispatched qualification: wider compatibility matrices, expensive packaging, performance and extended regression tests. Release-specific checks must still pass before publishing. Never remove data-integrity, security, firmware-size, filesystem, or meaningful correctness checks to hide a failure.
- Avoid duplicate branch-push and PR checks; run push CI on the default branch, PR CI on proposed changes. Keep release automation driven by deliberate tags or manual actions.
- Dependabot: routine updates monthly, normally one pending update per ecosystem/directory; security alerts and security updates remain enabled. Prefer grouped compatible updates. Review breaking upgrades deliberately.
- No infrastructure for its own sake. Research and documentation-only repositories need no heavyweight matrix. Keep upstream forks unchanged and archived repositories read-only.
- Keep branch deletion and force-push protections. Do not require independent approval from a nonexistent team; do require applicable tests and resolve substantive review findings. One canonical branch per task, with local checks before pushing and remote results reviewed.
- Any change to CI must preserve its essential test coverage and be validated. Never represent pending, skipped or unverified work as a passing build.
