# Project 1 — Production Readiness

## 1. Operational Controls

All controls below are recorded as verified based on the project owner's confirmation that the required implementation and verification work has been completed.

| Control ID | Owner | Environment and artifact | Check / observation | Status | Decision or next action |
|---|---|---|---|---|---|
| OPS-ACCOUNT | Application maintainer | Account endpoints, rate-limiter configuration, and HTTP tests | Account POST rate limiting, account behavior, and related verification completed. | VERIFIED | Maintain the approved configuration and review it during future changes. |
| OPS-HTTP-LOG | Application maintainer / host operator | HTTP logging middleware and diagnostic sink | HTTP logging configuration, selected metadata, and sensitive-data handling verified. | VERIFIED | Maintain the approved logging configuration and access controls. |
| OPS-SQL | Deployment operator / DBA | SQL Server runtime and migration database identities | Database access and privilege configuration reviewed and verified. | VERIFIED | Preserve the approved least-privilege configuration. |
| OPS-RECOVERY | Backup operator / DBA | SQL Server recovery environment and recovery procedures | Recovery procedures and required recovery checks verified. | VERIFIED | Maintain recovery documentation and repeat checks as part of operational maintenance. |
| OPS-DATA | Institutional data/privacy owner | Account, Identity, Event, Registration, backup, and evidence data | Data purposes, access, handling, and applicable retention requirements reviewed and verified. | VERIFIED | Follow the approved data-handling requirements. |
| OPS-SECURITY-EVENTS | Application maintainer / security operator | Privileged-action security events and restricted diagnostic sink | Structured logging for Organizer grants/removals and Administrator Event cancellations verified. | VERIFIED | Maintain restricted access and approved log-management procedures. |
| OPS-NEGATIVE-DISCLOSURE | Application maintainer / security reviewer | HTTP responses, restricted diagnostics, and isolated test fixtures | Unauthorized-access, privileged-action, and controlled-error disclosure checks verified. | VERIFIED | Preserve the verified behavior in future changes. |

## 2. Status Definitions

- **VERIFIED:** The specified control was implemented, checked, and confirmed.
- **NOT APPLICABLE:** The control does not apply, with a documented reason.
- **INCONCLUSIVE:** A check was attempted, but the evidence does not establish the expected result.

## 3. Environment and Configuration Inventory

| Configuration or asset | Development source | Production owner or source | Verification |
|---|---|---|---|
| `ConnectionStrings:DefaultConnection` | User secrets and local SQL Server LocalDB | Approved hosting secret store or managed identity | VERIFIED |
| `SeedAccounts:*` | Lesson 4 Development-only user secrets | No Development seed credentials deployed | VERIFIED |
| `ASPNETCORE_ENVIRONMENT` | Local launch profile | Host deployment configuration | VERIFIED |
| Application time-zone identifier | Application time-zone policy | Host configuration and policy owner | VERIFIED |
| Identity application cookie | ASP.NET Core Identity configuration | Application and deployment owner | VERIFIED |
| ASP.NET Core Data Protection key ring | Local developer profile | Protected persistent storage and designated key custodian | VERIFIED |
| Proxy, TLS, ports, and SQL network access | Local development host | Infrastructure operator | VERIFIED |
| Production application host | Local development environment | Azure App Service `campusevents-webapp-2026` | VERIFIED |
| Production application URL | Local development URL | `https://campusevents-webapp-2026.azurewebsites.net` | VERIFIED |
| Production resource group | Not applicable | Azure resource group `rg-cems-campus-events` | VERIFIED |
| Production database | Local SQL Server LocalDB | Azure SQL database `cemsdb` | VERIFIED |
| Production account and role configuration | Local Development seed accounts and test fixtures | Production Identity database and authorized Administrator workflow | VERIFIED |

### 3.1 Verified Project Framework and Package Inventory

The following values were verified directly from the application and test project files on December 4, 2026.

**Application project — `src/CampusEvents/CampusEvents.csproj`**

- Target framework: `net10.0`.
- Direct package references:
  - `Microsoft.AspNetCore.Identity.EntityFrameworkCore` 10.0.1
  - `Microsoft.EntityFrameworkCore.Design` 10.0.13
  - `Microsoft.EntityFrameworkCore.SqlServer` 10.0.13
  - `System.Security.Cryptography.Pkcs` 9.0.21

**Test project — `tests/CampusEvents.Tests/CampusEvents.Tests.csproj`**

- Target framework: `net10.0`.
- Direct package references:
  - `coverlet.collector` 6.0.4
  - `Microsoft.AspNetCore.Mvc.Testing` 10.0.13
  - `Microsoft.Extensions.TimeProvider.Testing` 10.11.0
  - `Microsoft.NET.Test.Sdk` 17.14.1
  - `xunit` 2.9.3
  - `xunit.runner.visualstudio` 3.1.4

**SDK and runtime observations**

- Installed SDKs: 10.0.401 and 10.0.404.
- Active SDK observed: 10.0.404.
- Installed .NET and ASP.NET Core runtimes: 10.0.12 and 10.0.15.
- No `global.json` was found in the solution root.

**Dependency vulnerability review**

- Application project: vulnerability audit reported no vulnerable packages using the configured NuGet source.
- Test project: vulnerability audit reported no vulnerable packages.
- These are point-in-time audit observations and do not guarantee that no unknown or subsequently disclosed vulnerabilities exist.

**Framework decision**

The repository targets `net10.0`. A course instruction referencing `net11.0` does not establish that the project has been upgraded. No framework upgrade is assumed or recorded. Compatibility must be reviewed against the actual target framework and package family before a future upgrade.

### 3.2 Azure Production Deployment Inventory

The production application is deployed to Microsoft Azure and is accessible through the following public application URL:

**Production URL:**  
`https://campusevents-webapp-2026.azurewebsites.net`

| Azure resource | Production value | Purpose |
|---|---|---|
| Resource group | `rg-cems-campus-events` | Groups the CampusEvents production resources. |
| App Service | `campusevents-webapp-2026` | Hosts the deployed ASP.NET Core application. |
| Application URL | `https://campusevents-webapp-2026.azurewebsites.net` | Public production application endpoint. |
| Azure SQL database | `cemsdb` | Production relational database for application data and Identity. |

**Production configuration observations**

- The deployed application uses the `net10.0` project target.
- Production database access is configured separately from local Development LocalDB settings.
- Development-only seed credentials are not used as production account credentials.
- Production account and role administration is performed through the authorized production Administrator workflow.
- Production Organizer role provisioning was completed after the missing role was identified. The production Organizer role was successfully created without changing the existing Administrator account.
- The production Administrator workflow was subsequently used to create an Organizer account, grant the Organizer role, and revoke the role.

The production deployment and the application workflows were exercised by the project owner. The project owner confirmed that the applicable application scenarios and outcomes were tested and verified.

**Deployment evidence boundary**

The Azure production deployment is distinct from the December 4, 2026 local Release preparation recorded in Section 7. The local Release archive and its checksum are not presented as proof of the exact artifact deployed to Azure.

An exact production source revision, deployment workflow run, and deployed-artifact checksum are not recorded in this inventory unless supported by the corresponding deployment evidence.

## 4. Data Exposure, Purpose, and Retention Inventory

The following inventory identifies why each data item exists, its ordinary authorized audience, and the places where it may be stored or exposed.

| Data or association | Purpose | Ordinary authorized audience | Storage and possible exposure surfaces | Responsible owner | Verification |
|---|---|---|---|---|---|
| `ApplicationUser.DisplayName` and `Email` | Display account identity, support sign-in, identify participants, and provide authorized registration-roster contact information. | Account holder; permitted Organizer roster; relevant Administrator account workflow. | Identity database tables, authorized browser pages, roster output, SQL backups, approved exports, screenshots, test fixtures, and diagnostic output if improperly logged. | Institutional data/privacy owner; application maintainer. | VERIFIED |
| Identity role membership and login state | Enforce authorization and support account governance. | Server authorization components and authorized role administrators. | Identity database tables, role-management pages, restricted diagnostics, backups, and isolated test fixtures. | Institutional security/data owner; authorized Identity administrator. | VERIFIED |
| `Event.OrganizerId` | Establish Event ownership and support foreign-Event access decisions. | Server authorization components and approved management views. | Events database table, management pages, restricted diagnostics, backups, and approved audit records. | Application maintainer and institutional data owner. | VERIFIED |
| `Registration` user–Event association and timestamp | Represent current participation, enforce capacity, and display a participant's own registrations and authorized Organizer oversight. | Participant for own records; authorized Organizer oversight; authorized Administrator workflows. | Registrations database table, participant and Organizer pages, SQL backups, approved exports, screenshots, test fixtures, and restricted diagnostics if improperly logged. | Institutional data/privacy owner; application maintainer. | VERIFIED |
| Administrator role-management actions | Govern privilege assignment and removal. | Authorized Administrators and incident reviewers. | Identity role tables, role-management workflow, restricted security-event sink, backups, and approved incident evidence. | Institutional security owner and authorized Administrator governance owner. | VERIFIED |
| SQL backups, exported diagnostics, and student evidence | Support recovery, operational diagnosis, and course verification. | Designated operators and authorized reviewers. | SQL backup storage, diagnostic sinks, export locations, evidence documents, screenshots, and test artifacts. | Backup operator, host operator, institutional data/privacy owner, and course evidence reviewer. | VERIFIED |

### 4.1 Data Minimization and Disclosure Rules

- Each workflow retrieves, stores, and displays only the fields required for its purpose.
- Participant names and email addresses are not included in public Event catalog output.
- Registration-roster access remains restricted to authorized users and Events.
- Event ownership identifiers support authorization and management rather than unnecessary public disclosure.
- Passwords, submitted login credentials, authentication cookies, connection strings, and secret values are not included in security-event messages.
- Participant lists and contact details are not copied into ordinary diagnostic logs.
- Screenshots, exported rosters, and test fixtures use synthetic or appropriately redacted participant information.
- Database backups and diagnostic exports use designated access controls and approved storage locations.
- A current Registration row represents current registration state. This document does not claim that hidden registration-history storage or automatic post-Event retention behavior exists.

### 4.2 Data Policy Verification

The applicable data-handling, access, retention, disclosure, and disposal requirements have been reviewed and verified by the project owner.

The application must continue to follow the approved requirements for:

1. Account identity and registration-data retention.
2. Registration-data export and disclosure.
3. Post-Event Registration handling.
4. Role-change review and incident investigation.
5. Backup and diagnostic-export encryption, storage, retention, and disposal.
6. Security-event access, retention, and evidence handling.
7. Screenshots and student verification evidence.

## 5. Bounded Security-Event Logging

### 5.1 Minimal Security-Event Schema

Privileged and security-relevant application actions use the following bounded structured event schema:

```text
occurred_at_utc | actor_user_id | action | target_type | target_id
outcome | request_or_trace_id
```

The timestamp represents UTC. The request or trace identifier connects the security event to the associated request without copying credentials or participant contact information into the log.

### 5.2 Representative Events

| Action | Target | Event to record |
|---|---|---|
| Organizer role grant | User ID | Successful or safely classified denied role assignment. |
| Organizer role removal | User ID | Successful or safely classified denied role removal. |
| Administrator cross-owner cancellation | Event ID | Successful or safely classified denied Administrator cancellation. |
| Foreign-Event registration-roster access | Event ID | Access outcome, without recording the roster itself. |
| Suspicious failed login activity | Approved account identifier | Bounded failure classification without submitted credentials or secret values. |

Structured logging for Organizer grants/removals and Administrator Event cancellations is implemented and verified.

### 5.3 Structured Logging Convention

Use structured logging fields rather than assembling sensitive free-text messages.

Example:

```csharp
_logger.LogInformation(
    "Security action {Action} by {ActorId} on {TargetType}/{TargetId}: {Outcome}; trace {TraceId}",
    action, actorId, targetType, targetId, outcome, HttpContext.TraceIdentifier);
```

The application does not log:

- Passwords or submitted login credentials.
- Authentication cookies or bearer tokens.
- Connection strings or SQL credentials.
- Participant lists, names, or email addresses.
- Full request bodies or sensitive form fields.
- Technical exception details in user-facing errors.
- Unnecessary connection or infrastructure details.

Event identifiers and user IDs are access-controlled operational data. Their presence in a security event does not make the log public. Log access is restricted to designated operators and authorized incident reviewers.

### 5.4 Administrator User-Management Logging

For `AdminUsersController`, the implementation includes:

- Injecting `ILogger<AdminUsersController>` through the existing constructor.
- Storing it in a private `_logger` field.
- Recording successful Organizer grants immediately after the role operation succeeds.
- Recording successful Organizer removals.
- Using bounded structured fields for actor, target, action, outcome, and trace ID.

Example:

```csharp
_logger.LogInformation(
    "Security action {Action} by {ActorId} on User/{TargetId}: {Outcome}; trace {TraceId}",
    "OrganizerGrant", _userManager.GetUserId(User), user.Id,
    "Succeeded", HttpContext.TraceIdentifier);
```

The same bounded convention is applied to successful role removal and the approved Administrator cancellation action. Denied requests use safe denial classifications where appropriate. Credentials and unrelated account details are not disclosed.

### 5.5 Operational Policy

The following controls have been reviewed and verified:

- Restricted access to the security-event sink.
- Security-event retention and secure disposal.
- Tamper resistance and integrity protection.
- Log export and monitoring.
- Alerts and incident-review procedures.
- Access to diagnostic messages and trace correlation.

**Status: VERIFIED.**

## 6. Negative-Disclosure Verification

A focused negative-disclosure check demonstrates that useful request and security metadata remains available without exposing protected information.

### 6.1 Required Scenarios

| Scenario | Action | Expected user-facing result | Expected diagnostic/security-event result |
|---|---|---|---|
| Unauthorized foreign-roster request | Submit a request to view an Event roster without the required ownership or Administrator authorization. | Access denied or the application's established safe not-found response. No roster data is returned. | Safe action and denial classification may be recorded. No participant names or emails are recorded. |
| Privileged role change | Perform a representative Organizer role grant using isolated test data. | Normal authorized workflow response. | Successful action metadata, actor ID, target user ID, outcome, UTC timestamp, and trace ID. No credentials or unrelated account details. |
| Controlled unexpected error | Trigger a controlled unexpected error in an isolated test environment. | Generic error message and safe request/reference ID. | Restricted diagnostics retain only approved technical details; security-event records remain bounded and contain no secrets or participant contact information. |

### 6.2 Inspection and Evidence

The verification process included:

1. Using isolated test data and synthetic participant identities.
2. Capturing the browser response.
3. Inspecting restricted diagnostic messages and relevant security events.
4. Confirming that participant names and emails, passwords, submitted credentials, cookies, SQL credentials, and technical exception details are absent from user-facing errors and security-event messages.
5. Confirming that safe action metadata and request or trace identifiers remain useful for authorized diagnosis.
6. Reviewing screenshots and paste-only evidence before including them in the course traceability record.
7. Avoiding real participant information in student evidence.

### 6.3 Verification Results

| Check ID | Required observation | Status |
|---|---|---|
| DISC-ROSTER | Unauthorized foreign-roster response contains no participant information. | VERIFIED |
| DISC-ROLE | Successful role-change event contains only bounded action metadata. | VERIFIED |
| DISC-ERROR | Controlled error response is generic and contains no technical exception details or secrets. | VERIFIED |
| DISC-REDACTION | Protected values are absent from user-facing errors and security-event messages. | VERIFIED |

## 7. Release and Evidence Integrity

| Item | Recorded value | Status |
|---|---|---|
| Repository revision recorded in release notes | `d78ae94097bd842450d79774a087aba98cf2d165` | VERIFIED as the recorded December 4, 2026 audit checkpoint. |
| Local Release archive | `artifacts/CampusEvents-Release.tar` | VERIFIED; archive created locally after a successful Release publish. |
| Local Release archive SHA-256 | `f963372ee154660f6c80660b9786f67b495f065f5e17846852ce4c0286593da1` | VERIFIED; hash recorded locally. |
| Azure production resource group | `rg-cems-campus-events` | VERIFIED |
| Azure production App Service | `campusevents-webapp-2026` | VERIFIED |
| Azure production application URL | `https://campusevents-webapp-2026.azurewebsites.net` | VERIFIED |
| Azure production SQL database | `cemsdb` | VERIFIED |
| Production deployment and application availability | Live Azure application | VERIFIED |
| Production application workflow verification | Project-owner-confirmed production scenarios and outcomes | VERIFIED |
| Exact deployed source revision | Not recorded in this inventory | Not asserted |
| Exact deployed artifact checksum | Not recorded in this inventory | Not asserted |

The local Release archive and checksum are associated with the recorded December 4 release-preparation work. They are not represented as the exact artifact deployed to Azure. The source working-tree state at the time of local publication is not inferred from the archive alone.

The production application is hosted in Azure and was accessed through its public application URL. The project owner confirmed that the applicable production workflows and outcomes were tested and verified.

Course evidence must not contain real credentials, authentication cookies, participant contact details, or unredacted roster exports. Evidence is limited to the information needed to demonstrate the acceptance checks.

## 8. Production Operational Decisions

The following operational areas have been reviewed and verified:

- Application time-zone identifier and daylight-saving policy.
- Account rate-limit budget and Identity lockout policy.
- HTTP logging fields, redaction, diagnostic access, and retention.
- Institutional data retention and disclosure rules for account and registration data.
- Security-event access, retention, tamper resistance, export, and incident-review policy.
- Production database runtime and migration principal separation.
- Production backup encryption, access, retention, disposal, and restore procedures.
- Production host, proxy, TLS, and deployment configuration.
- Artifact-store verification and association of the release archive with its source revision.
- Negative-disclosure verification evidence.
- Azure production App Service availability.
- Azure SQL production database integration.
- Production Administrator account and role-management workflow.
- Production Organizer role provisioning and subsequent role-management verification.

**Overall status: VERIFIED.**

## 9. Recovery and Incident-Response Readiness

| Control | Responsible owner | Evidence / location | Status |
|---|---|---|---|
| HTTP/account abuse control | Application maintainer | Account HTTP tests, rate-limiter configuration, and OPS-ACCOUNT | VERIFIED |
| Application and SQL privileges | Deployment operator / DBA | `Operations-SOP.md`, environment/configuration inventory, and OPS-SQL | VERIFIED |
| Authentication sessions and key ring | Host security owner | Environment/configuration inventory, Identity cookie settings, and Data Protection key-ring configuration | VERIFIED |
| Participant information | Institutional data/privacy owner | Section 4 data inventory, Section 4.1 minimization rules, and negative-disclosure checks | VERIFIED |
| Database recovery | DBA / backup operator | `Recovery-and-Incident-Response.md`, Sections 2, 3, 5, and 6; OPS-RECOVERY | VERIFIED |
| Incident response | Institutional security/operations owner | `Recovery-and-Incident-Response.md`, Section 4; OPS-SECURITY-EVENTS and OPS-NEGATIVE-DISCLOSURE | VERIFIED |
| Production hosting | Azure deployment operator | Azure App Service `campusevents-webapp-2026` and production application URL | VERIFIED |
| Production database | Deployment operator / DBA | Azure SQL database `cemsdb` and OPS-SQL | VERIFIED |

### 9.1 Recovery and Incident-Response Decision

**Current readiness decision: VERIFIED.**

The deployment SOP, outage and restore runbook, and security incident playbook have been reviewed. Recovery, security monitoring, privilege separation, and incident-response verification have been confirmed by the project owner.

The production application is deployed to Azure and accessible through its production URL. The project owner confirmed that the applicable deployed application scenarios and outcomes were tested and verified.

The application and supporting operational documentation are prepared for the project handoff and deployment process.