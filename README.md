# GameStore API

ASP.NET Core Web API project following the GameStore tutorial.

## Prerequisites

Install the following:

- .NET SDK: https://dotnet.microsoft.com/download
- Visual Studio Code
- C# Extension for VS Code
- Entity Framework Core CLI

---

# Helpful Resources

## Main Tutorial

- https://www.youtube.com/watch?v=YbRe4iIVYJk

## Solution Explorer Alternatives for VS Code

- https://www.youtube.com/watch?v=9Gcik8XO-R0

---

# Creating a New Project

Open the Command Palette:

```text
Ctrl + Shift + P
```

Select:

```text
.NET > New Project
```

Follow the prompts to create your ASP.NET Core project.

---

# Project Structure

```text
GameStore/
│
├── GameStore.Api/
│   ├── Controllers/
│   ├── Data/
│   ├── Models/
│   └── Program.cs
│
└── README.md
```

---

# Building the Project

Navigate to the API project directory:

```powershell
cd .\GameStore.Api\
```

Build the application:

```powershell
dotnet build
```

---

# Running the Project

Run the application:

```powershell
dotnet run
```

The API will start and display the local URL in the console.

---

# Debugging in VS Code

From the VS Code Command Palette:

```text
More
└── Debug
    └── C#
        └── Launch Project (HTTP)
```

---

# NuGet Packages

Packages can be found at:

https://www.nuget.org/

## SQLite Provider

```powershell
dotnet add package Microsoft.EntityFrameworkCore.Sqlite --version 11.0.0
```

## Entity Framework Design Tools

```powershell
dotnet add package Microsoft.EntityFrameworkCore.Design --version 11.0.0
```

## EF Core CLI Tool

Install globally:

```powershell
dotnet tool install --global dotnet-ef
```

Verify installation:

```powershell
dotnet ef
```

---

# Database Migrations

## Create Initial Migration

From the `GameStore.Api` directory:

```powershell
dotnet ef migrations add InitialCreate --output-dir .\Data\Migrations
```

This generates migration files inside:

```text
Data/
└── Migrations/
```

## Update Database

Apply migrations to create or update the database:

```powershell
dotnet ef database update
```

---

# Environment Variables

Configure the production database connection string.

## PowerShell

```powershell
$env:ConnectionStrings__GameStore="Data Source=Production.db"
```

## Verify

```powershell
echo $env:ConnectionStrings__GameStore
```

Expected output:

```text
Data Source=Production.db
```

---

# Common Development Workflow

## 1. Pull Latest Changes

```bash
git pull
```

## 2. Build

```bash
dotnet build
```

## 3. Create Migration (If Model Changes)

```bash
dotnet ef migrations add MigrationName --output-dir .\Data\Migrations
```

## 4. Update Database

```bash
dotnet ef database update
```

## 5. Run Application

```bash
dotnet run
```

---

# Useful Commands

| Command | Purpose |
|----------|----------|
| `dotnet build` | Compile the project |
| `dotnet run` | Build and run the project |
| `dotnet clean` | Remove build artifacts |
| `dotnet restore` | Restore NuGet packages |
| `dotnet ef migrations add NAME` | Create a migration |
| `dotnet ef database update` | Apply migrations |
| `dotnet ef migrations remove` | Remove the latest migration |

---

# Notes

- Use **Entity Framework Core** with **SQLite** during development.
- Store connection strings in environment variables rather than hard-coding them.
- Keep migration files under `Data/Migrations`.
- Run migrations whenever entity models change.
- Build the project before committing code to ensure it compiles successfully.
