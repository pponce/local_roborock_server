# Mint 1.3.0 dashboard integration

## Objective and source

Prepare an installable fork build of Roborock Local Server 1.3.0 with the current
dashboard, schedule editor, per-vacuum MQTT recovery, and bounded OEM read retries.

- Repository: `pponce/local_roborock_server`.
- Deployment branch: `deploy/mint-1.3.0-20261208`.
- Stable base: `20f9ae7f5c9382a160961197d380582610a6bb6c` (`v1.3.0`).
- Dashboard/editor/recovery: `e46d175a3c4f51d02f32e070e1104ee4b9638ea7` (#214).
- Dashboard dependency: #176 at `4f7a32f63577fce71ac0529446413fa0f5a52a2f`.
  Its final CRLF compatibility change is already present in #214.
- Read-retry adaptation: `cdbdd0bb88760380ae6820fa36c853ccc2536d75`.

The package version stays 1.3.0; the deployment branch and image revision label
identify this custom build. The upstream pull-request branches remain separate.

## Decisions

- Keep #176's shared dashboard, setup safeguards, environment configuration and
  activity panel, with #214's per-vacuum schedule editor and MQTT recovery.
- Keep the stable scheduler, certificate reload, camera/TURN and MQTT relay fixes.
- Retain only the authentication adaptation from the older fork: verified MAC
  in replay identities, a fixed ten-second window for identical GET/HEAD retries,
  strict duplicate-write rejection, and method/timestamp/session checks.
  This adaptation has no upstream acceptance commitment.
- Reuse the existing Compose updater and all configuration files recorded on the
  active container, including any camera/TURN overlay and environment file.
- The installer builds committed source, preserves the runtime mounts, and checks
  Docker health. It does not reset credentials, run onboarding, or generate backups.
- A recovery action is available for deliberate use; installation does not invoke it.

## Review evidence as of 2026-12-08

#176 passed automated review with non-blocking nits; those nits and the Python
3.11 test issue are addressed. Human review/merge has no announced date.
The #176 author explicitly supported carrying both the schedule editor and
credential reset into the shared dashboard. #214 is still draft, awaiting #176;
this is evidence of direction, not a promise of acceptance or a release number.

## Validation and next steps

The local standalone authentication suite (18 tests), existing-Compose updater
regression, Python compilation and whitespace checks passed during preparation.
Full Python dependencies and Docker are unavailable in the preparation environment.
The `Mint integration checks` workflow runs the full suite on Python 3.11/3.13,
wheel asset checks, browser tests, and a Docker build/module smoke check.

Before installation, require a successful workflow on the exact deployment SHA.
Use the existing checkout, require clean tracked files, fetch the deployment
branch, verify the pinned SHA, and run `bash scripts/update-existing-compose.sh`
as a child process. Do not source it into an interactive shell.

Hardware validation remains pending: confirm the expected vacuums and schedules,
one future scheduled clean, cross-client schedule on/off synchronization, and
S7 MaxV video/call/control with the existing reverse proxy and TURN configuration.
If startup fails, inspect the container state and sanitized logs before changing
configuration or credentials. The updater does not perform a data rollback.
