# AGENTS.md

<One sentence: what this API does.> ASP.NET Core Web API on .NET 8, Entity Framework Core, xUnit.

## Commands
- Restore and build: `dotnet build`
- Run: `dotnet run --project src/<Api>`
- Tests (all): `dotnet test`
- Tests (one): `dotnet test --filter "FullyQualifiedName~<TestName>"`
- Format check: `dotnet format --verify-no-changes`
- New migration: `dotnet ef migrations add <Name> --project src/<Infrastructure> --startup-project src/<Api>`; apply: `dotnet ef database update --project src/<Infrastructure> --startup-project src/<Api>`

## Project map
- `src/<Api>/`: controllers or minimal-API endpoints, DTOs, `Program.cs`. No business logic.
- `src/<Application>/`: use cases, validators, interfaces.
- `src/<Domain>/`: entities and rules, no framework references.
- `src/<Infrastructure>/`: EF Core `DbContext`, migrations, external clients.
- `tests/`: one test project per layer.

## Conventions
- Dependencies point inward: Api to Application to Domain; Infrastructure implements Application interfaces.
- Nullable reference types are on; fix the warning, do not suppress it.
- Endpoints take and return DTOs, never EF entities. Validate input (FluentValidation or data annotations) before use.
- `async` all the way down, with `CancellationToken` passed through; no `.Result` or `.Wait()`.
- Configuration through `IOptions<T>`; secrets come from environment or the secret store, never `appsettings.json`.

## Boundaries
- Always: run `dotnet build`, `dotnet test` and the format check before saying a task is done; schema changes ship with a migration and a test.
- Ask first: new NuGet packages, changes to authentication or authorization, destructive migrations.
- Never: commit secrets or connection strings, edit an applied migration (add a new one), catch `Exception` just to hide it.

## Done means
Build, tests and format check pass, the migration applies on an empty database, and the PR says what changed and how it was verified.
