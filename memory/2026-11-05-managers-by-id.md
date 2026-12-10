# Manager emails: managers are found by id, not by name

2026-11-05 · dev-c, merged with dev-a's 2026-11-08 note · IPR-4126 · verified 2026-12-10

`EmailService` resolves the HR manager and the project manager from the Employee API's `hrManagerId` / `managerId` via `IEmployeeLookup.GetByIdAsync`, which returns active people only. A missing id or a leaver drops that recipient with a warning; with no To recipient left, the send fails with 400.

- The Employee API leaves the id empty when a manager's name is ambiguous, so LeoHR has no "exactly one match" check of its own.
- Known gap, accepted: a renamed manager is still missed, because the HR spreadsheet keeps the old name.
