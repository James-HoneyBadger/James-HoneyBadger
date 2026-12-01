# Honey Badger Automation Standard (HBAS 1.0)

Automation is the default for repeatable, deterministic engineering work. Preserve local-first operation, privacy, independent project versioning and maintainer release authority.

## Required proportional controls
- Build and test on pushes and pull requests using the project's documented commands.
- Derive distribution artifacts from the exact approved release commit; never silently substitute a newer branch.
- Run applicable regression, compatibility, security and resource-budget gates before packaging. Missing mandatory tools or failed checks block publication.
- Package supported targets, record source revision and toolchain versions, and generate SHA-256 checksums. Keep artifacts traceable to their source.
- Use dependency update proposals and reviewable pull requests rather than automatic unqualified upgrades.
- Keep workflow permissions minimal, pin dependencies where feasible, and never expose secrets or real user data in CI.
- Document exceptions, manual hardware qualification, and the commands for reproducing builds locally.
- Prepare draft releases automatically where appropriate; final publication, destructive migrations and physical hardware changes remain explicitly authorized.
- Prefer shared build targets and reusable workflows over long-lived divergent distribution branches.
- Review automation failures; do not disable a gate simply to obtain a green result.

For documentation-only repositories, substitute link, formatting and content validation for compilation. For hardware projects, distinguish emulator and physical qualification. No new runtime telemetry or mandatory cloud service is implied.
