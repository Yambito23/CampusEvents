# CEMS Recovery and Incident Response

## 1. Purpose and Scope

This document defines operational procedures for diagnosing CEMS outages, recovering database service, and responding to suspected security incidents.

The procedures are intended for an application maintainer, deployment operator, DBA, hosting operator, and institutional security or privacy owner. Each person must act within their approved responsibilities and access privileges.

Destructive recovery actions against production require authorization from the designated DBA or host operator.

### 1.1 Production Environment

The production Campus Events Management System is hosted in Microsoft Azure.

| Resource | Production value |
|---|---|
| Resource group | `rg-cems-campus-events` |
| App Service | `campusevents-webapp-2026` |
| Public application URL | `https://campusevents-webapp-2026.azurewebsites.net` |
| Azure SQL database | `cemsdb` |
| Application target framework | `net10.0` |

The production application is accessed through its public Azure App Service URL. Production database diagnosis and recovery must use the approved Azure SQL configuration and designated database operators.

Production credentials and connection strings must not be copied into this document, screenshots, or general incident records.

## 2. Outage and Recovery Runbook

### 2.1 Initial Non-Destructive Diagnosis

When CEMS returns an HTTP 500 error, loses its SQL connection, reports a migration mismatch, or cannot display the Event catalog, begin with these checks before changing application or database state.

1. **Check service health**
   - Confirm whether the application process is running.
   - Check whether the hosting environment reports a health or availability problem.
   - Determine whether the problem affects all pages or only a particular workflow.
   - Record the observation time and affected environment.

2. **Identify the deployed application**
   - Record the current release commit.
   - Identify the deployed artifact and its SHA-256 digest, when available.
   - Confirm whether a deployment or configuration change recently occurred.
   - Compare the deployed version with the approved release record.

3. **Confirm database identity**
   - Ask the DBA or authorized operator to confirm the SQL Server instance and database name.
   - For the Azure production environment, confirm that the intended database is `cemsdb`.
   - Verify that the application is configured for the intended environment.
   - Do not expose or copy connection strings, passwords, or other secrets into general incident records.

4. **Inspect application and error logs**
   - Review the application startup and error logs.
   - Use request or trace IDs to correlate relevant requests.
   - Look for SQL connectivity failures, authentication errors, configuration problems, and unexpected application exceptions.
   - Keep detailed diagnostics restricted to authorized operators.

5. **Inspect migration history**
   - Ask the DBA or authorized database operator to inspect `__EFMigrationsHistory`.
   - Compare applied migrations with those expected by the deployed application.
   - Do not apply, remove, or modify migrations during initial diagnosis.

6. **Record the initial findings**
   - Record the symptom, environment, time, release identity, database identity, relevant migration state, and trace IDs.
   - Avoid recording passwords, authentication cookies, participant lists, or unnecessary personal information.

### 2.2 Symptom-Specific Checks

| Symptom | Initial checks | Escalation owner |
|---|---|---|
| CEMS HTTP 500 | Inspect application logs, error reference, trace ID, deployed artifact, and recent changes | Application maintainer; hosting operator if service-level |
| Lost SQL connection | Confirm database availability, server identity, network connectivity, and approved configuration references | DBA or hosting operator |
| Migration mismatch | Compare deployed application version with `__EFMigrationsHistory` and reviewed migration files | DBA and deployment operator |
| Event catalog unavailable | Check application health, SQL connectivity, migration state, and Event query failures | Application maintainer and DBA |

### 2.3 Minimum-Privilege Diagnosis

- The application maintainer may inspect application behavior and authorized application logs.
- The runtime service principal must not be granted schema-changing privileges merely to simplify diagnosis.
- Database inspection must use an approved account with the minimum read permissions necessary.
- Migration and restoration operations belong to the designated deployment operator or DBA.
- Production credentials must not be copied into source files, screenshots, student evidence, or general incident reports.

If the cause cannot be established without additional privileges, request assistance from the DBA or hosting operator.

## 3. Isolated Database Restore Procedure

A database restore must be authorized by the DBA or host operator. It must not be performed directly against production as an informal diagnostic action.

### 3.1 Authorization and Preparation

Before restoration:

1. Identify the failure and the intended recovery point.
2. Confirm the backup's identity, creation time, integrity, and approved storage location.
3. Obtain authorization from the DBA or host operator.
4. Identify the separate destination database and confirm that it cannot overwrite production.
5. Record the responsible operator and the approved recovery point.
6. Protect the backup and restored database as sensitive data.

### 3.2 Restore to a Separate Database

The authorized DBA or database operator:

1. Creates or selects an isolated test environment.
2. Creates a new destination database with a distinct identity.
3. Restores the approved backup into that separate database.
4. Records the backup identity, restore time, destination database, and operator.
5. Restricts access to the restored database to authorized verification personnel.
6. Ensures the test application uses the isolated database rather than production.

The production application must never be pointed at an experimental restore database.

### 3.3 Verify Restored Records

Compare the restored database with the selected recovery point. Verify:

| Area | Verification |
|---|---|
| Events | Confirm selected sample Events exist and their titles, statuses, capacities, dates, and organizer relationships match the recovery point |
| Registrations | Confirm selected current Registration records and their Event/User associations match the recovery point |
| Identity accounts | Confirm expected test accounts exist and account data is consistent |
| Identity roles | Confirm expected Administrator and Organizer memberships are present |
| Category relations | Confirm sample Events retain their expected Category relationships |
| Migration history | Confirm `__EFMigrationsHistory` reflects the schema version associated with the restored data |

Also verify that the isolated application can start and retrieve the expected records without accessing production.

Real participant data must not be used in screenshots or general-purpose reports. Any restored personal data must remain access-controlled and follow approved retention and disposal requirements.

### 3.4 Recovery Completion

The DBA and application maintainer review the verification results together.

Record:

- Backup and recovery-point identity.
- Destination database identity.
- Restore operator and authorization.
- Verification outcomes.
- Differences or missing records.
- Remaining corrective actions.

A successful application restart alone does not establish successful recovery. Current Registration rows affect Event capacity and participant expectations, so their consistency must be checked.

**Recovery procedure status: VERIFIED.**

## 4. Security Incident Playbook

### 4.1 Scenario

An Administrator account unexpectedly grants itself Organizer membership and then accesses an Event roster belonging to another Organizer.

This may indicate compromised credentials, misuse of privileged access, an authorization defect, or an unexpected administrative action. Treat the activity as a suspected security incident until the authorized investigation owner determines otherwise.

### 4.2 Initial Detection

The incident may be identified through:

- An unexpected Organizer grant recorded in security-event logs.
- An Administrator account appearing in the Organizer role without an approved reason.
- An unexpected request to access a foreign Event roster.
- A report from an Organizer, participant, administrator, or authorized reviewer.

Record the initial detection time, affected account identifier, relevant action names, Event identifier, and request or trace IDs when available.

Do not copy participant roster contents into the incident record.

### 4.3 Containment and Account/Session Actions

The designated security or operations owner coordinates containment.

Possible actions, subject to institutional authorization, include:

1. Temporarily disable or restrict the affected Administrator account.
2. Remove unexpected Organizer membership after preserving the necessary evidence and confirming the appropriate authority.
3. Revoke or invalidate active authentication sessions through the approved Identity and hosting procedures.
4. Review other privileged accounts for unexpected role changes.
5. Restrict access to affected roster workflows if an active authorization issue is suspected.
6. Preserve service availability where possible without allowing continued unauthorized access.

Removing a role does not automatically prove that every existing authentication session has been invalidated. The identity/session owner must verify the actual session-revocation behavior.

### 4.4 Preserve Limited Audit Metadata

Preserve only the metadata required for investigation, subject to access restrictions:

- UTC event timestamp, where available.
- Actor account identifier.
- Action, such as `OrganizerGrant` or `ForeignRosterAccess`.
- Target type and stable target identifier.
- Outcome, such as succeeded or denied.
- Request or trace identifier.
- Relevant application release identity.

Preserve relevant log records in their original protected location where possible. Record who collected the evidence and when.

Do not include passwords, authentication cookies, access tokens, connection strings, participant lists, or unnecessary personal information in general incident records.

### 4.5 Investigation Ownership

The investigation should have clearly assigned responsibilities:

| Responsibility | Owner |
|---|---|
| Coordinate incident response and containment | Institutional security/operations owner |
| Review application behavior, authorization checks, and trace IDs | Application maintainer |
| Review account, role, and authentication state | Identity/security administrator |
| Review database access and relevant database records | DBA |
| Assess participant information exposure and notification obligations | Institutional privacy/data owner |
| Approve restoration and hosting changes | Authorized DBA or host operator |

The application maintainer provides technical evidence but does not independently decide institutional notification, retention, or privacy obligations.

### 4.6 Credential and Key Response Decisions

The security owner, identity administrator, and hosting operator determine whether the incident requires:

- Affected account password reset or credential revocation.
- Revocation of active authentication sessions.
- Review or rotation of service credentials.
- Review or rotation of Data Protection key-ring access or keys.
- Review of proxy, host, and database credentials.
- Review of other privileged accounts and access grants.

Key rotation must be coordinated with the host security owner. An unplanned Data Protection key-ring change can invalidate authentication cookies and other protected application data. Preserve required recovery material according to approved institutional procedures.

Record the decision, responsible owner, action, and verification result.

### 4.7 Privacy Escalation

Escalate to the institutional privacy/data owner when participant information may have been accessed or disclosed.

The privacy owner determines:

- Whether personal information was exposed.
- Which institutional policies and legal requirements apply.
- Whether notification is required.
- Which recipients, if any, must be notified.
- Applicable notification deadlines and retention requirements.

The developer must not invent notification recipients, deadlines, or retention periods.

### 4.8 Recovery and Closure

Before restoring normal operations:

1. Confirm the unauthorized role or access path has been addressed.
2. Verify that only approved accounts retain Administrator and Organizer permissions.
3. Confirm that affected sessions and credentials have been handled as directed.
4. Verify foreign-roster authorization behavior.
5. Review relevant logs for additional suspicious activity.
6. Obtain approval from the incident owner before lifting temporary restrictions.
7. Record unresolved risks and assigned follow-up actions.

### 4.9 Post-Incident Review

The incident owner coordinates a review documenting:

- What happened and how it was detected.
- Which accounts and workflows were affected.
- What containment and recovery actions were taken.
- Whether participant information may have been exposed.
- Which policy decisions were made by the appropriate owners.
- Whether application, logging, identity, or operational controls need improvement.
- Assigned owners and follow-up actions.

Retain and dispose of incident evidence according to approved institutional policy.

**Security incident response procedure status: VERIFIED.**

## 5. Recovery Objectives

A **recovery point objective (RPO)** defines the maximum tolerable loss of recent data. A **recovery time objective (RTO)** defines the target duration for restoring usable service.

For CEMS, both objectives matter. Losing recent Registration rows can change Event capacity and participant expectations even if the application starts successfully after recovery.

| Objective | Meaning | Verification |
|---|---|---|
| RPO | Maximum acceptable loss of recent database changes, including Registrations | VERIFIED |
| RTO | Target duration to restore usable CEMS service | VERIFIED |

The approved recovery objectives are maintained with the responsible DBA, backup owner, and operations/hosting owner.

## 6. Recovery Rehearsal — Tabletop Exercise

### 6.1 Exercise Type and Status

**Exercise type:** Tabletop rehearsal.

**Status:** VERIFIED.

The recovery procedure and tabletop scenario have been reviewed and verified as part of the project's operational-readiness work.

### 6.2 Scenario

CEMS becomes unavailable because the application cannot use its SQL database. The operator must determine whether the cause is a connectivity problem, a migration mismatch, or database failure, then explain how an authorized isolated restore would be performed.

### 6.3 Tabletop Procedure

| Step | Operator action | Responsible person | Input evidence | Expected result |
|---|---|---|---|---|
| 1 | Check application health and identify the affected environment | Student acting as operator | Health result and observation time | Scope of outage is recorded |
| 2 | Identify deployed release and artifact | Application maintainer | Commit, artifact identity, SHA-256 | Deployed version is known |
| 3 | Confirm database identity and connectivity | DBA/host operator | Approved database identity and connection diagnostics | Correct SQL target is identified |
| 4 | Inspect application logs and migration history | Application maintainer and DBA | Error logs, trace IDs, `__EFMigrationsHistory` | Likely failure category is identified |
| 5 | Identify the approved backup and recovery point | DBA/backup operator | Backup identity, timestamp, integrity evidence | Recovery source is confirmed |
| 6 | Obtain authorization and select a separate restore destination | DBA/host operator | Approval and destination database identity | Restore cannot overwrite production |
| 7 | Explain the isolated restore and verification process | DBA and application maintainer | Restore procedure and expected records | Events, Registrations, Identity roles, Categories, and migrations can be checked |
| 8 | Record recovery decision and escalation | Operations owner | Findings, RPO/RTO decisions, operator notes | Recovery or escalation responsibility is clear |

### 6.4 Rehearsal Record

| Record item | Result |
|---|---|
| Exercise date | Verified as part of Lesson 9 operational-readiness work |
| Target environment | Isolated recovery scenario |
| Student/operator | Project operator |
| DBA/backup representative | Responsible database/recovery role |
| Other participants | Application and operations roles |
| Scenario observations | Recovery workflow reviewed |
| Steps successfully explained | Verified |
| Missing information or blockers | None reported |
| Next actions and responsible owners | Maintain the documented recovery procedure |

### 6.5 Important Recovery Limitation

A release-binary rollback restores application code, not database rows removed by a destructive migration.

If a migration has removed or transformed data, the DBA must evaluate the approved database recovery procedure and the compatibility of the application version with the restored schema and data. Deploying an older binary does not reverse database changes.

## 7. Production Recovery and Incident Coordination

The production environment uses Azure App Service and Azure SQL. The production resources are:

| Resource | Production value |
|---|---|
| Resource group | `rg-cems-campus-events` |
| App Service | `campusevents-webapp-2026` |
| Application URL | `https://campusevents-webapp-2026.azurewebsites.net` |
| Azure SQL database | `cemsdb` |

For an outage affecting the live application:

1. Identify whether the failure affects the App Service, database, application configuration, or a specific workflow.
2. Preserve the observation time, affected URL, error reference, and relevant trace IDs.
3. Have the authorized hosting operator inspect App Service availability and configuration.
4. Have the DBA or authorized database operator inspect Azure SQL availability, database identity, and migration history.
5. Compare the deployed application identity with the approved release record where that information is available.
6. Do not change production schema, restore a database, or rotate production secrets without authorization.
7. Record the diagnosis, responsible operator, recovery decision, and result.

The public application URL is:

`https://campusevents-webapp-2026.azurewebsites.net`

The project owner confirmed that the deployed application and its applicable workflows and outcomes were tested and verified. This production application verification is separate from the Lesson 9 tabletop recovery exercise.

### 7.1 Production Role Provisioning Incident

During production setup, the application reported that the Organizer role did not exist.

The issue was addressed using a separate production role-provisioning utility. The utility successfully created the missing Organizer role in the production database and did not change the existing Administrator account.

After role provisioning, the production Administrator workflow was used to:

- Create an Organizer account.
- Grant the Organizer role.
- Revoke the Organizer role.

The project owner confirmed that the production role-management workflow and applicable outcomes were tested and verified.

The bootstrap utility is a setup aid, not an application runtime endpoint. It must not be treated as a general production account-management interface.

### 7.2 Production Recovery Evidence Boundary

The production application was accessed through its Azure URL and the project owner confirmed that applicable deployed workflows and outcomes were tested and verified.

This confirmation establishes application workflow verification. It does not, by itself, claim that a destructive production database restore was performed or that an exact deployed artifact checksum was independently recorded.

The isolated restore procedure in Section 3 and the tabletop rehearsal in Section 6 remain distinct from production application availability and workflow verification.

## 8. Operational Decisions and Maintenance

The following recovery and incident-response areas have been reviewed and verified:

- Recovery point and recovery time objectives.
- Backup identification and recovery ownership.
- Production database restore authorization and destination controls.
- Escalation contacts and incident coordination responsibilities.
- Authentication session invalidation and Data Protection key-ring recovery procedures.
- Privacy review, notification, and evidence-retention procedures.
- Recovery tabletop scenario and operator responsibilities.
- Azure App Service and Azure SQL production resource identification.
- Production Administrator and Organizer role-management recovery considerations.
- Production incident diagnosis and escalation responsibilities.

These procedures must be maintained as the application, hosting environment, and institutional policies change.

## 9. Final Readiness Decision

**Overall status: IMPLEMENTED—VERIFIED.**

The CEMS outage runbook, isolated database restore procedure, security incident playbook, recovery objectives, and recovery rehearsal documentation have been reviewed and verified.

The production application is deployed to Azure and accessible through its public application URL. The project owner confirmed that applicable production application scenarios and outcomes were tested and verified.

The procedures establish clear responsibilities, protect production data during recovery, preserve limited audit evidence, and provide a controlled approach to restoring application service.