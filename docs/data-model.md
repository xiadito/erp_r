# Data Model and Naming Map

Stage 1 reference for the Restaurant ERP v1: what the data looks like, what everything is called in English, and how to build and verify it on Windows.

> **How to use this document** (working model in `CLAUDE.md` section 1).
> - This is the **specification** for Stage 1: *what* each file must contain, *why*, and which library elements are involved.
> - **Claude implements against it, and you review against it.** The concept tables say what you need to know to judge each file; the linked official docs go deeper. Section 11 is the acceptance checklist.
> - It contains no finished C# files on purpose. The code lives in `api/`, and this document is what that code is checked against.

**Contents**

1. [Naming map (Portuguese guide to English)](#1-naming-map-portuguese-guide-to-english)
2. [The `Transaction` entity](#2-the-transaction-entity)
3. [Enums](#3-enums)
4. [`AppDbContext` and the Fluent API](#4-appdbcontext-and-the-fluent-api)
5. [Connection string, user secrets, `Program.cs` changes](#5-connection-string-user-secrets-programcs-changes)
6. [Expected PostgreSQL schema and EF Core to SQL mapping](#6-expected-postgresql-schema-and-ef-core-to-sql-mapping)
7. [PostgreSQL specifics you must understand](#7-postgresql-specifics-you-must-understand)
8. [Business rules and invariants](#8-business-rules-and-invariants)
9. [Rejected extra fields](#9-rejected-extra-fields)
10. [Target folder structure](#10-target-folder-structure)
11. [Stage 1: Done when and Windows checklist](#11-stage-1-done-when-and-windows-checklist)
12. [Locale and currency policy](#12-locale-and-currency-policy)
13. [Open decisions](#13-open-decisions)

---

## 1. Naming map (Portuguese guide to English)

The original build guide was written in Portuguese. This table is the single source of truth for the English names used in the repository. If a name is missing here, add it here first.

### 1.1 Project, folders, and files

| Guide (PT) | English | Why |
| --- | --- | --- |
| Repo `erp-restaurante/` | Repo root `erp_r/` | The repository already exists under this name. |
| `ErpRestaurante.Api` (project, `.csproj`, root namespace) | `RestaurantErp.Api` | English, modifier first. .NET naming guidelines PascalCase acronyms of three or more letters (`Erp`, not `ERP`). |
| `api/`, `web/` | same | Already English. |
| `Data/`, `Models/`, `Services/`, `Migrations/` | same | Standard .NET folder names. |
| `Models/Enums.cs` | `Models/TransactionType.cs` and `Models/ExpenseCategory.cs` | One public type per file. |
| `Models/Lancamento.cs` | `Models/Transaction.cs` | See the domain table. |
| `Models/Dtos.cs` (Stage 2) | `Models/Dtos.cs` | Allowed exception to one-type-per-file: a few small request records. |
| `Data/ConsultasLancamento.cs` (Stage 4) | `Data/TransactionQueries.cs` | Convention: `<Entity>Queries` static class holding extension methods. |
| `Services/Classificador.cs` (Stage 3) | `Services/CategoryClassifier.cs` | |
| `Services/CalculoFechamento.cs` (Stage 4) | `Services/MonthlyClosingCalculator.cs` | "Monthly closing" (month-end close) is the standard accounting term. |
| record `FechamentoMensal` | `Models/MonthlyClosing.cs` containing `record MonthlyClosing` | Shape of the closing response. |
| Migration `Inicial` | `InitialCreate` | The name used throughout the EF Core documentation. |
| DB file `erp.db` | PostgreSQL database **`restaurante_pastor`** | The project uses PostgreSQL, not SQLite (decided November 3, 2026). Server-level names are lowercase `snake_case`, the PostgreSQL convention, so they never need quoting. |
| (none) | Login role **`erp_app`** | The app's own login, owner of `restaurante_pastor`. The `postgres` superuser is for administration only. |
| Connection string key `Default` | `DefaultConnection` | Matches the Microsoft template convention. Its value lives in user secrets under `ConnectionStrings:DefaultConnection` (section 5). |

### 1.2 Domain

| Guide (PT) | English | Why |
| --- | --- | --- |
| Entity `Lancamento` | **`Transaction`** | The common US small-business bookkeeping term (QuickBooks, Wave). Rejected: `Entry` (collides with `DbContext.Entry()`), `JournalEntry` (implies double-entry accounting), `LedgerEntry` (verbose). No clash with `System.Transactions` because that namespace is not imported by default. |
| `DbSet`/table `Lancamentos` | `DbSet<Transaction> Transactions` / table `Transactions` | EF Core takes the table name from the `DbSet` property name. |
| Enum `TipoLancamento` | `TransactionType` | |
| `Entrada` / `Saida` | `Income` / `Expense` | The closing becomes a simple cash-basis P&L: income minus expenses equals net income. |
| Enum `Categoria` | `ExpenseCategory` (the property is still called `Category`) | The type name itself encodes the rule "categories apply to expenses only". |
| `Custo` | `CostOfGoodsSold` | COGS, the US term for what the guide calls CMV. UI label: "Cost of goods sold (COGS)". |
| `DespesaFixa` | `FixedExpense` | |
| `DespesaVariavel` | `VariableExpense` | |
| `Id, Data, Valor, Descricao, Tipo, Categoria` | `Id, Date, Amount, Description, Type, Category` | |
| `AppDbContext` | `AppDbContext` | Already neutral. |

> **Terminology rule: "Transaction" always means a financial transaction** (one row of income or expense). A *database* transaction is always called by its full name, `IDbContextTransaction` (or "DB transaction"). Never use the bare word for both, and do not import `System.Transactions` in this project.

### 1.3 Later-stage names (fixed now so nothing gets renamed later)

| Guide (PT) | English |
| --- | --- |
| `CriarLancamentoRequest(Data, Valor, Descricao, Tipo, Categoria)` | `CreateTransactionRequest(Date, Amount, Description, Type, Category)` |
| `CorrigirCategoriaRequest(Categoria)` | `UpdateCategoryRequest(ExpenseCategory Category)` |
| `ConsultasLancamento.DoMesAsync(ano, mes)` | `TransactionQueries.ForMonthAsync(year, month)`, used as `db.Transactions.ForMonthAsync(2026, 9)` |
| `Classificador.Sugerir(descricao)` | `CategoryClassifier.Suggest(description)`, returns `ExpenseCategory?` |
| `Regras`, `Chave`, `Separadores`, `Normalizar` | `Rules`, `(string Keyword, ExpenseCategory Category)`, `Separators`, `Normalize` |
| `CalculoFechamento.Calcular` / `ParaCsv` / `Br` | `MonthlyClosingCalculator.Calculate` / `ToCsv` / `FormatAmount` |
| `FechamentoMensal(Ano, Mes, TotalEntradas, TotalSaidas, Custo, DespesaFixa, DespesaVariavel, SemCategoria, Resultado)` | `MonthlyClosing(Year, Month, TotalIncome, TotalExpenses, CostOfGoodsSold, FixedExpenses, VariableExpenses, Uncategorized, NetIncome)` |
| Routes `/api/lancamentos`, `PUT /{id:int}/categoria` | `/api/transactions`, `PUT /api/transactions/{id:int}/category` |
| Query string `?ano=&mes=` | `?year=&month=` |
| `/api/fechamentos/{ano}/{mes}` and `.../csv` | `/api/monthly-closings/{year:int}/{month:int}` and `.../csv` |
| `fechamento-2026-09.csv` | `monthly-closing-2026-09.csv` |
| Swagger title "ERP v1" | "Restaurant ERP v1" |
| Angular `lancamentos-api` / `LancamentosApi` | `transactions-api.ts` / `TransactionsApi` |
| TS methods `criar`, `listar`, `corrigirCategoria`, `fechamento` | `create`, `listByMonth`, `updateCategory`, `getMonthlyClosing` |
| TS `Tipo`, `Categoria`, `Lancamento`, `NovoLancamento`, `ResumoFechamento`, `hojeISO()` | `TransactionType`, `ExpenseCategory`, `Transaction`, `NewTransaction`, `MonthlyClosing`, `todayIso()` |
| Pages `lancar`, `lista-mes`, `fechamento` | `pages/new-transaction` (class `NewTransaction`), `pages/monthly-transactions` (`MonthlyTransactions`), `pages/monthly-closing` (`MonthlyClosingPage`, to avoid a clash with the `MonthlyClosing` interface) |
| Angular routes `lancar`, `lancamentos`, `fechamento` | `new`, `transactions`, `closing` |

---

## 2. The `Transaction` entity

One row = one money movement (income or expense). Table name: `Transactions`.

| Field | C# type | Nullable | PostgreSQL column | Constraints / default | Why |
| --- | --- | --- | --- | --- | --- |
| `Id` | `int` | no | `integer GENERATED BY DEFAULT AS IDENTITY`, primary key | Generated by the database (EF Core convention: a property named `Id` is the key). | Clients never send it. Gives a stable tie-break when sorting (`ThenBy(t => t.Id)`). |
| `Date` | `DateOnly` | no | `date` | Required. Stage 2 rejects `default` (0001-01-01). | The business date has no time or time zone. A native `date` compares and sorts chronologically, so `>=` / `<` month filters work in the database and can use the index. |
| `Amount` | `decimal` | no | `numeric(18,2)` | Always greater than 0, at most 2 decimal places (checked by the app). `HasPrecision(18, 2)` sets the column type. | No binary rounding error (unlike `double`). `numeric` is exact, so filtering, sorting, and summing by `Amount` in SQL are correct (section 7). |
| `Description` | `string` | no | `character varying(200)` | Required, trimmed, at most 200 characters (`HasMaxLength(200)`). C# default `""`. | PostgreSQL rejects a longer value with an error. The Stage 2 endpoint checks first, so the client gets a 400 instead of a 500. |
| `Type` | `TransactionType` | no | `integer` | Must be a defined value (1 or 2). | Sets the direction (income or expense) so `Amount` can stay positive. |
| `Category` | `ExpenseCategory?` | **yes** | `integer NULL` | `null` for income, and `null` for an expense that has not been categorized. | An uncategorized expense shows up as "Uncategorized" in the monthly closing, which is a useful warning. |

Other facts:

- **Index:** `IX_Transactions_Date` on `Date`. The most common query is "transactions for a month".
- **Enums as int:** EF Core stores enums as integers by default; no value converter is needed. JSON uses strings through `JsonStringEnumConverter` (configured in Stage 2).
- **Why enum values start at 1:** a missing enum value in a JSON request deserializes to `0`. Because no member has the value 0, `Enum.IsDefined` catches it.

### Concepts and library elements for the entity file

Know these before reviewing `Models/Transaction.cs`:

| Element | What it is and why it is used here | Docs |
| --- | --- | --- |
| Entity class (POCO) | A plain C# class that EF Core maps to a table; each public property with a getter and setter maps to a column. | [EF Core: creating a model](https://learn.microsoft.com/ef/core/modeling/) |
| Key by convention (`Id`) | A property named `Id` or `<TypeName>Id` becomes the primary key, and an `int` key is generated by the database. | [Keys](https://learn.microsoft.com/ef/core/modeling/keys) |
| `DateOnly` | .NET type for a calendar date without time. Fits "business date". The Npgsql provider maps it to PostgreSQL `date`. | [DateOnly and TimeOnly](https://learn.microsoft.com/dotnet/standard/datetime/how-to-use-dateonly-timeonly) |
| `decimal` and the `m` suffix | Base-10 floating type for money. A literal such as `150.00m` is a `decimal`; `150.00` alone is a `double`. | [Floating-point numeric types](https://learn.microsoft.com/dotnet/csharp/language-reference/builtin-types/floating-point-numeric-types) |
| Nullable value type (`ExpenseCategory?`) | `Nullable<T>`: the enum **or** `null`. EF Core maps it to a nullable column. | [Nullable value types](https://learn.microsoft.com/dotnet/csharp/language-reference/builtin-types/nullable-value-types) |
| Nullable reference types | Why `string Description` needs an initializer (the compiler warns about a possible `null`). | [Nullable reference types](https://learn.microsoft.com/dotnet/csharp/nullable-references) |
| File-scoped namespace | `namespace RestaurantErp.Api.Models;` applies to the whole file. | [Namespaces](https://learn.microsoft.com/dotnet/csharp/fundamentals/types/namespaces) |

Review questions (answer them before accepting Stage 1): Why is `Amount` a `decimal` and not a `double`? Why is `Category` nullable while `Type` is not? Why is there no `Id` in a request later?

---

## 3. Enums

Two files, one public enum each, with **explicit numeric values starting at 1**. The number is what the database stores, so explicit values make stored data safe if someone reorders the members later.

### `TransactionType`

| Member | Value | Meaning and examples |
| --- | --- | --- |
| `Income` | 1 | Money in: daily sales, card settlements. |
| `Expense` | 2 | Money out: purchases, bills, payroll. |
| (unused) | 0 | Intentionally has no member; 0 means "missing". |

### `ExpenseCategory` (expenses only)

| Member | Value | Meaning and examples |
| --- | --- | --- |
| `CostOfGoodsSold` | 1 | Goes into a dish or is resold: meat, tomatoes, beverages for resale. |
| `FixedExpense` | 2 | Keeps the doors open, stable amount: rent, base salaries, accountant, internet. |
| `VariableExpense` | 3 | Keeps the doors open, fluctuating amount: electricity, gas, card fees. |

Docs: [Enumeration types](https://learn.microsoft.com/dotnet/csharp/language-reference/builtin-types/enum) and [EF Core: enum mapping and value conversions](https://learn.microsoft.com/ef/core/modeling/value-conversions).

---

## 4. `AppDbContext` and the Fluent API

`Data/AppDbContext.cs` is the class that represents your database session. Its required contents:

- It **inherits from `DbContext`**.
- A **constructor** that accepts `DbContextOptions<AppDbContext>` and passes it to the base constructor. Use the classic constructor syntax, not a C# 12 primary constructor, to stay consistent with the learning material.
- One `DbSet<Transaction>` property named `Transactions`.
- An override of `OnModelCreating(ModelBuilder modelBuilder)` configuring the entity:

| Configuration | Purpose |
| --- | --- |
| `Description`: `HasMaxLength(200)` and `IsRequired()` | Becomes `character varying(200) NOT NULL`. PostgreSQL enforces both. |
| `Amount`: `HasPrecision(18, 2)` | Becomes `numeric(18,2)`: up to 16 digits before the decimal point and 2 after. PostgreSQL enforces it. **A third decimal place is rounded silently** (section 7). This is the only addition to the original guide's model. |
| `HasIndex` on `Date` | Creates `IX_Transactions_Date` for the month filter. |

### Library elements

| Element | What it does and why it is the right choice | Docs |
| --- | --- | --- |
| `DbContext` | The unit-of-work session with the database: tracks entities you load or add, and writes the changes on `SaveChanges`. Registered with a *scoped* lifetime (one per request). | [DbContext lifetime, configuration, and initialization](https://learn.microsoft.com/ef/core/dbcontext-configuration/) |
| `DbSet<T>` | The table as seen from C#. You query and add through it. The property name becomes the table name. | [DbSet<TEntity> API](https://learn.microsoft.com/dotnet/api/microsoft.entityframeworkcore.dbset-1) |
| `DbContextOptions<T>` | Carries the provider and connection settings into the context through the constructor, so the context itself does not know about PostgreSQL. This is how dependency injection configures it. | [DbContextOptions<TContext> API](https://learn.microsoft.com/dotnet/api/microsoft.entityframeworkcore.dbcontextoptions-1) |
| `OnModelCreating` and `ModelBuilder` | The hook where you configure the model with the **Fluent API**; `ModelBuilder` is the entry point (`modelBuilder.Entity<T>()`). Fluent API wins over conventions and data annotations. | [ModelBuilder API](https://learn.microsoft.com/dotnet/api/microsoft.entityframeworkcore.modelbuilder), [Modeling overview](https://learn.microsoft.com/ef/core/modeling/) |
| `EntityTypeBuilder<T>` | Returned by `Entity<T>()`. Exposes `Property(...)`, `HasIndex(...)`, `HasKey(...)`, `ToTable(...)`. | [EntityTypeBuilder<T> API](https://learn.microsoft.com/dotnet/api/microsoft.entityframeworkcore.metadata.builders.entitytypebuilder-1) |
| `Property(...)`, `HasMaxLength`, `IsRequired`, `HasPrecision` | Per-property configuration. | [Entity properties](https://learn.microsoft.com/ef/core/modeling/entity-properties) |
| `HasIndex` | Declares a (non-unique) index; migrations generate the `CREATE INDEX`. | [Indexes](https://learn.microsoft.com/ef/core/modeling/indexes) |

When reviewing the configuration, note that a lambda such as `t => t.Date` tells EF Core which property is being configured. The compiler checks it, unlike a magic string such as `"Date"`.

---

## 5. Connection string, user secrets, `Program.cs` changes

### The connection string and where it lives

The value of **`DefaultConnection`** has this shape:

```
Host=localhost;Port=5432;Database=restaurante_pastor;Username=erp_app;Password=<the erp_app password>
```

It contains a password, so it must **never be committed**. In particular, it stays out of `appsettings.json` and `appsettings.Development.json`, which are committed. It lives in **user secrets** instead:

- **Where the file is.** User secrets are a JSON file in your Windows profile, `%APPDATA%\Microsoft\UserSecrets\<UserSecretsId>\secrets.json`, outside the repository. The `<UserSecretsId>` is a GUID that `dotnet user-secrets init` writes into the `.csproj`.
- **When they are loaded.** `WebApplication.CreateBuilder` reads them **only in the `Development` environment**. `dotnet run` uses Development through `launchSettings.json`, and `dotnet ef` runs the app's startup code in Development unless told otherwise. Confirm this in Stage 1: `dotnet ef database update` must find the string.
- **Not encrypted.** The file is plain text, protected only by your Windows account. That is acceptable for a development machine. Production needs a real secret store, which is a deployment decision for after v1.
- **No partial values.** Configuration sources replace a key's whole value; they don't merge pieces of it. So the **whole** connection string lives in user secrets, and `appsettings.json` has no `ConnectionStrings` section at all.

Who does what in Stage 1 (section 11):
1. **Claude** runs `dotnet user-secrets init` (it changes the `.csproj`, so it is part of the reviewed diff).
2. **You** store the connection string, typing the password yourself. Either way works:
   - **In Visual Studio:** right-click the `RestaurantErp.Api` project in Solution Explorer, choose **Manage User Secrets**, and paste this into the `secrets.json` that opens:
     ```json
     {
       "ConnectionStrings": {
         "DefaultConnection": "Host=localhost;Port=5432;Database=restaurante_pastor;Username=erp_app;Password=<your password>"
       }
     }
     ```
   - **In a terminal:** use Windows Terminal or Visual Studio's terminal, not the Claude app's Terminal panel, which Claude can read:
     ```powershell
     dotnet user-secrets set "ConnectionStrings:DefaultConnection" "Host=localhost;Port=5432;Database=restaurante_pastor;Username=erp_app;Password=<your password>"
     ```
     PSReadLine 2.2 and later does not save lines containing the word `password` to the history file (verify on your machine with `Get-Content (Get-PSReadLineOption).HistorySavePath -Tail 5`).
3. **Claude never reads or prints the secret.** It does not run `dotnet user-secrets list` and does not open `secrets.json`. If you use **Manage User Secrets** in Visual Studio, that file opens in your editor, not Claude's. It only runs commands that use the string, such as `dotnet ef database update`.

Always run `dotnet run`, `dotnet ef`, and `dotnet user-secrets` from `api/`. These commands look for the project file in the current folder, and the secrets belong to that project.

Docs: [Safe storage of app secrets in development](https://learn.microsoft.com/aspnet/core/security/app-secrets), [Connection strings](https://learn.microsoft.com/ef/core/miscellaneous/connection-strings), [Npgsql connection string parameters](https://www.npgsql.org/doc/connection-string-parameters.html), [Configuration in ASP.NET Core](https://learn.microsoft.com/aspnet/core/fundamentals/configuration/), [Design-time DbContext creation](https://learn.microsoft.com/ef/core/cli/dbcontext-creation).

### `Program.cs` (Stage 1 changes)

1. Add the `using` directives for `Microsoft.EntityFrameworkCore`, `RestaurantErp.Api.Data`, and `RestaurantErp.Api.Models`.
2. Right after creating the builder, read the connection string with `GetConnectionString("DefaultConnection")`.
   - **Fail fast if it is missing.** If it is `null`, throw an `InvalidOperationException` that says to set it with `dotnet user-secrets` (pointing to this section). Without this check, a missing secret becomes a vague connection error later.
   - Then register the context with `AddDbContext<AppDbContext>`, whose lambda calls `UseNpgsql` with that string.
3. Delete the template's WeatherForecast sample and the `app.UseHttpsRedirection();` line (HTTPS returns when you deploy). Keep `AddOpenApi()` and `MapOpenApi()`.

| Element | What it does | Docs |
| --- | --- | --- |
| `IServiceCollection` / `builder.Services` | The dependency-injection registry that you fill before `Build()`. | [Dependency injection in ASP.NET Core](https://learn.microsoft.com/aspnet/core/fundamentals/dependency-injection) |
| `AddDbContext<T>` | Registers your context with a scoped lifetime and wires its `DbContextOptions<T>`. | [AddDbContext API](https://learn.microsoft.com/dotnet/api/microsoft.extensions.dependencyinjection.entityframeworkservicecollectionextensions.adddbcontext) |
| `UseNpgsql` | Selects the PostgreSQL provider (from `Npgsql.EntityFrameworkCore.PostgreSQL`) and passes the connection string. Npgsql is maintained by the Npgsql project, not Microsoft, and is the provider Microsoft's docs list for PostgreSQL. | [Npgsql EF Core provider](https://www.npgsql.org/efcore/), [EF Core database providers](https://learn.microsoft.com/ef/core/providers/) |
| `GetConnectionString(name)` | Shortcut for reading `ConnectionStrings:<name>` from configuration (here: from user secrets). Returns `null` when the key is missing. | [API](https://learn.microsoft.com/dotnet/api/microsoft.extensions.configuration.configurationextensions.getconnectionstring) |

### `.gitignore`

The repository-root file is created in **Stage 0** (`setup-windows.md` section 9.3) from `dotnet new gitignore`. With PostgreSQL it needs no database lines: the data lives in the server's data directory and the password in user secrets, both outside the repository. Stage 1 only checks that `git status` shows no secrets and no data files before committing. **`Migrations/` is committed.**

---

## 6. Expected PostgreSQL schema and EF Core to SQL mapping

The `InitialCreate` migration is **expected** to produce the following. It was written from the provider's documented mappings; formatting may differ by version, so **confirm it against the generated migration** (`dotnet ef migrations script` prints the exact SQL):

```sql
CREATE TABLE "Transactions" (
    "Id"          integer GENERATED BY DEFAULT AS IDENTITY,
    "Date"        date                   NOT NULL,
    "Amount"      numeric(18,2)          NOT NULL,
    "Description" character varying(200) NOT NULL,
    "Type"        integer                NOT NULL,
    "Category"    integer,
    CONSTRAINT "PK_Transactions" PRIMARY KEY ("Id")
);

CREATE INDEX "IX_Transactions_Date" ON "Transactions" ("Date");

-- plus EF's own bookkeeping table:
-- "__EFMigrationsHistory" ("MigrationId" character varying(150) PK, "ProductVersion" character varying(32))
```

The double quotes matter. PostgreSQL folds unquoted names to lowercase, and EF Core keeps the C# PascalCase names (decided November 3, 2026), so hand-written SQL must quote them: `SELECT "Amount" FROM "Transactions";`. Without the quotes, `SELECT Amount FROM Transactions` looks for `transactions.amount` and fails with "relation does not exist".

Use this to review the result in `psql` (`\d "Transactions"`), in pgAdmin, or in the `Up` method of the generated migration.

### EF Core concept to SQL concept

| EF Core / C# | SQL equivalent | Notes |
| --- | --- | --- |
| `DbContext` | A connection plus a unit of work | Tracks changes; `SaveChanges` sends them in **one DB transaction** (`IDbContextTransaction` under the hood). |
| `DbSet<Transaction>` | Table `Transactions` | Table name comes from the property name. |
| Property | Column | Name = property name; type from the provider's type mapping. |
| `ExpenseCategory?` | `integer NULL` | Nullable C# type means nullable column. |
| `Id` convention | `GENERATED BY DEFAULT AS IDENTITY` + `PRIMARY KEY` | Database-generated from a sequence (the SQL-standard replacement for PostgreSQL's older `serial`). |
| `HasIndex(t => t.Date)` | `CREATE INDEX` | Name defaults to `IX_<Table>_<Column>`. |
| `IsRequired()` | `NOT NULL` | |
| `HasMaxLength` / `HasPrecision` | `character varying(n)` / `numeric(p,s)` | Both enforced by PostgreSQL (section 7). |
| Migration (`Up`/`Down`) | Versioned DDL script | History is recorded in `__EFMigrationsHistory`. `migrations add` generates the C# file; `database update` runs the DDL. |
| `db.Transactions.Where(...).OrderBy(...)` | `SELECT ... WHERE ... ORDER BY ...` | Inspect the SQL with `query.ToQueryString()` or [simple logging](https://learn.microsoft.com/ef/core/logging-events-diagnostics/simple-logging). |
| `Add` + `SaveChanges` | `INSERT ... RETURNING "Id"` | One statement inserts the row and returns the generated `Id`, which EF writes back into the entity. |
| Changing a tracked property + `SaveChanges` | `UPDATE` of the changed column only | This is *change tracking*. |

Docs: [Migrations overview](https://learn.microsoft.com/ef/core/managing-schemas/migrations/), [`dotnet ef migrations add`](https://learn.microsoft.com/ef/core/cli/dotnet#dotnet-ef-migrations-add), [Querying data](https://learn.microsoft.com/ef/core/querying/), [Saving data](https://learn.microsoft.com/ef/core/saving/basic).

---

## 7. PostgreSQL specifics you must understand

You know relational basics. These are the PostgreSQL behaviors that matter for reviewing this project.

1. **Strict types.** A column accepts only values of its declared type (or ones PostgreSQL can convert safely). There is no type affinity as in SQLite. Read: [PostgreSQL data types](https://www.postgresql.org/docs/18/datatype.html), [Npgsql EF Core type mapping](https://www.npgsql.org/efcore/mapping/basic.html).
2. **`numeric(18,2)` is exact, but it rounds.** `numeric` is a fixed-point decimal type, so sums and comparisons are exact, matching C# `decimal`. Two consequences:
   - A value with more decimals is **rounded silently** on insert: `150.005` becomes `150.01`, with no error. That makes business rule 2 (section 8) important: the API must reject a third decimal place before it reaches the database.
   - A value with more than 16 digits before the point fails with "numeric field overflow".

   Read: [Arbitrary precision numbers](https://www.postgresql.org/docs/18/datatype-numeric.html#DATATYPE-NUMERIC-DECIMAL).
3. **Math on `Amount` in SQL is now correct (decided November 3, 2026).** The old rule "never filter, sort, or sum by `Amount` in SQL" existed only because SQLite stored `decimal` as TEXT. With `numeric`, `ORDER BY "Amount"`, `WHERE "Amount" > 100`, and `SUM("Amount")` all behave as expected, and the ban is lifted. The Stage 4 closing still sums in C# with `MonthlyClosingCalculator`, a pure function that is easy to review on its own. That is now a design choice, not a workaround.
4. **`date` is a real date type.** `"Date" >= DATE '2026-09-01' AND "Date" < DATE '2026-10-01'` compares dates, not text, and can use `IX_Transactions_Date`.
5. **Length limits are enforced.** A 201-character `Description` fails with error `22001` ("value too long for type character varying(200)"). The API validates first so the client gets a 400, not a 500 (Stage 2).
6. **Identifier case folding.** Unquoted names are folded to lowercase, so EF Core's PascalCase names must be double-quoted in hand-written SQL (section 6). This is the cost of keeping C# and database names identical without an extra naming-convention package.
7. **Identity columns and gaps.** `GENERATED BY DEFAULT AS IDENTITY` takes numbers from a sequence. Ids are never reused, but **gaps are normal**: a rolled-back insert still consumes its number. Never treat `Id` as a row count. Read: [Identity columns](https://www.postgresql.org/docs/18/ddl-identity-columns.html).
8. **Transactional DDL and isolation.** In PostgreSQL even `CREATE TABLE` runs inside a DB transaction. If a migration fails halfway, its changes roll back instead of leaving a half-built schema. The default isolation level is **Read Committed**: each statement sees data committed before it started. Read: [Transaction isolation](https://www.postgresql.org/docs/18/transaction-iso.html).
9. **Query plans are cost-based.** `EXPLAIN SELECT ... WHERE "Date" >= ... AND "Date" < ...` (or `EXPLAIN ANALYZE`, which really runs the query) shows the plan. **On a table with a handful of rows the planner chooses a `Seq Scan`, even though the index exists,** because reading one page is cheaper than going through the index. That is correct, not a broken index. To see the index used, run `SET enable_seqscan = off;` first in a scratch `psql` session. That setting lasts only for that session. With enough rows, expect an `Index Scan` or `Bitmap Index Scan` on `IX_Transactions_Date`. Read: [Using EXPLAIN](https://www.postgresql.org/docs/18/using-explain.html).
10. **Case-sensitive text comparison.** `=` and `LIKE` are case-sensitive; `ILIKE` is the case-insensitive variant. This does not affect the classifier, which runs in C#. It matters only if a search on `Description` is added later.
11. **Backups.** The data is not a single file you can copy. Use `pg_dump -U erp_app -h localhost -Fc restaurante_pastor -f restaurante_pastor.dump`, and restore with `pg_restore`. Read: [`pg_dump`](https://www.postgresql.org/docs/18/app-pgdump.html). Keep dump files out of the repository: they contain real financial data.

---

## 8. Business rules and invariants

| # | Rule | Enforced where |
| --- | --- | --- |
| 1 | `Amount > 0`; `Type` alone sets the direction. | Stage 2 `POST` returns 400 "Amount must be greater than zero."; Stage 5 `Validators.min(0.01)` (UX only). No DB `CHECK` for now (section 9). |
| 2 | At most 2 decimal places. | Stage 2 check comparing the amount with `decimal.Round(amount, 2)` returns 400. **Required, not optional:** without it, `numeric(18,2)` silently rounds a third decimal place (section 7.2). |
| 3 | `Type` must be `Income` or `Expense`; 0 means missing. | Stage 2 `Enum.IsDefined`; `JsonStringEnumConverter` with `allowIntegerValues: false`. |
| 4 | `Category` is only for expenses; income is always `null`. | Stage 2/3 `POST` forces `null` for income; Stage 3 `PUT` returns 400 "Income transactions cannot have a category."; the classifier is only called for expenses. |
| 5 | Expense category precedence: value sent by the client, then `CategoryClassifier.Suggest`, then `null` ("Uncategorized"). A provided category must be defined. | Stage 3 `POST` (`req.Category ?? CategoryClassifier.Suggest(...)`); `Enum.IsDefined` in Stage 2 `POST` and Stage 3 `PUT`. |
| 6 | `Type` is immutable after creation; only `Category` can change. | No edit endpoint in v1. |
| 7 | `Description` is required, trimmed, and at most 200 characters. | Stage 2 `POST`: `IsNullOrWhiteSpace`, trim, length check (PostgreSQL would reject it with an error, which becomes a 500). |
| 8 | `Date` is required and date-only. A month is `[first day, first day of next month)`. | Stage 2 rejects `Date == default`; month bounds live only in `TransactionQueries.ForMonthAsync`; Stage 5 uses a local `todayIso()`, never `toISOString()`. |
| 9 | Query year 2000-2100 and month 1-12. | Stage 2 `GET` and Stage 4 return 400 "Invalid year/month." |
| 10 | The monthly closing totals are computed in C# by `MonthlyClosingCalculator`, from the month's rows loaded by date. SQL may filter, sort, and sum `Amount` (native `numeric`, section 7.3), but the closing does not depend on it. | Stage 4. |
| 11 | `TotalExpenses = COGS + Fixed + Variable + Uncategorized`; `NetIncome = TotalIncome - TotalExpenses`. | Stage 4 calculator; verify by hand in Stage 4 testing. |
| 12 | Ids are generated by the database; clients never send them. | `CreateTransactionRequest` has no `Id`. |

Errors are plain English strings through `Results.BadRequest("...")`. No ProblemDetails or FluentValidation in v1.

---

## 9. Rejected extra fields

Anti-over-engineering: each of these was considered and **deliberately left out of v1**. Add one only if real use proves the need (see the unlock rule in `CLAUDE.md`).

| Field / feature | Why rejected |
| --- | --- |
| `CreatedAt` / `UpdatedAt` | `Id` already gives insertion order; no edit endpoint exists. |
| `IsCategoryManual` / `CategorySource` | The classifier runs only at creation; a manual correction simply overwrites `Category`. |
| `Currency` | Single currency (BRL). Documented assumption. |
| `Notes`, `Supplier`, `PaymentMethod` | Scope creep; nothing in v1 reads them. |
| Soft delete, `RowVersion` (concurrency token) | There is no edit or delete, and a single user. |
| Database `CHECK` constraints | With PostgreSQL's `numeric`, a `CHECK ("Amount" > 0)` is now technically sound and would protect against bad rows from any client. It changes the schema and duplicates the endpoint rule, so it is **an open question for the Stage 1 design brief**, not decided here. |

Accepted addition to the original guide: `HasPrecision(18, 2)` on `Amount` (documentation of intent, zero runtime cost).

---

## 10. Target folder structure

```
erp_r/
├── RestaurantErp.slnx                       solution file for Visual Studio (Stage 1; committed)
├── .gitignore
├── .gitattributes
├── .editorconfig
├── CLAUDE.md
├── README.md
├── docs/
│   ├── setup-windows.md
│   └── data-model.md                        (this file)
├── api/                                     project RestaurantErp.Api
│   ├── Data/
│   │   ├── AppDbContext.cs
│   │   └── TransactionQueries.cs            (Stage 4)
│   ├── Models/
│   │   ├── ExpenseCategory.cs
│   │   ├── Transaction.cs
│   │   ├── TransactionType.cs
│   │   ├── Dtos.cs                          (Stage 2)
│   │   └── MonthlyClosing.cs                (Stage 4)
│   ├── Services/
│   │   ├── CategoryClassifier.cs            (Stage 3)
│   │   └── MonthlyClosingCalculator.cs      (Stage 4)
│   ├── Migrations/                          (generated; committed)
│   ├── Properties/launchSettings.json
│   ├── appsettings.json
│   ├── appsettings.Development.json
│   ├── Program.cs
│   ├── RestaurantErp.Api.csproj             (holds the UserSecretsId; the secret itself is outside the repo)
│   └── RestaurantErp.Api.http
└── web/                                     Angular 22 (Stage 5)
    ├── proxy.conf.json
    └── src/app/
        ├── app.routes.ts
        ├── transactions-api.ts
        └── pages/{new-transaction, monthly-transactions, monthly-closing}/
```

---

## 11. Stage 1: Done when and Windows checklist

### Done when

1. `dotnet build` succeeds with 0 errors.
2. `Npgsql.EntityFrameworkCore.PostgreSQL` and `Microsoft.EntityFrameworkCore.Design` are both on major version `10`, and `Microsoft.EntityFrameworkCore.Design` matches `dotnet ef --version` (step 5 explains why the two packages have different patch numbers).
3. `api\Migrations\` contains `<timestamp>_InitialCreate.cs`, `<timestamp>_InitialCreate.Designer.cs`, and `AppDbContextModelSnapshot.cs`. `RestaurantErp.slnx` at the root lists the API project and opens in Visual Studio.
4. The database `restaurante_pastor` has the table `Transactions` with the columns from section 6 and the index `IX_Transactions_Date`.
5. Smoke test: the first `dotnet run` prints 1 row; the second run prints 2 rows (proof of persistence).
6. The smoke-test block is removed and the project still builds. The connection string is in user secrets only: no `ConnectionStrings` section in any `appsettings*.json`, and no password anywhere in `git diff`.
7. No Portuguese identifiers remain in `api\**\*.cs`.
8. Committed with a Conventional Commit, for example `feat(api): add transaction model with PostgreSQL persistence`.

### Step-by-step checklist (PowerShell 7, from the repository root `C:\dev\erp_r`)

Each step says what happens and why.
- **Claude performs the steps** (code and commands) and reports each result in a review guide (`CLAUDE.md` section 1).
- **You review the results and do the acceptance part of "Done when"**: run the app twice, look at the `Transactions` table in pgAdmin or `psql`, and read the migration.
- Stage 1 has no installs or other system-changing steps. **Steps that need the `erp_app` password are yours** (steps 2, 9b, and 17), because Claude never handles it. Run them in Windows Terminal or Visual Studio's terminal, not the Claude app's Terminal panel, which Claude can read.

1. **Verify the toolchain and the server.** `dotnet --version` should print `10.x`; `dotnet ef --version` should respond; `pg_isready -h localhost -p 5432` should print "accepting connections". If not, go back to [`setup-windows.md`](setup-windows.md) (sections 4 and 6).
2. **Verify the database from Stage 0.** Run `psql -U erp_app -h localhost -d restaurante_pastor -c "SELECT current_user, current_database();"`. It asks for the `erp_app` password, so **you** run it and report the result. It must print `erp_app | restaurante_pastor`. If it fails, finish `setup-windows.md` section 6.4 first. The root `.gitignore` already exists from Stage 0; do not run `dotnet new gitignore` again (on an existing file it exits with code 73; with `--force` it overwrites your file).
3. **Create the API project and the solution**, from the repository root:
   ```powershell
   dotnet new webapi -n RestaurantErp.Api -o api
   dotnet new sln -n RestaurantErp
   dotnet sln RestaurantErp.slnx add api\RestaurantErp.Api.csproj
   Set-Location api
   ```
   - `dotnet new sln` creates `RestaurantErp.slnx`, the XML solution format, which is the default in .NET 10.
   - `dotnet sln add` registers the project in it, so double-clicking the file opens the API in Visual Studio (`setup-windows.md` section 3.3).

   Read [`dotnet new` templates](https://learn.microsoft.com/dotnet/core/tools/dotnet-new-sdk-templates#web-api) and [`dotnet sln`](https://learn.microsoft.com/dotnet/core/tools/dotnet-sln) to see what was generated.
4. **Clean `Program.cs`.** Remove the WeatherForecast sample and `app.UseHttpsRedirection();`. Keep the OpenAPI lines. Run `dotnet build` to confirm you did not break anything.
5. **Add the EF Core packages**, both pinned to an exact `10.0.x` version:
   ```powershell
   dotnet add package Npgsql.EntityFrameworkCore.PostgreSQL --version 10.0.3
   dotnet add package Microsoft.EntityFrameworkCore.Design --version 10.0.14
   ```
   - **Which versions.** `10.0.3` was the latest stable Npgsql provider for EF Core 10 on November 3, 2026 ([nuget.org](https://www.nuget.org/packages/Npgsql.EntityFrameworkCore.PostgreSQL)). Do not take `11.0.0-rc.x`, which targets EF Core 11. `10.0.14` was the latest `Microsoft.EntityFrameworkCore.Design` on November 1, 2026 ([nuget.org](https://www.nuget.org/packages/Microsoft.EntityFrameworkCore.Design)). Use the newest `10.0.x` of each when you run this.
   - **Why the patch numbers differ.** Npgsql is released by its own project on its own patch schedule; only its **major** version follows EF Core. `Npgsql.EntityFrameworkCore.PostgreSQL` 10.0.3 requires EF Core `>= 10.0.4` and `< 11`, so NuGet resolves the shared EF Core packages to `10.0.14`, the version `Design` brings in. The rule is: **every EF Core package on major 10, and `Microsoft.EntityFrameworkCore.Design` equal to `dotnet ef --version`**.
   - **Why pin.** Without `--version`, the command takes the latest **stable** version. Once .NET 11 ships, that becomes EF Core 11, which targets `net11.0` only and fails the compatibility check on this `net10.0` project.
   - **Why an exact version, not `10.0.*`.** With `--version 10.0.*` the `.csproj` would contain a *floating* version, and the next restore could silently pick a newer patch. An exact version keeps every build reproducible; upgrading becomes a deliberate change you review.

   Docs: [`dotnet package add` / `dotnet add package`](https://learn.microsoft.com/dotnet/core/tools/dotnet-package-add), [NuGet package versioning](https://learn.microsoft.com/nuget/concepts/package-versioning).
6. **Verify the versions** (replaces `grep`):
   ```powershell
   Select-String -Path .\RestaurantErp.Api.csproj -Pattern 'PackageReference'
   dotnet list package
   ```
   Both packages must be on major `10`, and `Microsoft.EntityFrameworkCore.Design` must match `dotnet ef --version`. A mismatch is the number one cause of strange migration errors. `dotnet list package --include-transitive` also shows the resolved `Microsoft.EntityFrameworkCore` version.
7. **Write the model files** in `Models\`: `TransactionType.cs`, `ExpenseCategory.cs`, `Transaction.cs` (sections 2 and 3). Use the namespace `RestaurantErp.Api.Models`.
8. **Write `Data\AppDbContext.cs`** (section 4). Namespace `RestaurantErp.Api.Data`.
9. **Store the connection string in user secrets** (section 5):
   - a. **Claude** runs `dotnet user-secrets init` in `api\`. If the `.csproj` already has a `<UserSecretsId>`, this changes nothing.
   - b. **You** store the connection string, either with **Manage User Secrets** in Visual Studio or with `dotnet user-secrets set "ConnectionStrings:DefaultConnection" "Host=localhost;Port=5432;Database=restaurante_pastor;Username=erp_app;Password=<your password>"` in `api\` (both in section 5), then tell Claude it is done. Claude does not list or read the secret.
10. **Register the context** in `Program.cs` with `AddDbContext` and `UseNpgsql`, including the fail-fast check for a missing connection string (section 5).
11. **Build first.** `dotnet build`. Read any error before continuing; a failing build makes `migrations add` fail.
12. **Create the migration** (still inside `api\`):
    ```powershell
    dotnet ef migrations add InitialCreate
    ```
    This only generates C# files in `Migrations\`. **The database is still empty.** Review the `Up` method of `Migrations\*_InitialCreate.cs` against the DDL in section 6 **before** applying it. To see the exact SQL: `dotnet ef migrations script`.
13. **Create the table** by applying the migration:
    ```powershell
    dotnet ef database update
    ```
    This connects with the user-secrets connection string, runs the migration's DDL inside one DB transaction in `restaurante_pastor`, and records `InitialCreate` in `__EFMigrationsHistory`. If it says the connection string is missing, the tools did not run in the Development environment (section 5); add `-- --environment Development`.
14. **Confirm nothing secret is tracked:**
    ```powershell
    git status --short
    Select-String -Path .\appsettings*.json -Pattern 'ConnectionStrings|Password'   # must print nothing
    ```
15. **Smoke test (temporary code).** Right after `builder.Build()` in `Program.cs`, a temporary block does the following:
    - opens a DI scope with `CreateScope`;
    - gets the context with `GetRequiredService<AppDbContext>`;
    - adds one `Transaction`: an expense "Beef purchase", `150.00m`, category `CostOfGoodsSold`, today's date via `DateOnly.FromDateTime(DateTime.Today)`;
    - calls `SaveChanges`;
    - loops over `db.Transactions` and prints every row, formatting the date with `{t.Date:yyyy-MM-dd}` and `Amount` with `CultureInfo.InvariantCulture` (on a Portuguese Windows the default culture would print `150,00`).

    The block is clearly marked with a comment so it is easy to find and delete in step 18. **In review**, check that it goes through `CreateScope`. Resolving the context from `app.Services` directly throws in Development: "Cannot resolve scoped service … from root provider".

    | Element | Why | Docs |
    | --- | --- | --- |
    | `CreateScope` | The `DbContext` is *scoped* (one per request). Outside a request you must create a scope by hand. | [Service lifetimes](https://learn.microsoft.com/aspnet/core/fundamentals/dependency-injection#service-lifetimes), [`CreateScope`](https://learn.microsoft.com/dotnet/api/microsoft.extensions.dependencyinjection.serviceproviderserviceextensions.createscope) |
    | `GetRequiredService<T>` | Asks the DI container for an instance; throws if it is not registered (unlike `GetService`). | [`GetRequiredService`](https://learn.microsoft.com/dotnet/api/microsoft.extensions.dependencyinjection.serviceproviderserviceextensions.getrequiredservice) |
    | `Add` / `SaveChanges` | `Add` marks the entity as pending; `SaveChanges` writes the `INSERT` in one DB transaction and fills `Id`. | [Basic saving](https://learn.microsoft.com/ef/core/saving/basic) |
    | `DateOnly.FromDateTime` | Converts today's `DateTime` to a date without time. | [DateOnly](https://learn.microsoft.com/dotnet/standard/datetime/how-to-use-dateonly-timeonly) |

16. **Run it twice.** `dotnet run`, stop with `Ctrl+C`, run again. First run: 1 row. Second run: 2 rows. `Amount` is expected to print as `150.00`, because `numeric(18,2)` stores the scale (not verified yet: confirm how Npgsql reads it back).
17. **Inspect the table** (you do this; it asks for the password):
    ```powershell
    psql -U erp_app -h localhost -d restaurante_pastor
    ```
    Then `\d "Transactions"` (compare with section 6), `SELECT * FROM "Transactions";`, and `EXPLAIN` on a date-range query (read section 7.9 first: expect a `Seq Scan` on so few rows). pgAdmin shows the same under **restaurante_pastor > Schemas > public > Tables**.
18. **Remove the smoke-test block**, then `dotnet build` again.
19. **Check for leftover Portuguese identifiers** (replaces `grep -r`):
    ```powershell
    Get-ChildItem -Path . -Recurse -Filter *.cs |
      Where-Object { $_.FullName -notmatch '\\(bin|obj)\\' } |
      Select-String -Pattern 'Lancamento|Entrada|Saida|Valor|Descricao|Categoria|Custo|Despesa|Fechamento'
    ```
    No output means clean.
20. **Commit** from the repository root, after your review and approval (Conventional Commits). If other uncommitted changes exist, Claude stages the Stage 1 files explicitly instead of using `git add .` (`CLAUDE.md` section 7):
    ```powershell
    Set-Location ..
    git add .
    git commit -m "feat(api): add transaction model with PostgreSQL persistence"
    ```
    Before committing, `git status --short` must list `api/Migrations/`, and `git diff --cached` must contain no password.

### Pitfalls

- `dotnet ef` not found: PATH, or you did not open a new terminal after installing it.
- "Build failed" during `migrations add`: run `dotnet build` and read the first error.
- Changed the model but forgot a migration: runtime error `42703: column "..." does not exist`.
- Running `dotnet ef` or `dotnet run` outside `api\`: "Couldn't find a project to run" or "No project was found".
- Connection errors (`28P01` wrong password, `3D000` missing database, `42501` permission denied, connection refused): see `setup-windows.md` section 12.
- Package version drift: re-check step 6 after any `dotnet add package`.

---

## 12. Locale and currency policy

- **Storage:** plain `decimal Amount`, no currency column. Single currency (BRL), documented assumption.
- **API JSON:** numbers use `.` as the decimal separator; dates are ISO-8601 (`"2026-09-16"`); enum values are the PascalCase member names; property names are `camelCase`.
- **Server-side formatting** (CSV, logs): always `CultureInfo.InvariantCulture`, so the output never depends on the machine's regional settings.
- **UI:** use Angular's `currency: 'BRL'` pipe on the default `en-US` locale, which renders `R$1,234.56`. The guide's optional pt-BR locale step (5.9) is skipped unless the policy changes (open decision 3).
- **CSV (US rules):** comma separator, `.` decimal, UTF-8 with BOM (so Excel reads accents), header such as `Item,Amount (BRL)`. See open decision 2.

---

## 13. Open decisions

Record the outcome here (and in `CLAUDE.md`) once decided.

| # | Decision | Options | Decide before |
| --- | --- | --- | --- |
| 1 | **Classifier keyword language** | Keywords must match the language you type descriptions in. English keywords (`beef`, `rent`, `electricity`) vs Portuguese keywords (`carne`, `aluguel`, `luz`), or both. Code and comments stay English either way; the keyword list is user data. | Stage 3 |
| 2 | **CSV format** | US rules (comma separator, `.` decimal) as in section 12, vs the guide's Brazilian style (`;` separator, decimal comma). A pt-BR Excel opens a comma-separated CSV as a single column. Either accept that, or keep `;` and the decimal comma as a deliberate exception for the end user. | Stage 4 |
| 3 | **UI locale** | Angular default `en-US` (`R$1,234.56`) vs pt-BR number format (`R$ 1.234,56`, the guide's optional step 5.9). | Stage 5 |
| 4 | **Automated tests** | No automated tests in v1 (manual "Done when" checks plus code review), vs a single test project (for example xUnit) for the classifier and the closing calculator. A test project is a second `.csproj`, which the "do NOT do now" list in `CLAUDE.md` forbids, so choosing it means an explicit override of that rule. Raised on November 1, 2026: now that Claude writes the code, tests would be extra review evidence. | Stage 3 |

| 5 | **`CHECK ("Amount" > 0)` in the database** | Raised November 3, 2026, by the move to PostgreSQL (section 9). Keep the rule in the API only, or also add a DB constraint that protects against any client. Adding it changes the schema. | Stage 1 brief |

Status: all five are **open**.

### Decided

| Date | Decision | Outcome |
| --- | --- | --- |
| November 3, 2026 | **Database engine** (changes the locked stack in `CLAUDE.md`) | **PostgreSQL 18** replaces SQLite, through the `Npgsql.EntityFrameworkCore.PostgreSQL` provider. Chosen for native `numeric` and `date` types, a real server to learn, and skills that carry over to data engineering. Installed natively on Windows (`setup-windows.md` section 6), not in Docker. |
| November 3, 2026 | **Math on `Amount` in SQL** | The ban is lifted: SQL may filter, sort, and sum `Amount`. The Stage 4 closing still sums in C# (`MonthlyClosingCalculator`) by design (section 7.3, rule 10). |
| November 3, 2026 | **Database identifier naming** | EF Core defaults, PascalCase (`"Transactions"`, `"Amount"`). No naming-convention package. Hand-written SQL quotes identifiers (section 6). |
| November 3, 2026 | **Credentials** | A dedicated login role `erp_app` owns the database `restaurante_pastor`. The connection string, with its password, lives only in `dotnet user-secrets`. The `postgres` superuser is for administration only. |
