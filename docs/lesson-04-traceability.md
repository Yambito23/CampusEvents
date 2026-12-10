# CEMS Lesson 4 — Working Traceability Evidence

Date: 2026-11-29  
Branch / commit: lesson-04 / `<implementation-commit-hash>`  
Application / test target: net10.0  
Database environment: Development — SQL Server Express LocalDB; automated tests — isolated per-test LocalDB databases with unique generated names  
Automated results: `<exact discovered / executed / passed / failed / skipped totals from dotnet test>`  
Manual observations: Browser verification performed 2026-11-29. Registration, login, Participant access, logout, anonymous redirect, and public Events page checked.

| SRS reference | Implementation | Check | Result |
| --- | --- | --- | --- |
| UC-002, FR-ACC-001–002 | Register action and Identity store | Registration and duplicate email | Passed — ordinary account registered successfully; duplicate email rejected |
| FR-ACC-003–004 | Login and SignInManager | Valid and invalid credentials | Passed — according to completed account tests |
| FR-ACC-005, NFR-SEC-003 | Logout POST | Logout and CSRF protection | Passed — logout and antiforgery checks |
| FR-ACC-006, BR-AUT-001, BR-AUT-004 | Protected endpoints | Anonymous and role access | Passed — ordinary, Organizer, and Administrator accounts accessed `/Participant`; anonymous access redirected to Login |
| FR-ACC-007 | Local return URL processing | Local and external return URL | Passed — according to completed account tests |
| NFR-SEC-001–002 | Identity configuration and roles | Migration and protected access | Passed — Identity migration applied; account access verified |
| NFR-SEC-004–005 | Secrets and safe error responses | Source review and UI errors | Passed — according to completed security checks |
| AC-002, AC-010 | Account and regression suites | HTTP, database and browser checks | Passed — according to completed automated and browser tests |

Migration upgrade: Existing `AspNetUsers.Id` primary key preserved. Existing `Events.OrganizerId` foreign key preserved. Identity fields were added to the existing user table, and the new Identity tables were created without dropping and recreating the existing Events or Categories tables.

Executed commands:
- `dotnet build`
- `dotnet test tests\CampusEvents.Tests\CampusEvents.Tests.csproj`
- `dotnet ef database update --project src\CampusEvents\CampusEvents.csproj --startup-project src\CampusEvents\CampusEvents.csproj -- --environment Development`
- `dotnet package add Microsoft.AspNetCore.Mvc.Testing --version 10.0.1 --project tests\CampusEvents.Tests\CampusEvents.Tests.csproj`

