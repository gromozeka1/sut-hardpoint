---
name: dotnet-sut
description: Build and test the four-project HardPoint system under test.
---

# .NET SUT Workflow

- Restore and build: `dotnet build HardPoint.slnx`
- Run tests: `dotnet test HardPoint.slnx`
- API coverage: `dotnet test ProductAPI.Tests/ProductAPI.Tests.csproj -p:CollectCoverage=true`
- Web coverage: `dotnet test WebApp.Tests/WebApp.Tests.csproj -p:CollectCoverage=true`
- Validate Compose: `docker compose config --quiet`

Keep API and WebApp layer boundaries intact and preserve the documented ProductType contract.
