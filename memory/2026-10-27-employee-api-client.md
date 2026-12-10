# Employee API client caches the employee list

2026-10-27 · dev-b · verified 2026-12-10

With the `EmployeeDataCache` flag on (Production only), `EmployeeApiClient.GetAllAsync` caches the whole list for `CacheExpirationMinutes` and keeps a stale copy for 12 hours. A failed fetch serves the stale copy; with none, `GetAllAsync` throws and `GetByIdAsync` returns `null`.

- An Employee API outage under ~12 hours doesn't reach users.
- Calling `GetAllAsync` several times per request is cheap; don't pass an already fetched list through services just to save a call.
