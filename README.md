# erp_r: Restaurant ERP

A small ERP that replaces the spreadsheet a family restaurant uses to close its books. It records income and expenses, classifies expenses, closes the month, and exports a CSV.

**Stack:** ASP.NET Core Minimal API on .NET 10, EF Core with PostgreSQL, Angular 22.

## How this project is built

This is a learning project first and a product second.

- **Claude Code writes the code.** It works in small, reviewable increments, and each one comes with a review guide.
- **The owner decides, reviews, and accepts.** Architecture and product decisions, code review, and acceptance of each stage are the owner's.

The rules for this collaboration, the locked decisions, the conventions, and the stage gates are in [`CLAUDE.md`](CLAUDE.md).

## Every time you open the project

The API needs the PostgreSQL server running. If the service is set to **Automatic** (the default), Windows starts it at boot and there is nothing to do. If you set it to **Manual**, run this from an **(admin)** PowerShell 7 terminal before pressing F5 in Visual Studio:

```powershell
Start-Service -Name postgresql-x64-18
pg_isready -h localhost -p 5432
```

Expected: `localhost:5432 - accepting connections`. Optionally stop it when you finish with `Stop-Service -Name postgresql-x64-18` (admin). More options and troubleshooting: [`docs/setup-windows.md`](docs/setup-windows.md) sections 3.3 and 12.

## Documents

| Document | Purpose |
| --- | --- |
| [`CLAUDE.md`](CLAUDE.md) | Working model, project scope, locked decisions, conventions, stages, and open decisions |
| [`docs/setup-windows.md`](docs/setup-windows.md) | Installing and verifying the toolchain on Windows (Stage 0) |
| [`docs/data-model.md`](docs/data-model.md) | Data model, Portuguese-to-English naming map, and the Stage 1 specification and checklist |
