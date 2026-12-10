# Upgrade EF Core together with .NET

2026-10-29 · dev-b · verified 2026-12-10

On a .NET major upgrade, move `Npgsql.EntityFrameworkCore.PostgreSQL`, `EFCore.NamingConventions`, `Microsoft.EntityFrameworkCore.Tools` and, in the integration tests, `Microsoft.EntityFrameworkCore.Relational` to the matching major in the same change. Keep Tools on the same version as EF Core. A newer C# with an older EF Core breaks queries at run time with no build warning: under C# 14, EF Core 9 couldn't translate `array.Contains(x)`, and Test returned 500s until IPR-4093.

On EF Core 10, arrays in `Contains` work: don't bring back the array-to-list workaround.
