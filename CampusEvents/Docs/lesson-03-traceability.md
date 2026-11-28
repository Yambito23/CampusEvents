
# CEMS Lesson 3 — Working Traceability Evidence

| Requirement / Reference | Implementation / Artifact | Verification / Evidence | Status | Notes |
| --- | --- | --- | --- | --- |
| UC-001 | Events Index and retained Details | Application started successfully; manual browser scenarios not executed | PARTIAL | Registration availability and Cancelled Details remain open |
| FR-SRH-001–002 | EventsController.Index | SQL Server automated regression tests passed | VERIFIED FOR LESSON SLICE | 17 total automated tests passed |
| FR-SRH-003 | Details action and View | Details 404 automated test passed | VERIFIED FOR LESSON SLICE | Manual link inspection remains pending |
| FR-SRH-004 / FR-SRH-008 | Details scope | Availability and Cancelled direct-link behavior not fully verified | PARTIAL | Remaining behavior requires additional verification |
| FR-SRH-005–006 | Index predicates and GET form | Automated filtering tests passed | VERIFIED FOR LESSON SLICE | Manual browser criteria inspection remains pending |
| FR-SRH-007 | Index empty state | Zero-results automated test passed | VERIFIED FOR LESSON SLICE | Manual browser inspection remains pending |
| FR-SRH-009 | Count, bounds, and navigation | Automated pagination tests passed | VERIFIED FOR LESSON SLICE | Manual navigation inspection remains pending |
| SRS §11 | Page normalization | Boundary and malformed query HTTP tests passed | VERIFIED FOR LESSON SLICE | Includes invalid page-size HTTP responses |
| NFR-PER-002 | Database query | Build and automated tests passed; no measured performance test performed | PARTIAL | Performance evidence remains open |
| NFR-ACC-001–003 / NFR-COM-002 | Razor and site.css | Keyboard and narrow-viewport inspections not executed | PARTIAL | Accessibility and responsive evidence remain open |
| AC-001 / AC-010 | Catalog and automated checks | Build succeeded; 17 automated tests passed; application started successfully | PARTIAL | Full-system acceptance remains open |

**Evidence context:** `dotnet build` succeeded. `dotnet test tests\CampusEvents.Tests\CampusEvents.Tests.csproj` completed with 17 passed, 0 failed, and 0 skipped. The application started successfully, and the 52 temporary Development practice records were removed.

**Environment:** Windows, .NET 10, SQL Server LocalDB, Development environment. Test scenarios used isolated SQL Server databases and a fixed test clock.

**Date:** 2026-11-28

**Commit reference:** Pending Lesson 3 commit.
