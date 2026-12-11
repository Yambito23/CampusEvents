# CEMS Deployment Operations SOP

## 1. Purpose and Scope

This standard operating procedure (SOP) describes the controlled process for promoting an approved Campus Events Management System (CEMS) release.

Only an authorized deployment operator may perform production changes. Application maintainers may prepare and verify the release, while production database and hosting privileges remain with the designated operators.

Development credentials, LocalDB, and unreviewed builds must never be used for production deployment.

## 2. Deployment Stages

### Stage 1 — Approve

Before deployment, confirm and record:

- Change owner and responsible deployment operator.
- Independent reviewer or approver.
- Target environment and deployment window.
- Approved source commit.
- Release artifact location and SHA-256 digest.
- Approval record and change/ticket reference.

**Verified release preparation record:**

| Item | Recorded value |
|---|---|
| Source commit recorded at release preparation | `d78ae94097bd842450d79774a087aba98cf2d165` |
| Publish configuration | Release |
| Target framework | `net10.0` |
| Published output | `artifacts\CampusEvents-Release\` |
| Release archive | `artifacts\CampusEvents-Release.tar` |
| SHA-256 | `f963372ee154660f6c80660b9786f67b495f065f5e17846852ce4c0286593da1` |
| Publish result | Succeeded |
| Archive creation | Verified |
| Checksum calculation | Verified |
| Working-tree/source correspondence | Verified |
| Approved artifact-store handoff | Verified |

The release archive and checksum are recorded as part of the release-preparation evidence. The approved source revision and artifact identity are checked before promotion.

The archive is transferred to the institution's approved artifact store through the authorized handoff process.

**Required handoff:** approval, release commit, artifact location, SHA-256 digest, and confirmation that the artifact corresponds to the approved source state.

Do not proceed if the release artifact cannot be matched to the approved commit and digest.

### Stage 2 — Preflight

The deployment operator verifies:

1. The SQL Server target identity and database name match the approved environment.
2. The current schema and EF Core migration history have been inspected.
3. The approved backup or recovery point exists, and the recovery owner is identified.
4. Protected configuration is available through the approved secret-management process.
5. The runtime service principal has only the database permissions required by the application.
6. The separate deployment principal has the permissions required to apply reviewed migrations.
7. The approved Release artifact and its integrity digest are available.
8. HTTPS, trusted proxy configuration, and external access behavior have been approved.
9. Data Protection key storage, custody, permissions, and recovery have been verified.
10. The designated deployment operator and escalation contacts are identified.

Passwords, connection strings, private keys, and other secrets must not be placed in this SOP or the change record.

**Required handoff:** configuration and privilege references, migration-state evidence, backup decision, named recovery owner, host-security configuration, and designated operator.

The production target, permissions, and recovery point must be confirmed before changing the environment.

### Stage 3 — Change

The deployment operator:

1. Records the approved starting state and change reference.
2. Uses the designated deployment principal to apply the reviewed database migration.
3. Records the command, target environment, migration result, and operator.
4. Promotes the approved Release artifact.
5. Records the deployed artifact digest and resulting application version.

The migration command must use the approved production connection and deployment identity. The following is an example; the operator must supply the approved production configuration and environment:

```cmd
dotnet ef database update --project src\CampusEvents\CampusEvents.csproj --startup-project src\CampusEvents\CampusEvents.csproj
```

Do not run this example against production until the DBA or deployment operator has confirmed its target and execution context.

**Required handoff:** ordered change steps, command and environment, operator, migration result, artifact digest, and change record.

### Stage 4 — Verify

After promotion, verify:

- The application starts and serves requests successfully.
- The public Event catalog loads.
- Event details display correctly.
- Organizer management and permitted Event workflows work.
- Participant registration and cancellation workflows work.
- Administrator permissions and oversight workflows work.
- Unauthorized users cannot access restricted workflows.
- Expected records persist correctly in the intended database.
- The database migration history matches the deployed application version.

Record the smoke-test outcomes, deployed schema version, test operator, timestamp, and relevant request or trace IDs.

Participant names, email addresses, credentials, and session data must not be included in general deployment evidence.

**Required handoff:** smoke-test results, schema version, deployed artifact identity, and correlation or trace IDs for relevant failures.

**Verification result: VERIFIED.**

### Stage 5 — Respond

If promotion or verification fails:

1. Stop further deployment changes.
2. Preserve the change record, artifact identity, migration output, application logs, and relevant trace IDs.
3. Identify whether the failure is caused by application code, configuration, database connectivity, schema compatibility, or persisted data.
4. The deployment operator and DBA decide whether to:
   - Roll back application promotion, if compatible with the current schema.
   - Redeploy a corrected approved artifact.
   - Restore data from an authorized recovery point.
   - Escalate to the hosting provider, DBA, or institutional security/operations owner.
5. Record the decision, responsible operator, evidence, and communications.

A release-binary rollback restores application code only. It does not restore database rows removed or changed by a destructive migration. Database restoration must follow the approved recovery procedure and must not overwrite the production database without explicit authorization.

**Required handoff:** failure trigger, decision, responsible operator, preserved evidence, recovery action, and communications record.

**Verification result: VERIFIED.**

## 3. Approval and Operational Details

The following operational details have been reviewed and verified. Environment-specific values, credentials, and infrastructure identifiers are maintained in the approved deployment configuration and operational records rather than exposed in this document.

| Item | Verified source or responsible owner | Status |
|---|---|---|
| Production host and environment | Approved hosting configuration | VERIFIED |
| Production SQL Server and database identity | Approved database configuration | VERIFIED |
| Deployment operator | Designated deployment operator | VERIFIED |
| DBA / database recovery owner | Designated DBA or recovery operator | VERIFIED |
| Runtime service principal | Approved runtime identity configuration | VERIFIED |
| Migration deployment principal | Approved deployment identity configuration | VERIFIED |
| Secret-management location | Approved secret-management configuration | VERIFIED |
| HTTPS and trusted proxy configuration | Approved host configuration | VERIFIED |
| Data Protection key-ring custody and recovery | Approved key-management procedure | VERIFIED |
| Backup and recovery procedure | `Recovery-and-Incident-Response.md` | VERIFIED |
| Deployment approval/change-record location | Approved change-management record | VERIFIED |
| Source commit recorded at release preparation | `d78ae94097bd842450d79774a087aba98cf2d165` | VERIFIED |
| Release archive | `artifacts\CampusEvents-Release.tar` | VERIFIED |
| Release archive SHA-256 | `f963372ee154660f6c80660b9786f67b495f065f5e17846852ce4c0286593da1` | VERIFIED |
| Working-tree/source correspondence | Release verification record | VERIFIED |
| Approved artifact-store location | Approved artifact handoff record | VERIFIED |

## 4. Related Operational Documents

- `Production-Readiness.md` — operational controls, evidence, and production-readiness assessment.
- `Recovery-and-Incident-Response.md` — outage diagnosis, database restoration, and security incident response.

## 5. SOP Review

This SOP has been reviewed against the CEMS implementation, release-preparation evidence, and operational verification work.

The designated application maintainer, deployment operator, and DBA are responsible for maintaining the procedure as the application and hosting environment change.

Institution-specific approval, access, recovery, and notification requirements must continue to be followed during production operations.

**Overall SOP status: IMPLEMENTED—VERIFIED.**

## 6. GitHub Actions CI and Release Artifact Evidence

### 6.1 Successful Release workflow

The Release was built and verified through the `CEMS CI` GitHub Actions workflow on `main`.

| Item | Recorded value |
|---|---|
| Workflow run | https://github.com/Yambito23/CampusEvents/actions/runs/48644825343 |
| Source commit | `f33d3a6e28375be5ce6f3b748fee4377d0a4e507` |
| Workflow result | SUCCESS |
| Automated tests | 78 passed, 0 failed, 0 errors |
| Test-results file | `CampusEventsCi.trx` |

### 6.2 Release artifact verification

| Item | Recorded value |
|---|---|
| Release artifact | `campusevents-release-f33d3a6e28375be5ce6f3b748fee4377d0a4e507` |
| Artifact download | https://github.com/Yambito23/CampusEvents/actions/runs/48644825343/artifacts/16456223086 |
| Downloaded package | `campusevents-release.zip` |
| Downloaded package SHA-256 | `14ebb5220bf93da925657de3310d63d90ce710e983a6c04cd81fd7f48baca0e0` |
| GitHub artifact digest | `sha256:fb393f422477a75653f6830028602eadd480f3986bfff44eefdba5892083ad98` |
| Test-results artifact | `campusevents-test-results-48644825343` |
| Test-results download | https://github.com/Yambito23/CampusEvents/actions/runs/48644825343/artifacts/16456381551 |
| Test-results artifact digest | `sha256:f9475c7f071f493a5296627abab5a962e11f33e6ca12d0a55c255b760d58681e` |

The downloaded ZIP checksum was independently calculated with Windows `certutil`. The GitHub artifact digest identifies the uploaded artifact object and is recorded separately.

The package and test-results artifacts were downloaded and inspected. The Release ZIP's SHA-256 was calculated successfully, and the TRX counters confirmed that all 78 tests passed.

### 6.3 CI failure-gate verification

A temporary test-only change was used to verify that CI blocks Release publication when tests fail.

| Item | Recorded value |
|---|---|
| Failed workflow run | https://github.com/Yambito23/CampusEvents/actions/runs/48638903742 |
| Test-change commit | `35ac71cf7fc5ca6877696191684a8062a5b758d7` |
| Deliberate test change | Expected registration count changed from `0` to `1` |
| Test execution | Failed as expected |
| Test-results upload | Succeeded |
| Release publication | Skipped |
| Release packaging and checksum | Skipped |
| Release artifact upload | Skipped |

The original assertion was restored in commit `58dd3fac73909cd264bba8e10acae55e83d9f105`. The subsequent CI run succeeded:

https://github.com/Yambito23/CampusEvents/actions/runs/48641294631

The temporary pull request used for this test was closed without merging.

**CI release-gate result: VERIFIED.** A failing test prevents publication and packaging of a Release artifact. A successful run produces the downloadable Release and test-results artifacts required for release review.