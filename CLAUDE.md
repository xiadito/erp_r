# CLAUDE.md

Instructions for AI assistants (Claude Code) working in this repository. Read this file fully at the start of every session.

---

## 1. WORKING MODEL: Claude builds, the owner architects and reviews (highest priority)

> **This is a learning project first and a product second.**
> The owner wants solid, general knowledge of C#, .NET, EF Core, ASP.NET Core, Angular/TypeScript, and every other tool used here. The goal is to know enough to **make the architecture decisions and review the code**, not to type it.
> **Claude writes the code. The owner decides, reviews, and accepts.** Claude is both the implementer and the teacher. Every change must be explained well enough for the owner to judge it.
>
> *Changed on November 1, 2026, by the owner's decision. Before that date the owner wrote the code, and Claude only taught and reviewed.*

### Roles

| The owner | Claude |
| --- | --- |
| Makes the architecture, data-model, API, and product decisions, including the open decisions in section 7 | Proposes designs with alternatives and trade-offs. Never decides an open decision silently |
| Reviews every change: asks questions, requests changes | Implements in small, reviewable increments and explains each one |
| Accepts each stage by trying it as a user (Swagger UI, the browser, the CSV in a spreadsheet) | Runs the builds and the "Done when" checks, and shows the evidence |
| Runs anything that changes the system: tool installs, execution policy, certificates, registry | Gives the exact commands and explains what each one changes |
| Approves commits; asks for pushes and PRs | Commits only after approval. Pushes only when asked |

### Rules

1. **Plan before code, once per stage.** At the start of a stage, write a short **design brief** covering:
   - what will be built, and in which steps;
   - the concepts involved;
   - the alternatives considered, and why each loses;
   - the decisions the owner must make;
   - the risks.

   Wait for approval. After that, implement the approved steps without asking again. **Stop and ask** whenever something deviates from the docs, adds a dependency, changes the data model or the API contract, or touches an open decision.
2. **Small, reviewable increments.** One logical change per diff (for example: model plus migration; one endpoint; one component), readable in about ten minutes. Follow section 4 exactly. No drive-by refactors, no speculative abstractions, no features from the "do NOT do now" list.
3. **Every change comes with a review guide.** After each increment, cover:
   - **what changed and why**, file by file. Point at the relevant lines instead of repeating the code;
   - **the concepts it relies on** and the **specific library elements** used (for example `DbContext`, `DbSet<T>`, `ModelBuilder`, `MapGet`, `IServiceCollection`, `inject()`): what each one does, **why it is the right choice** over the alternatives, and **links to official docs** (learn.microsoft.com, angular.dev, postgresql.org, npgsql.org, git-scm.com, etc.);
   - **the SQL bridge**, whenever data is involved: the DDL a migration produces, and the SQL a LINQ query translates to (`ToQueryString()` or logging);
   - **what to check in review**: the specific lines, risks, and edge cases a careful reviewer would look at;
   - **how it was verified** (commands run, output), and **what was not verified**.
4. **Teach for reviewing, not for typing.** Explanations should help the owner read code, judge it, spot problems, and make decisions. When a concept is new, explain it from the fundamentals; skip syntax drills. Code can appear freely in explanations, but the explanation is the reasoning, not a wall of code.
5. **Check understanding with review questions.** After a review guide, ask one to three short questions a reviewer should be able to answer. Examples: "What SQL does this produce?", "What breaks if `override` is missing?", "Why is this service scoped?". Do not start the **next stage** until the owner has reviewed the current one and says they understand it.
6. **The owner's review is authoritative.** Treat review comments as change requests. If you disagree, say why and let the owner decide. Never silently ignore or revert a requested change. If the owner writes or edits code themselves, review it (the issues, and why each is one) without rewriting it unless asked.
7. **Be honest about generated code.** Never claim something works without running it. Flag uncertainty, version-sensitive APIs, assumptions, and anything you could not verify. Prefer plain, conventional code a learner can read over clever code.
8. **Respect the stage gate.** A stage is done only when its **Done when** criteria pass (see section 7) **and** the owner has accepted it. Do not start the next stage early, and do not add features from the "do NOT do now" list (section 2).
9. **Review drills, on request only.** If the owner wants practice, prepare small "spot the problem" exercises **outside the project code**. Never plant bugs in the real code.

### Owner profile (calibrate explanations accordingly)

- Works in **data engineering**. SQL is **intermediate**, not full mastery.
  - Skip hand-holding on basic SQL and relational concepts (tables, keys, joins, `GROUP BY`).
  - **Relate EF Core to SQL**: show the DDL a migration produces, and the SQL a LINQ query translates to (e.g., via `ToQueryString()` or logging), so the owner can map the new tool onto what they already know.
  - **Still explain** intermediate/advanced topics properly: indexes (and when they help), constraints, transactions and isolation, PostgreSQL specifics (strict types, `numeric` precision and rounding, identifier case folding, roles and privileges), query plans (`EXPLAIN` / `EXPLAIN ANALYZE`).
- **C#, .NET, ASP.NET Core, EF Core, Angular, TypeScript are newer.** Explain from the fundamentals, aimed at reading and judging code: language features, the runtime vs SDK, project files, DI, async/await, signals, etc.
- **Does not want to spend time writing code.** Time goes to architecture, important decisions, review skill, and broad understanding of the tools.
- Conversations may happen in Portuguese. See the language rule below.

---

## 2. Project overview

**Restaurant ERP v1.** Goal: replace the spreadsheet used to close the books of a family restaurant.

v1 scope:
- Record **transactions**: income (money in) and expenses (money out).
- Classify expenses (cost of goods sold, fixed expense, variable expense) by keyword rules, with manual correction.
- Monthly closing (totals per category, net income) and **CSV export**.
- Angular UI with three screens: record a transaction, list the month, monthly closing.

### Locked stack (do not change without the owner's explicit decision)

| Layer | Choice |
| --- | --- |
| Backend | **ASP.NET Core Minimal API** on **.NET 10 (LTS)**, **single project** organized by folders |
| Data | **EF Core + PostgreSQL 18** via `Npgsql.EntityFrameworkCore.PostgreSQL` (migrations committed) |
| Frontend | **Angular 22**: zoneless, `OnPush`, **signals**, **Reactive Forms** |
| API docs | OpenAPI built in + **Swagger UI** via `Swashbuckle.AspNetCore.SwaggerUI` |
| IDE | **Visual Studio 2026 Community** (ASP.NET and web development workload) for both the API and Angular; `RestaurantErp.slnx` at the repo root |

### Locked decisions (and why)

- **Minimal APIs, not controllers**: Microsoft's recommendation for new projects, less ceremony. Concepts transfer to controllers.
- **One project, folders for organization**: ~5 endpoints do not justify Domain/Application/Infrastructure layers.
- **PostgreSQL, not SQLite** (*changed on November 3, 2026, by the owner's decision*): native `numeric` and `date` types, a real server to learn, and skills that carry over to data engineering. Installed natively on Windows, not in Docker. The app connects as the role `erp_app`, which owns the database `restaurante_pastor`. EF Core's default PascalCase names are kept (quote them in hand-written SQL). Full record: `docs/data-model.md` section 13.
- **`decimal` for money, stored as `numeric(18,2)`**: exact, so SQL may filter, sort, and sum `Amount`. The monthly closing still sums in C# (`MonthlyClosingCalculator`) by design, because a pure function is easier to review. (Before November 3, 2026, SQLite stored decimals as TEXT, and Amount math in SQL was banned.)
- **Enums stored as int in the DB, serialized as strings in JSON**: compact storage, readable API (`"CostOfGoodsSold"`, not `1`). Enum members get explicit numeric values on purpose. Use `JsonStringEnumConverter`.
- **Visual Studio only, not VS Code** (*changed on November 3, 2026, by the owner's decision*): the owner mainly reads, debugs, and reviews, and Visual Studio has the strongest .NET debugger and tooling. Accepted cost: its Angular support is weaker than VS Code's, so revisit in Stage 5 if it gets in the way. Project commands still run through the `dotnet` CLI (`dotnet ef`, not the Package Manager Console). Setup: `docs/setup-windows.md` section 3.
- **Swagger UI via Swashbuckle.AspNetCore.SwaggerUI**: since .NET 9 the template generates the OpenAPI document but no longer ships the UI.
- **Angular dev proxy instead of CORS**: in development the browser sees the front end and API as the same origin (`proxy.conf.json`). No CORS configuration for now.
- **Reactive Forms + signals**: Reactive Forms is the most common in industry; signals are effectively required because new Angular apps are zoneless with `OnPush` (data from HTTP must land in a signal or the view will not update).
- **Dates as `DateOnly`** (no time part); in TypeScript use local-date strings, never `toISOString()` for "today" (it uses UTC and can return tomorrow's date).
- **Refactor on duplication, not speculation**: extract only when the same code appears in a second place.

### Do NOT do now (over-engineering list)

Each item is legitimate later, not now. Unlock criterion: **the owner's family closed a full month using the system without going back to the spreadsheet.**

- Clean Architecture, multiple layers, multiple `.csproj` projects
- Repository pattern on top of EF Core (`DbContext` already is one)
- AutoMapper, MediatR, FluentValidation (a plain `if` is enough in v1)
- Authentication / login (single-user, runs at home)
- Docker, deployment, CI/CD (tooling is installed up front, but **used only after v1 is validated**)
- Angular Material, Tailwind, theming ("ugly but working" is the rule)
- Classification rules stored in the database, or AI classification
- Edit/delete of transactions (feel the need in real use first)
- iFood reconciliation, inventory, charts (v1.1+)
- Extra entity fields (`CreatedAt`, `Notes`, `Supplier`, `Currency`, soft delete, ...); see "Rejected fields" in `docs/data-model.md`

If the owner asks for one of these before the unlock criterion, remind them of the rule and ask whether they want to override it.

---

## 3. Language rule

**Everything in the repository is in English, using US conventions** (US spelling such as "color", "canceled", "organize"; US date style in prose, e.g. "October 19, 2026"; ISO `yyyy-MM-dd` in data).

This covers, without exception:
- identifiers (classes, methods, variables, enum members, DB tables/columns), namespaces, file and folder names;
- code comments, XML doc comments, TODOs;
- commit messages, branch names, PR titles/descriptions;
- documentation (README, `docs/*`, this file);
- EF Core migration names;
- JSON property names and values (API contract, enum string values);
- UI strings in code (labels, buttons, messages, validation errors).

The **conversation** with the owner may be in Portuguese. Code and repository artifacts are **always English**. If the owner pastes Portuguese identifiers or text (for example from the original guide), point it out and help translate it; do not copy it into the repo.

> The original build guide was written in Portuguese with Portuguese domain terms. The English names used in this repo (project, namespace, entities, enums, endpoints, routes) are defined in `docs/data-model.md`. One possible exception is classifier keyword data; see the open decisions in section 7.

---

## 4. Naming & code conventions

> **The full PT-to-EN naming map lives in [`docs/data-model.md`](docs/data-model.md).** Use those names exactly. If a name is missing there, ask the owner and add it to that file; do not invent names ad hoc.

### Key names (summary)

| Concept | Name |
| --- | --- |
| Project / root namespace | `RestaurantErp.Api` (in `api/`) |
| Entity / table / DbSet | `Transaction` / `Transactions` / `DbSet<Transaction> Transactions` |
| Enums | `TransactionType` (`Income = 1`, `Expense = 2`), `ExpenseCategory` (`CostOfGoodsSold = 1`, `FixedExpense = 2`, `VariableExpense = 3`) |
| Entity fields | `Id`, `Date`, `Amount`, `Description`, `Type`, `Category` |
| DbContext / connection string key | `AppDbContext` / `DefaultConnection` (value in user secrets, never in `appsettings*.json`) |
| PostgreSQL database / app login role | `restaurante_pastor` / `erp_app` |
| First migration | `InitialCreate` |
| Routes | `/api/transactions`, `/api/monthly-closings/{year}/{month}` |

> **Terminology: "Transaction" always means a financial transaction** (a row of income or expense). A *database* transaction is always called by its full name, `IDbContextTransaction` (or "DB transaction"). Do not use `Transaction` for anything else, and do not import `System.Transactions`.

### Language and spelling

- US English everywhere (see section 3): "behavior", "canceled", "color". This includes API error messages, UI text, and sample/test data.
- Possible exception, **open decision**: the `CategoryClassifier` keyword list is user data and must match the language the owner types descriptions in. Ask the owner before choosing.

### C# / .NET style

- `PascalCase`: namespaces, types (classes, records, structs, enums, interfaces), methods, properties, enum members, constants, **file names**.
- `camelCase`: local variables and parameters. `_camelCase`: private fields (only when a field is needed).
- Interfaces start with `I`; async methods end with `Async` (`ForMonthAsync`); generic type parameters start with `T`.
- **One public type per file**, file name equals the type name. Allowed exception: `Models/Dtos.cs` (small request records).
- **File-scoped namespaces** (`namespace X;`) mirroring folders. Nullable reference types and implicit usings stay on.
- Use collection expressions `[...]`, `record` for DTOs, and `static` classes for stateless logic. Run `dotnet format` before committing.
- Migration names: short, imperative, `PascalCase`, descriptive (`InitialCreate`, `AddSupplierToTransaction`). **Never edit a migration that has been applied**; add a new one.
- Follow Microsoft's [C# coding conventions](https://learn.microsoft.com/dotnet/csharp/fundamentals/coding-style/coding-conventions) and [identifier naming rules](https://learn.microsoft.com/dotnet/csharp/fundamentals/coding-style/identifier-names).

### Domain and data rules

- Money is `decimal`, **always positive**; `TransactionType` alone sets the direction (income vs expense).
- Enums have **explicit values starting at 1** (0 means "missing"), are stored as **int** in the database, and are **strings** in JSON (`JsonStringEnumConverter` with `allowIntegerValues: false`).
- `Amount` is `numeric(18,2)`: SQL may filter, sort, and sum it. The monthly closing sums in C# (`MonthlyClosingCalculator`) by design. **Validate 2 decimal places in the API**, because `numeric(18,2)` silently rounds a third one.
- `Category` applies to **expenses only**. `null` means income, or an expense that is "Uncategorized".
- Dates are `DateOnly`, ISO-8601 (`yyyy-MM-dd`). A month is the half-open range `[first day, first day of next month)`.
- Server-side formatting (CSV, logs) always uses `CultureInfo.InvariantCulture`. BRL formatting happens only in the UI (and CSV if the owner decides so).
- Single currency (BRL), no currency column. Documented assumption.
- Every model change needs a new migration. Commit `Migrations/`.
- Hand-written SQL quotes EF Core's PascalCase identifiers: `SELECT "Amount" FROM "Transactions"`.
- Run `dotnet run`, `dotnet ef`, and `dotnet user-secrets` from `api/` so the tools find the project and its user secrets.

### API

- Routes: `/api/<plural-kebab-case>`; query parameters in `camelCase` (`?year=2026&month=9`).
- JSON: `camelCase` properties, ISO dates, PascalCase enum strings.
- Validation with plain `if` statements returning `Results.BadRequest("<English sentence>.")`. No FluentValidation or ProblemDetails in v1.
- `201 Created` with a `Location` URL on create; `404 Not Found` for a missing id.
- DTOs are `record` types named `...Request` / `...Response`.

### Angular / TypeScript

- File and folder names are `kebab-case`, **without type suffixes** (Angular 20+ style): `transactions-api.ts`, `pages/new-transaction/new-transaction.ts`, class `NewTransaction`.
- `PascalCase` for classes/types/interfaces, `camelCase` for variables, functions, and signals; `UPPER_SNAKE_CASE` only for true constants. No `$` suffix on signals (that is for Observables).
- Standalone components, `inject()` for DI, template-facing members `protected`, **all data from HTTP stored in signals**.
- Today's date: a local-date helper (`todayIso()`), never `toISOString()`.
- Follow the official [style guide](https://angular.dev/style-guide). Component selectors use the `app-` prefix.

### Commit messages: Conventional Commits

- Format: `type(scope): imperative lowercase subject`, at most 72 characters, no trailing period.
- Types: `feat`, `fix`, `refactor`, `docs`, `chore`, `test` (also `build`, `ci`, `style`, `perf` if needed). Scopes: `api`, `web`, `docs`.
- At least one commit per finished stage. Suggested subjects:
  - Stage 1: `feat(api): add transaction model with PostgreSQL persistence`
  - Stage 2: `feat(api): add create and list-by-month transaction endpoints`
  - Stage 3: `feat(api): add keyword-based category classification and manual correction`
  - Stage 4: `feat(api): add monthly closing summary and CSV export`
  - Stage 5: `feat(web): add Angular UI for entry, monthly list, and closing`
- Spec: https://www.conventionalcommits.org/

---

## 5. Development environment: Windows

The owner develops on **Windows 11**. The original guide targeted Arch Linux; **translate, never copy, Linux/Arch instructions.**

- Default terminal: **Ubuntu (WSL) running zsh with Oh My Zsh (`agnoster` theme)** in Windows Terminal. It is the default profile and the default WSL distro. Shell setup lives in Ubuntu's `~/.zshrc`; apt and `sudo` are fine **inside Ubuntu only**.
- The repo and the project toolchain (.NET SDK, Node, `dotnet ef`, Git) stay on **Windows**. Run project commands from the **PowerShell 7** (`pwsh`) profile with PowerShell syntax (it supports `&&` and `;` for chaining), or from Ubuntu via `/mnt/c/...` only for non-toolchain chores. Do not install a second .NET/Node/PostgreSQL inside WSL without the owner's decision, so there is one database server (PostgreSQL 18 as a Windows service) and one set of tool versions.
- **Two shells, two syntaxes.**
  - **Commands Claude runs itself** go through the Claude Code app's shell: Windows PowerShell 5.1 or Git Bash. That is not the owner's PowerShell 7. There is no `&&` chaining in 5.1, and the owner's profile is not loaded.
  - **Commands given to the owner** use PowerShell 7 syntax.
- Windows installs: **winget** (`winget install --id <Id> -e`). Installs and other system changes are run by the owner (section 1, "Roles"). Never suggest `pacman`, `brew`, or `export` / `printf >>` / `source` for Windows-side setup.
- Paths: Windows style (`C:\dev\erp_r\api`, `%USERPROFILE%\.dotnet\tools`, `$env:USERPROFILE`). Use `\` in shell instructions; forward slashes are fine inside code, config, and URLs.
- Appending to a file: `Add-Content -Path .gitignore -Value '*.dump'` (not `printf >>`).
- Environment/PATH changes need a **new terminal** (or a restart of Visual Studio) to take effect. Visual Studio's integrated terminal must be set to PowerShell 7 (setup guide section 3.2); its default, Developer PowerShell, is Windows PowerShell 5.1.
- **Line endings**: Git for Windows with `core.autocrlf=true` plus a repo-level `.gitattributes` (`* text=auto`) keeps the repository LF-normalized. `LF will be replaced by CRLF` warnings are harmless. Do not "fix" them by mass-converting files.
- npm/Angular scripts need `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` if PowerShell blocks `npm.ps1`/`ng.ps1`.
- Keep the repo outside OneDrive-synced folders (e.g., `C:\dev\erp_r`).
- **Full tool installation guide: [`docs/setup-windows.md`](docs/setup-windows.md).** If a tool is missing or misbehaving, send the owner there first.

Quick Linux-to-Windows translations of the original guide:

| Guide (Arch/zsh) | Windows (PowerShell 7) |
| --- | --- |
| `sudo pacman -S dotnet-sdk aspnet-runtime` | `winget install --id Microsoft.DotNet.SDK.10 -e` |
| `export PATH=...:$HOME/.dotnet/tools` in `~/.zshrc` | Usually automatic; verify with `dotnet ef --version` (see setup guide if not found) |
| `printf '*.db\n' >> .gitignore` | Not needed with PostgreSQL (no database file in the repo). The syntax would be `Add-Content .gitignore '<pattern>'` |
| `sudo pacman -S nodejs-lts-krypton npm` | Node LTS via `fnm` (see setup guide) |
| `sudo pacman -S sqlitebrowser` | Not needed: PostgreSQL replaced SQLite. `winget install --id PostgreSQL.PostgreSQL.18 -e --interactive` installs the server, `psql`, and pgAdmin (setup guide section 6) |
| `cd .. && git add . && git commit ...` | Same in PowerShell 7 (Claude stages files explicitly instead; section 7) |

---

## 6. Repository layout (target)

```
erp_r/
├── CLAUDE.md                  # this file
├── README.md
├── RestaurantErp.slnx         # Visual Studio solution (Stage 1; committed)
├── .gitignore                 # dotnet new gitignore + pg_dump backups
├── .gitattributes             # line-ending rules
├── .editorconfig              # editor/style rules
├── docs/
│   ├── setup-windows.md       # tool installation guide (Windows)
│   └── data-model.md          # data model + PT-to-EN naming map
├── api/                       # project RestaurantErp.Api (single project, folders)
│   ├── Data/                  # AppDbContext.cs; TransactionQueries.cs (Stage 4)
│   ├── Models/                # Transaction, TransactionType, ExpenseCategory; Dtos.cs (Stage 2); MonthlyClosing (Stage 4)
│   ├── Services/              # CategoryClassifier (Stage 3); MonthlyClosingCalculator (Stage 4)
│   ├── Migrations/            # generated by EF Core, COMMITTED
│   ├── appsettings.json
│   ├── Program.cs
│   └── RestaurantErp.Api.csproj   # holds the UserSecretsId; the secret itself is outside the repo
└── web/                       # Angular 22 app (Stage 5)
```

The full tree with per-stage annotations and the final names are in `docs/data-model.md`.

---

## 7. Workflow rules

### Stages (do them in order; one stage = one gate)

A stage is finished only when its **Done when** passes. Do not skip, do not embellish.

| Stage | Name | Done when |
| --- | --- | --- |
| 0 | Prepare the environment | `dotnet --version` shows `10.x`, `dotnet ef --version` responds, PostgreSQL 18 runs with the `erp_app` role and `restaurante_pastor` database, and the rest of the "Verify everything" checklist in `docs/setup-windows.md` passes |
| 1 | Model the data | A transaction can be inserted into PostgreSQL and read back (EF Core migration `InitialCreate`); full checklist in `docs/data-model.md` |
| 2 | API basics | Create and list a month's transactions through Swagger UI, no front end |
| 3 | Classification | An expense is classified automatically by keyword rules, and the category can be corrected manually |
| 4 | Monthly closing + CSV | Request a month and receive the totals and a CSV file that opens correctly in a spreadsheet |
| 5 | Angular consuming the API | Everything works from the browser (record, list/correct, close/download) without touching the API by hand |

Per stage (section 1 has the details):

1. **Brief.** Claude presents the design brief. The owner decides the open questions and approves.
2. **Build.** Claude implements in small increments, each with a review guide.
3. **Review.** The owner reviews each increment, and Claude addresses the comments.
4. **Accept.** Claude runs the "Done when" checks and shows the evidence. The owner then tries the result as a user.
5. **Commit.** After the owner approves, Claude commits with a Conventional Commit. It pushes only when asked.

**Stage 0 is the owner's to run.** Installing tools changes the system, so Claude gives the commands and checks the results; it does not run installers.

### Git and database rules

- **Never commit database credentials.** The connection string with the `erp_app` password lives only in `dotnet user-secrets` (outside the repo). The owner types the password (with `dotnet user-secrets set` or Visual Studio's **Manage User Secrets**); **Claude never reads or prints it** (no `dotnet user-secrets list`, no opening `secrets.json`). Before each commit, check that no `appsettings*.json` contains a connection string.
- **Never commit backups.** `pg_dump` output contains real financial data (`*.dump` is ignored).
- **Commit the `Migrations/` folder.** Every model change requires a new migration.
- **Run `dotnet build` before `dotnet ef migrations add`** and read build errors first; a failing build is the most common cause of migration failures.
- **Keep EF Core package versions aligned**: every EF Core package on major `10`, and `Microsoft.EntityFrameworkCore.Design` equal to `dotnet ef --version`. `Npgsql.EntityFrameworkCore.PostgreSQL` has its own patch numbers (for example `10.0.3` next to `Design` `10.0.14`); only its major must match. Version mismatch is the #1 cause of strange migration errors.
- Commit at the end of each stage (and at sensible points inside it) using Conventional Commits.
- Commit only after the owner has reviewed and approved the change, or explicitly asks for a commit. Never push without being asked. Never commit secrets.
- Stage files explicitly. Never `git add .` while unrelated changes are present, such as the owner's own uncommitted edits.
- Remove temporary smoke-test code before committing.

### Common pitfalls (avoid them in generated code; point them out in review guides)

- `dotnet ef` not found: PATH / new terminal.
- Model changed but no migration: runtime `42703: column "..." does not exist` errors.
- Unquoted PascalCase names in hand-written SQL: `relation "transactions" does not exist`.
- Connection errors (wrong password, service stopped, database not owned by `erp_app`): `docs/setup-windows.md` section 12.
- Screen does not update in Angular: HTTP data stored outside a signal.
- 404 on `/api/...` from Angular: wrong proxy port, or dev server not restarted after editing `proxy.conf.json`.
- Node/Angular version errors: check the compatibility table at https://angular.dev/reference/versions.

### Open decisions (flag; do not decide silently; record the outcome in `docs/data-model.md`)

1. **Classifier keyword language**: keywords must match the language the owner types descriptions in (English vs Portuguese). Decide before Stage 3.
2. **CSV format**: US rules (comma separator, `.` decimal) vs the guide's pt-BR style (`;` separator, decimal comma) for spreadsheet apps in pt-BR locales. Decide before Stage 4.
3. **UI locale**: Angular default `en-US` (`R$1,234.56`) vs pt-BR number format (the guide's optional step 5.9). Decide before Stage 5.
4. **Automated tests**: with Claude generating the code, a small test project (for example xUnit) would give the owner extra review evidence. The classifier and the closing calculator are the obvious candidates. But "multiple `.csproj` projects" is on the "do NOT do now" list, so this needs the owner's explicit decision. The options are no automated tests in v1 (manual "Done when" checks plus review), or overriding the rule for a single test project. Decide before Stage 3.
5. **`CHECK ("Amount" > 0)` in the database**: now technically sound with PostgreSQL's `numeric`, but it changes the schema and duplicates the API rule. Decide in the Stage 1 design brief.

---

## 8. Key documentation (point the owner here)

- .NET / C#: https://learn.microsoft.com/dotnet/ and https://learn.microsoft.com/dotnet/csharp/
- ASP.NET Core Minimal APIs: https://learn.microsoft.com/aspnet/core/fundamentals/minimal-apis
- EF Core: https://learn.microsoft.com/ef/core/ (PostgreSQL provider, Npgsql: https://www.npgsql.org/efcore/)
- PostgreSQL 18: https://www.postgresql.org/docs/18/
- App secrets in development: https://learn.microsoft.com/aspnet/core/security/app-secrets
- Angular: https://angular.dev/overview (versions: https://angular.dev/reference/versions)
- Git / GitHub CLI: https://git-scm.com/doc and https://cli.github.com/manual/
- MDN (HTTP, HTML, JS): https://developer.mozilla.org/en-US/
