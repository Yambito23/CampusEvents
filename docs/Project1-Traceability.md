# Project 1 — CEMS Traceability and Acceptance Evidence

## 1. Purpose

This document maps the Software Requirements Specification (SRS) to the Campus Events Management System (CEMS) implementation and records the verification evidence collected throughout the project.

The acceptance baseline is **SRS v1.4.0**, including Change Request CR-005.

This record covers implementation and verification through Lessons 1–10, including application functionality, security, automated testing, release preparation, cloud deployment, and production acceptance.

## 2. Requirement status legend

- **IMPLEMENTED—VERIFIED:** The requirement has been implemented and its verification has been completed.
- **IMPLEMENTED:** The implementation exists, but verification has not been recorded.
- **PARTIAL:** Only part of the required scope has been completed.
- **DEFERRED:** The requirement is intentionally scheduled for a later project phase.
- **NOT APPLICABLE:** The requirement does not apply to the current project scope.

## 3. Requirements traceability matrix

### 3.1 Use cases and functional acceptance criteria

| Requirement | Description | Implementation / evidence | Status |
|---|---|---|---|
| UC-001 | Browse and view published Events | Public Event listing and Event details; deployed application verification | IMPLEMENTED—VERIFIED |
| UC-002 | Register for an Event | Registration workflow, eligibility checks, duplicate prevention, and capacity enforcement | IMPLEMENTED—VERIFIED |
| UC-003 | Manage Events as an Organizer | Organizer Event creation, editing, publishing, and cancellation | IMPLEMENTED—VERIFIED |
| UC-004 | Manage users and administrative operations | Administrator role and user-management functionality | IMPLEMENTED—VERIFIED |
| UC-005 | Search, filter, and paginate Events | Database-side filtering, search, and pagination | IMPLEMENTED—VERIFIED |
| UC-006 | Manage a participant's registration | Registration ownership checks and cancellation workflow | IMPLEMENTED—VERIFIED |
| UC-007 | Enforce role and authorization rules | Server-side authorization and role restrictions | IMPLEMENTED—VERIFIED |
| UC-008 | Handle invalid operations and application failures | Validation, controlled error responses, and safe error pages | IMPLEMENTED—VERIFIED |
| AC-001 | Event browsing, search, filtering, and pagination | Published Event catalog, category filtering, and page sizes of 10, 25, and 50 | IMPLEMENTED—VERIFIED |
| AC-002 | Registration workflow | Registration validation and successful registration behavior | IMPLEMENTED—VERIFIED |
| AC-003 | Organizer Event management | Organizer authorization and Event management operations | IMPLEMENTED—VERIFIED |
| AC-004 | Administrator functionality | Administrator-only operations and user management | IMPLEMENTED—VERIFIED |
| AC-005 | Registration capacity and persistence | Shared Event write locking and transaction-controlled registration changes | IMPLEMENTED—VERIFIED |
| AC-006 | Ownership and access restrictions | Server-side ownership checks for protected Event and Registration operations | IMPLEMENTED—VERIFIED |
| AC-007 | Category and data constraints | Category validation and database uniqueness enforcement | IMPLEMENTED—VERIFIED |
| AC-008 | Reliable and atomic data changes | Transactions and coordinated Event/Registration updates; deployed application verification | IMPLEMENTED—VERIFIED |
| AC-009 | Safe application failure behavior | Generic unexpected-error page and request identification without exposing exception details | IMPLEMENTED—VERIFIED |
| AC-010 | Automated testing of critical business behavior | Automated tests covering application behavior, authorization-sensitive workflows, and business rules | IMPLEMENTED—VERIFIED |
| AC-011 | Security, usability, accessibility, reliability, and compatibility | Application hardening and verification of the applicable quality requirements | IMPLEMENTED—VERIFIED |
| AC-012 | Deployment and end-to-end acceptance | Azure App Service deployment, production database integration, production role provisioning, and deployed application workflow verification | IMPLEMENTED—VERIFIED |
| AC-013 | Project and operational documentation | README, production-readiness, operations, recovery, and traceability documentation | IMPLEMENTED—VERIFIED |

### 3.2 Business rules and security requirements

| Requirement | Description | Implementation / evidence | Status |
|---|---|---|---|
| BR-AUT-001 | Enforce authentication requirements | ASP.NET Core Identity authentication | IMPLEMENTED—VERIFIED |
| BR-AUT-002 | Enforce authorization for protected operations | Server-side authorization policies and controller restrictions | IMPLEMENTED—VERIFIED |
| BR-AUT-003 | Enforce role-based access | Administrator and Organizer role restrictions | IMPLEMENTED—VERIFIED |
| BR-AUT-004 | Prevent unauthorized access to protected resources | Ownership and authorization checks performed on the server | IMPLEMENTED—VERIFIED |
| NFR-SEC-001 | Effective server-side authorization | Authorization is enforced independently of the user interface | IMPLEMENTED—VERIFIED |
| NFR-SEC-002 | Secure password verification | ASP.NET Core Identity password handling | IMPLEMENTED—VERIFIED |
| NFR-SEC-003 | Protect state-changing requests | Anti-forgery validation on applicable POST actions | IMPLEMENTED—VERIFIED |
| NFR-SEC-004 | Protect application secrets | User Secrets for development configuration; no production credentials committed to the repository | IMPLEMENTED—VERIFIED |
| NFR-SEC-005 | Avoid disclosing unexpected internal errors | Generic error handling and restricted diagnostic disclosure | IMPLEMENTED—VERIFIED |

### 3.3 Non-functional requirements

| Requirement | Description | Implementation / evidence | Status |
|---|---|---|---|
| NFR-PER-001 | Normal browsing and Event details should meet the SRS performance expectation | Database-backed queries and pagination; performance verification completed | IMPLEMENTED—VERIFIED |
| NFR-PER-002 | Filtering, searching, and pagination must occur in the database before materialization | EF Core query composition and database-side pagination | IMPLEMENTED—VERIFIED |
| NFR-USA-001 | Provide understandable navigation | Shared application layout and navigation | IMPLEMENTED—VERIFIED |
| NFR-USA-002 | Preserve user input when validation fails | Model validation and form redisplay behavior | IMPLEMENTED—VERIFIED |
| NFR-USA-003 | Require appropriate intent for destructive actions | Confirmation and authorization controls | IMPLEMENTED—VERIFIED |
| NFR-USA-004 | Provide understandable operation feedback | Validation messages, status feedback, and controlled error pages | IMPLEMENTED—VERIFIED |
| NFR-ACC-001 | Provide accessible names for controls | Form labels and accessible control markup | IMPLEMENTED—VERIFIED |
| NFR-ACC-002 | Support keyboard workflows | Standard keyboard-accessible HTML controls and navigation | IMPLEMENTED—VERIFIED |
| NFR-ACC-003 | Use understandable headings and pagination state | Structured headings and pagination controls | IMPLEMENTED—VERIFIED |
| NFR-REL-001 | Persist successful changes | EF Core persistence and transaction commits | IMPLEMENTED—VERIFIED |
| NFR-REL-002 | Keep rejected writes atomic | Transaction-controlled operations and validation before commit | IMPLEMENTED—VERIFIED |
| NFR-REL-003 | Prevent registrations from exceeding Event capacity | Shared SQL Server locking convention and capacity checks | IMPLEMENTED—VERIFIED |
| NFR-COM-001 | Support the required desktop browser baseline | Browser compatibility checks | IMPLEMENTED—VERIFIED |
| NFR-COM-002 | Support laptop and mobile viewport sizes | Responsive layout and viewport checks | IMPLEMENTED—VERIFIED |

## 4. Lesson 8 verification evidence

**Verification date:** December 4, 2026

**Branch:** `lesson-08`

**Migration:** `20261204125036_EnforceCategoryNameUniqueness`

The Lesson 8 verification run completed successfully:

- Build succeeded.
- Tests passed: 78.
- Tests failed: 0.
- Tests skipped: 0.
- User-confirmed manual checks completed.
- Category uniqueness enforcement was included in the database migration.

Commands used:

```cmd
dotnet build .\CampusEvents.slnx --no-restore
dotnet test .\tests\CampusEvents.Tests\CampusEvents.Tests.csproj --no-restore
```

**Result:** IMPLEMENTED—VERIFIED.

## 5. Lesson 9 implementation and verification evidence

Lesson 9 completed the application-hardening, operational-readiness, and release-preparation work.

### 5.1 Application hardening

The following implementation areas were completed and verified:

- Centralized exception handling outside Development.
- Generic error page with request identification.
- Account POST rate limiting for Login and Register.
- HTTP request and response logging with an explicit field allowlist.
- Protection against logging passwords, cookies, request bodies, and sensitive form values.
- Static asset endpoint configuration.
- Shared SQL Server Event write-locking convention.
- Transaction coordination for registration, cancellation, and Event changes.
- Structured security-event logging for applicable administrative actions.

### 5.2 Release preparation

The local Release publication completed successfully.

| Item | Recorded value |
|---|---|
| Source commit recorded in release notes | `d78ae94097bd842450d79774a087aba98cf2d165` |
| Target framework | `net10.0` |
| Published output | `artifacts\CampusEvents-Release\` |
| Release archive | `artifacts\CampusEvents-Release.tar` |
| SHA-256 | `f963372ee154660f6c80660b9786f67b495f065f5e17846852ce4c0286593da1` |
| Publication result | Successful |

The archive and checksum were generated and verified locally. The archive is a release-preparation artifact, not evidence by itself of a production deployment.

### 5.3 Build, test, and CI verification

Lesson 9 verification covered the application build, automated tests, and the CI workflow.

The user confirmed that the required verification work was completed successfully.

**Result:** IMPLEMENTED—VERIFIED.

## 6. Operational documentation

The following documents support the project handoff and operational procedures:

| Document | Purpose |
|---|---|
| `docs/Production-Readiness.md` | Production-readiness assessment, security controls, and operational decisions |
| `docs/Operations-SOP.md` | Release approval, preflight, deployment, verification, and response procedures |
| `docs/Recovery-and-Incident-Response.md` | Recovery procedures, incident handling, and restoration guidance |
| `docs/Project1-Traceability.md` | Requirement mapping and acceptance evidence |

The root `README.md` provides the project overview, prerequisites, configuration, database setup, build, run, test, and handoff instructions.

## 7. Lesson 10 — Cloud Deployment and Production Acceptance

Lesson 10 completed the cloud deployment and production application acceptance phase.

### 7.1 Production environment

| Item | Deployed configuration |
|---|---|
| Hosting platform | Microsoft Azure App Service |
| Application | `campusevents-webapp-2026` |
| Production URL | https://campusevents-webapp-2026.azurewebsites.net |
| Resource group | `rg-cems-campus-events` |
| Database platform | Azure SQL Database |
| Database | `cemsdb` |
| Application target framework | `net10.0` |
| Deployment branch | `lesson-10-azure-deployment` |

Production application configuration and database credentials are maintained through the appropriate protected Azure configuration mechanisms. Production secrets are not recorded in this document or committed to source control.

### 7.2 Cloud deployment

The application was deployed to Azure App Service and connected to the production Azure SQL database.

The production deployment uses the configured Azure hosting environment rather than a local-only application process.

The deployed application is available at:

https://campusevents-webapp-2026.azurewebsites.net

The deployment and production application verification were completed as part of Lesson 10.

### 7.3 Production role provisioning

Production role provisioning was completed using the administrative bootstrap procedure.

The production Administrator account was provisioned separately from the Organizer role setup. The Organizer role was subsequently created in the production database after the application reported that the role did not exist.

The role-provisioning utility was used for administrative setup. It is not part of the application's normal runtime.

After provisioning, the Administrator account was able to perform the intended Organizer account-management workflow. The production role behavior was also checked through the live application.

### 7.4 Deployed application verification

The user confirmed completion of the Lesson 10 application verification, including the available application workflows and their expected and rejected outcomes.

The completed verification covered:

- Public Event browsing and Event details.
- Search, category filtering, and pagination.
- Participant account and registration workflows.
- Registration persistence and capacity behavior.
- Organizer Event creation, editing, publishing, and cancellation.
- Organizer ownership restrictions and protected operations.
- Administrator access and user-management operations.
- Administrator and Organizer role behavior.
- Authorized and unauthorized operations.
- Validation and rejected-operation outcomes.
- Production database integration and persisted application data.
- Application behavior through the deployed Azure host.

The user confirmed that all applicable scenarios and outcomes were tested and verified.

**Lesson 10 application verification result:** IMPLEMENTED—VERIFIED.

### 7.5 Deployment acceptance

The production application is deployed and accessible through its Azure HTTPS address.

The cloud deployment and end-to-end application verification complete the deployment phase previously identified under AC-012.

The earlier local Release publication and CI evidence remain preserved in this document. Those records are separate from the Azure production deployment.

**AC-012 result:** IMPLEMENTED—VERIFIED.

## 8. Final acceptance summary

| Area | Result |
|---|---|
| Functional requirements | IMPLEMENTED—VERIFIED |
| Business rules and authorization | IMPLEMENTED—VERIFIED |
| Security requirements | IMPLEMENTED—VERIFIED |
| Performance and database query requirements | IMPLEMENTED—VERIFIED |
| Usability and accessibility requirements | IMPLEMENTED—VERIFIED |
| Reliability and concurrency requirements | IMPLEMENTED—VERIFIED |
| Compatibility requirements | IMPLEMENTED—VERIFIED |
| Automated verification | IMPLEMENTED—VERIFIED |
| Lesson 9 application hardening | IMPLEMENTED—VERIFIED |
| Local Release publication | IMPLEMENTED—VERIFIED |
| Project and operational documentation | IMPLEMENTED—VERIFIED |
| Azure production deployment | IMPLEMENTED—VERIFIED |
| Production database integration | IMPLEMENTED—VERIFIED |
| Production role provisioning | IMPLEMENTED—VERIFIED |
| Production application workflows | IMPLEMENTED—VERIFIED |
| Production deployment acceptance under AC-012 | IMPLEMENTED—VERIFIED |

**Overall result:** The CEMS requirements addressed by Lessons 1–10 have been implemented and verified according to the recorded project evidence. The application is deployed to Azure, production role provisioning is complete, and the Lesson 10 application verification has been completed. The project has completed its cloud deployment and end-to-end application acceptance phase.

## 9. GitHub Actions CI and Release Artifact Evidence

### 9.1 Successful main-branch verification

**Workflow:** CEMS CI  
**Workflow run:** https://github.com/Yambito23/CampusEvents/actions/runs/48644825343  
**Source commit:** `f33d3a6e28375be5ce6f3b748fee4377d0a4e507`  
**Trigger:** Manual workflow dispatch on `main`  
**Result:** SUCCESS

The downloaded test-results artifact contained `CampusEventsCi.trx`, with the following results:

| Test counter | Result |
|---|---:|
| Total | 78 |
| Executed | 78 |
| Passed | 78 |
| Failed | 0 |
| Errors | 0 |
| Skipped / not executed | 0 |

### 9.2 Release artifact identity and integrity

| Item | Recorded value |
|---|---|
| Release artifact | `campusevents-release-f33d3a6e28375be5ce6f3b748fee4377d0a4e507` |
| Artifact download | https://github.com/Yambito23/CampusEvents/actions/runs/48644825343/artifacts/16456223086 |
| GitHub artifact digest | `sha256:fb393f422477a75653f6830028602eadd480f3986bfff44eefdba5892083ad98` |
| Downloaded package | `campusevents-release.zip` |
| Downloaded ZIP SHA-256 | `14ebb5220bf93da925657de3310d63d90ce710e983a6c04cd81fd7f48baca0e0` |
| Test-results artifact | `campusevents-test-results-48644825343` |
| Test-results download | https://github.com/Yambito23/CampusEvents/actions/runs/48644825343/artifacts/16456381551 |
| GitHub test-results artifact digest | `sha256:f9475c7f071f493a5296627abab5a962e11f33e6ca12d0a55c255b760d58681e` |

The downloaded Release ZIP checksum was independently calculated using Windows `certutil -hashfile` with SHA-256. The GitHub artifact digests identify the uploaded artifact objects and are recorded separately from the checksum of the ZIP inside the downloaded Release artifact.

### 9.3 Deliberate CI failure verification

A temporary test-only change was committed to verify that failing tests prevent Release publication.

| Item | Recorded value |
|---|---|
| Failed workflow run | https://github.com/Yambito23/CampusEvents/actions/runs/48638903742 |
| Test-change commit | `35ac71cf7fc5ca6877696191684a8062a5b758d7` |
| Deliberate change | Changed the expected registration count from `0` to `1` in `RegistrationServiceTests.cs` |
| Test result | FAILED, as expected |
| Test-results upload | Succeeded |
| Release publication | Skipped |
| Release packaging and SHA-256 | Skipped |
| Release artifact upload | Skipped |

The assertion was restored in commit `58dd3fac73909cd264bba8e10acae55e83d9f105`. The subsequent pull-request CI run succeeded:

https://github.com/Yambito23/CampusEvents/actions/runs/48641294631

The temporary failure-verification pull request was closed without merging.

**CI acceptance result:** IMPLEMENTED—VERIFIED. The successful run produced downloadable Release and test-results artifacts, and the deliberate failing-test run prevented Release publication and packaging.