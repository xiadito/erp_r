# What I already have:

This are my personal notes on the project :) 

	1. psql user -> erp_app - DB restaurante_pastor
	2. Every dependency installed

# Local development

PowerShell 7, in this order, starting at the repository root.

## 1. Database

Start PostgreSQL (accept the admin prompt):

```powershell
Start-Process pwsh -Verb RunAs -ArgumentList '-NoProfile -Command Start-Service -Name postgresql-x64-18'
```

Check that it is accepting connections:

```powershell
pg_isready -h localhost -p 5432
```

## 2. Code

Get the latest changes:

```powershell
git pull
```

## 3. API (available from Stage 1)

Go to the API folder:

```powershell
Set-Location api
```

Apply pending migrations to the database:

```powershell
dotnet ef database update
```

Build and run the API (`Ctrl+C` stops it). Swagger UI, from Stage 2, is at `/swagger` on the printed URL:

```powershell
dotnet run
```

## 4. Web (available from Stage 5)

In a second terminal, install dependencies and start Angular:

```powershell
Set-Location web
npm install
npm start
```

## Optional

Open a SQL prompt on the database (`\q` exits):

```powershell
psql -U erp_app -h localhost -d restaurante_pastor
```

Stop PostgreSQL when you finish:

```powershell
Start-Process pwsh -Verb RunAs -ArgumentList '-NoProfile -Command Stop-Service -Name postgresql-x64-18'
```
