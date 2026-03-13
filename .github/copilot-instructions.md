# KingsSpec Copilot Instructions

## Architecture Overview

This is a **.NET 10 + .NET Aspire 13** solution with four projects:

| Project | Role |
|---|---|
| `KingsSpec.AppHost` | Aspire orchestrator — defines all resources and wiring |
| `KingsSpec.ApiService` | Minimal API backend |
| `KingsSpec.Web` | Blazor Server (Interactive Server Components) frontend |
| `KingsSpec.ServiceDefaults` | Shared Aspire defaults (OTel, health checks, service discovery, resilience) |

**Data flow**: `KingsSpec.Web` → (service discovery `https+http://apiservice`) → `KingsSpec.ApiService`. Redis is wired in `AppHost.cs` and consumed by the Web frontend as output cache.

## Running the Application

```bash
aspire run
```

Run from the repo root or `KingsSpec.AppHost/`. Always start here before making changes to confirm the baseline state. Restart is only required after editing `AppHost.cs`.

## Key Patterns

### Adding a new API endpoint
Add a `app.MapGet/Post/...` call in `KingsSpec.ApiService/Program.cs` (minimal API). The `/health` and `/alive` endpoints come from `app.MapDefaultEndpoints()` — do not remove it.

### Adding a new Blazor page
Create a `.razor` file under `KingsSpec.Web/Components/Pages/`. Follow the existing pattern:
- `@page "/route"` directive
- `@attribute [StreamRendering(true)]` for async data loads
- `@attribute [OutputCache(Duration = N)]` if caching is desired
- Inject typed HTTP clients (e.g. `@inject WeatherApiClient WeatherApi`)

### Adding a new HTTP client for API calls
Register in `KingsSpec.Web/Program.cs` using `builder.Services.AddHttpClient<TClient>`. Use `https+http://apiservice` as the base address to leverage Aspire service discovery.

### ServiceDefaults
Every service (`ApiService`, `Web`) must call `builder.AddServiceDefaults()` in `Program.cs`. This wires OpenTelemetry, health checks, service discovery, and standard HTTP resilience.

### Adding a new Aspire resource
1. Use the Aspire MCP tool **list integrations** to find the correct package version aligned with `Aspire.AppHost.Sdk` (currently `13.1.2`).
2. Use **get integration docs** for setup guidance.
3. Edit `KingsSpec.AppHost/AppHost.cs` to register the resource and wire references.

## OpenSpec Workflow

Skills in `.github/skills/` define an artifact-driven change workflow via the `openspec` CLI. Config lives in `openspec/config.yaml`.

- `openspec new change "<name>"` — scaffold a new change
- `openspec status --change "<name>"` — view artifact progress
- `openspec run` / `aspire run` — run the app during development

## MCP Servers (`.vscode/mcp.json`)

Two MCP servers are pre-configured:
- **aspire** (`aspire mcp start`) — inspect resources, logs, traces, and telemetry
- **playwright** — browser automation for functional testing of running endpoints

Use Aspire MCP diagnostic tools before code changes: **list structured logs**, **list console logs**, **list traces**.

## Conventions

- Nullable reference types and implicit usings are enabled across all projects.
- Global Blazor imports are in `KingsSpec.Web/Components/_Imports.razor`.
- Redis output caching integration: `Aspire.StackExchange.Redis.OutputCaching` (Web), provisioned as `"cache"` in AppHost.
- No test projects exist yet — new tests should follow xUnit conventions.
