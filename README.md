# Campus Events Management System (CEMS)

CEMS is a server-rendered ASP.NET Core MVC/Razor application with ASP.NET Core Identity, Entity Framework Core, SQL Server, project-owned CSS, and an xUnit test project.

## Repository Layout

- `CampusEvents.slnx` — solution file.
- `src/CampusEvents/` — ASP.NET Core MVC application.
- `tests/CampusEvents.Tests/` — SQL Server-backed and authenticated HTTP tests.
- `docs/Project1-Traceability.md` — Project 1 requirements and acceptance record.
- `docs/Production-Readiness.md` — operational controls and production-readiness decisions.
- `docs/Operations-SOP.md` — deployment standard operating procedure.
- `docs/Recovery-and-Incident-Response.md` — outage diagnosis, database recovery, and security incident procedures.

## Prerequisites and Verified Development Environment

The following environment was recorded during development:

| Component | Installed or configured version |
|---|---|
| .NET SDK | 10.0.404 active; 10.0.401 and 10.0.404 installed |
| Application target framework | `net10.0` |
| EF Core packages | 10.0.13 |
| `dotnet-ef` tool | 10.0.13 |
| Database engine | SQL Server Express LocalDB |
| LocalDB instance | `(localdb)\MSSQLLocalDB` |
| Development database | `CampusEventsDb` |
| Operating system | Windows, x64 |

The exact SQL Server LocalDB engine build was not recorded. To inspect it, connect to the development database using the SQL Server extension or another authorized SQL client and execute:

```sql
SELECT @@VERSION;
```

The application and test projects target .NET 10. Install SDK, runtime, and EF tooling versions compatible with the project and its migrations.

To inspect the installed SDK and runtime information:

```cmd
dotnet --info
```

To inspect the EF Core command-line tool:

```cmd
dotnet ef --version
```

If the matching EF tool is not installed, install version 10.0.13:

```cmd
dotnet tool install --global dotnet-ef --version 10.0.13
```

If it is already installed at another version, update it:

```cmd
dotnet tool update --global dotnet-ef --version 10.0.13
```

## Development Configuration and User Secrets

Run commands from the solution root.

The application already has an initialized User Secrets store. Do not run `dotnet user-secrets init` again unless the project configuration has been intentionally changed.

The existing Development connection uses SQL Server LocalDB:

```text
Server=(localdb)\MSSQLLocalDB;Database=CampusEventsDb;Trusted_Connection=True
```

The connection is stored as:

```text
ConnectionStrings:DefaultConnection
```

To inspect the configured nonsecret connection string:

```cmd
dotnet user-secrets list --project src\CampusEvents
```

For a new Development environment, configure the connection string to point to an isolated Development database:

```cmd
dotnet user-secrets set "ConnectionStrings:DefaultConnection" "Server=(localdb)\MSSQLLocalDB;Database=CampusEventsDb;Trusted_Connection=True" --project src\CampusEvents
```

### Development Seed Accounts

Development seed-account configuration uses four User Secrets keys:

- `SeedAccounts:Organizer:Email`
- `SeedAccounts:Organizer:Password`
- `SeedAccounts:Administrator:Email`
- `SeedAccounts:Administrator:Password`

The existing Development account email values are:

- Organizer: `organizer@campus.local`
- Administrator: `admin@campus.local`

Configure the values using the following commands. Replace each password placeholder with a private password; never commit actual passwords to source control.

```cmd
dotnet user-secrets set "SeedAccounts:Organizer:Email" "organizer@campus.local" --project src\CampusEvents
dotnet user-secrets set "SeedAccounts:Organizer:Password" "REPLACE_WITH_PRIVATE_PASSWORD" --project src\CampusEvents
dotnet user-secrets set "SeedAccounts:Administrator:Email" "admin@campus.local" --project src\CampusEvents
dotnet user-secrets set "SeedAccounts:Administrator:Password" "REPLACE_WITH_PRIVATE_PASSWORD" --project src\CampusEvents
```

The application consumes these settings through its Development identity-seeding workflow. Configuring a secret does not itself create an account; the Development seeding process must run.

Do not use Development seed accounts or their credentials in production.

## Database and Application

Before applying migrations:

1. Confirm that the application is using the intended Development environment.
2. Confirm the SQL Server instance and database name.
3. Confirm that the target database is isolated and is not a production database.
4. Inspect the migration list.
5. For production or shared environments, obtain the required approval and recovery point before applying schema changes.

From the solution root:

```cmd
dotnet restore .\CampusEvents.slnx
dotnet ef migrations list --project src\CampusEvents\CampusEvents.csproj --startup-project src\CampusEvents\CampusEvents.csproj
dotnet ef database update --project src\CampusEvents\CampusEvents.csproj --startup-project src\CampusEvents\CampusEvents.csproj
dotnet run --project src\CampusEvents --launch-profile https
```

For local HTTPS development, trust the ASP.NET Core development certificate once if necessary:

```cmd
dotnet dev-certs https --trust
```

Open the HTTPS address printed by the application. Stop the application with `Ctrl+C`.

The application also supports the ordinary Development run command:

```cmd
dotnet run --project src\CampusEvents
```

## Automated Tests

From the solution root, restore and build the solution:

```cmd
dotnet restore .\CampusEvents.slnx
dotnet build .\CampusEvents.slnx --no-restore
```

Run the complete test project:

```cmd
dotnet test .\tests\CampusEvents.Tests\CampusEvents.Tests.csproj
```

For more detailed test output:

```cmd
dotnet test .\tests\CampusEvents.Tests\CampusEvents.Tests.csproj --no-build --no-restore --logger "console;verbosity=normal"
```

The test project uses SQL Server-backed test databases and authenticated HTTP test hosts. Follow the test fixtures' isolated database configuration. Do not substitute an ordinary production database for the test database.

## Browser Compatibility and Manual Verification

CEMS uses server-rendered MVC/Razor pages, HTML forms, project-owned CSS, and JavaScript.

Use current stable versions of Microsoft Edge, Google Chrome, Mozilla Firefox, and Safari on supported platforms for browser verification. This is the intended compatibility baseline, not a claim that every browser/version combination has received formal certification.

Verify the following in the browser:

- Public Event catalog, search, category filtering, and pagination.
- Event details and navigation.
- Login, registration, and role-restricted navigation.
- Organizer Event management and lifecycle actions.
- Participant registration, My Registrations, and cancellation.
- Administrator Event oversight and account-role management.
- Validation messages, anti-forgery-protected forms, and safe error pages.
- Layout, keyboard navigation, and form usability at supported screen sizes.

Record the browser name, version, environment, observed result, and any defects in the relevant verification record.

## Registration Capacity and Final-Seat Verification

Registration capacity must be enforced by the server and database transaction. Browser availability displays and disabled buttons are not authoritative capacity controls.

The automated concurrency tests include:

- `RegisterAndCapacityEdit_OrderedWritesPreserveInvariant`
- `RegisterAndCapacityEdit_CompetingPostsPreserveInvariant`

These tests exercise the ordering and competition between registration and Event-capacity edits.

For manual final-seat verification, use isolated Development data:

### Procedure 1 — Two Participants Compete for the Final Seat

1. Create or select a future Published Event with capacity for one additional participant.
2. Confirm that exactly one place remains.
3. Sign in as two different Participant accounts in separate browser sessions.
4. Submit both registration forms while the final place is available.
5. Confirm that only one registration succeeds.
6. Confirm that the other request receives the application's full/unavailable response.
7. Verify the persisted Registration count does not exceed Event capacity.

### Procedure 2 — Registration Competes with an Event Capacity Edit

1. Prepare a Published future Event with existing registrations and a capacity that permits one additional registration.
2. Use separate authenticated sessions for a Participant and the authorized Organizer.
3. Submit a registration while the Organizer attempts a capacity edit that would conflict with the current registration count.
4. Verify that the shared Event-locking and transaction behavior prevents the operations from accepting an invalid final state.
5. Confirm that the resulting Event capacity is not below its current Registration count.
6. Confirm that the persisted Registration count and Event capacity remain consistent.

Repeat the procedures with isolated test data. Record the account roles, initial capacity, resulting registration count, and observed outcomes. Never use real participant information for screenshots or course evidence.

## Roles, Error Handling, and Security

Participant access follows account registration. Organizer and Administrator privileges are assigned through protected administrative and Development workflows.

Protected actions enforce server-side authorization and anti-forgery validation. Event ownership and role restrictions must be enforced by the application rather than relying on hidden form fields or browser controls.

Unexpected non-Development failures use the shared Error page. User-facing errors must not disclose technical exception details, credentials, connection strings, or participant information.

The application also includes account POST rate limiting, HTTP request logging with an explicit metadata allowlist, and structured logging for selected privileged actions. Production policies, log access, retention, and host configuration remain subject to the decisions in the production-readiness record.

## Release Handoff and Deployment

Before a release:

1. Restore, build, and test the solution.
2. Review the project traceability and production-readiness records.
3. Confirm the approved source commit.
4. Publish using Release configuration.
5. Record the release artifact location and SHA-256 digest.
6. Confirm the production database target, migration plan, privileges, configuration, and recovery point with the responsible operators.
7. Record deployment and live-verification results.

Detailed operational procedures are maintained separately:

- [Production Readiness](docs/Production-Readiness.md)
- [Deployment Operations SOP](docs/Operations-SOP.md)
- [Recovery and Incident Response](docs/Recovery-and-Incident-Response.md)

Lesson 10 covers the approved deployment host, production configuration, schema migration, artifact promotion, and live verification. Follow its approved deployment procedures; a release-binary rollback does not reverse destructive database migrations.

## Project Traceability and Evidence

The project requirements, acceptance criteria, and verification evidence are maintained in:

[Project 1 Traceability Record](docs/Project1-Traceability.md)

Keep the traceability record aligned with observed results. Do not mark an operational check as verified solely because its documentation or implementation exists.

## Live Production Deployment

**Production URL:** campusevents-webapp-2026-djeja8a9cagkg2h0.brazilsouth-01.azurewebsites.net