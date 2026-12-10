# Employee data is personal data

2026-10-08 · dev-a · rule moved to CLAUDE.md rule 12 on 2026-12-10

Code that still breaks the rule; fix it when you work there:

- `SmtpHttpClient` logs recipient email addresses (failed send, whitelist drop).
- `PromotionsService.OpenPromotionExists` puts the employee's name in the error message.
