# HardPoint

HardPoint is a three-repository .NET 10 ecosystem for a PC-hardware product-management application:

| Repository | Purpose |
|---|---|
| [sut-hardpoint](https://github.com/gromozeka1/sut-hardpoint) | The application **system under test** (SUT), its unit/integration tests, containers, and CI |
| [hardpoint-tests](https://github.com/gromozeka1/hardpoint-tests) | End-to-end BDD tests that drive the published SUT images over HTTP and a browser |
| [playwright-dotnet-mstest-reqnroll](https://github.com/gromozeka1/playwright-dotnet-mstest-reqnroll) | The reusable `HardPoint.Testing` framework used by the test suite |

## SUT architecture

The SUT contains four projects in `HardPoint.slnx`:

```text
Browser
  |
  v
WebApp (ASP.NET Core MVC, localhost:5168)
  | ProductApiClient over HTTP
  v
ProductAPI (ASP.NET Core Web API, localhost:5044)
  | EF Core
  v
SQLite
```

- `WebApp/` provides product list, search/filter, create, edit, details, and delete pages.
- `ProductAPI/` owns the `api/products` contract, EF Core model, migrations, seed data, and OpenAPI output.
- `ProductAPI.Tests/` and `WebApp.Tests/` cover the API, MVC layer, and real HTTP/Razor pipeline.
- `WebApp` has **no database access** and no compile-time reference to `ProductAPI`; the typed `ProductApiClient` is the only HTTP client for the API.

Docker Compose runs the services on host ports `5168` and `5044`; internally, both listen on port `8080`. Product data is persisted in the `productapi-data` volume.

See the repository [README](../README.md) for detailed commands and API behavior, and [ARCHITECTURE](../ARCHITECTURE.md) for boundaries and design details.

## Build, test, and run

Run commands from the repository root with the .NET 10 SDK pinned by `global.json`.

```sh
# Build
dotnet build HardPoint.slnx

# Test
dotnet test HardPoint.slnx

# Coverage gates (70% line coverage)
dotnet test ProductAPI.Tests/ProductAPI.Tests.csproj -p:CollectCoverage=true
dotnet test WebApp.Tests/WebApp.Tests.csproj -p:CollectCoverage=true

# Run the containerized stack
docker compose up --build -d
docker compose down

# Run without Docker (use separate terminals)
dotnet run --project ProductAPI
dotnet run --project WebApp
```

The WebApp is available at `http://localhost:5168`; the API and its health probe are available at `http://localhost:5044`. Use `docker compose down -v` to also delete the SQLite volume and recreate seed data on the next start.
