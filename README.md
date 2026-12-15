# Bruno Salles Pereira

**Solutions Architect** — .NET & Azure, cloud modernization and AI systems. C#, ASP.NET Core, SQL Server, Bicep.

Boca Raton, FL · open to remote (US) · [LinkedIn](https://www.linkedin.com/in/brunosallespereira) · [brunosallesdev@gmail.com](mailto:brunosallesdev@gmail.com)

Nearly twenty years shipping, rescuing and modernising .NET systems: an undocumented legacy CRM turned into a technical reference the team could actually work from, SQL Server queries made six times faster by reading execution plans instead of guessing, a SharePoint estate moved to Azure Blob Storage, CI/CD pipelines people stopped dreading. The part I find most interesting today is giving LLMs safe, typed access to real systems — MCP servers, tool calling and retrieval.

## Featured work

One throughline across three repositories: build a .NET service, provision its Azure platform, and expose business data to an AI client through a narrow, reviewable interface. GitHub Actions are currently disabled in these repositories; workflow files remain examples, and each README documents local validation.

| Repository | What it shows | Stack |
|---|---|---|
| **[dotnet-azure-reference](https://github.com/bsallesp/dotnet-azure-reference)** | A .NET 10 service with minimal APIs, ProblemDetails, EF Core migrations, SQL Server integration tests and Bicep infrastructure. Includes build/test and OIDC deployment workflow examples; Actions are paused. | .NET 10 · SQL Server · Bicep |
| **[mcp-server-dotnet](https://github.com/bsallesp/mcp-server-dotnet)** | A C# MCP server with three typed tools, a demo SQL guard, and a runnable stdio smoke test. The README distinguishes input filtering from database-enforced read-only permissions and documents production hardening steps. | C# · MCP · SQLite |
| **[azure-bicep-modules](https://github.com/bsallesp/azure-bicep-modules)** | Parameterized modules for App Service, Functions, Service Bus, Key Vault and Azure SQL, with optional private endpoints and local build/lint instructions. | Bicep · Azure |

[Follow the four-minute portfolio walkthrough](PORTFOLIO_WALKTHROUGH.md) for a guided tour of the design decisions, tests, and production boundaries across the three samples.

## What I work with

- **Backend** — C#, ASP.NET Core, minimal APIs, EF Core, Blazor, background workers
- **Data** — SQL Server tuning through execution plans, Azure SQL, schema migrations
- **Cloud** — Azure Functions, Service Bus, API Management, Blob Storage, Key Vault, Entra ID, Application Insights, Bicep
- **Delivery** — Azure DevOps, GitHub Actions, Docker, OpenTelemetry, Serilog
- **AI** — Claude Code, MCP tool use, RAG with Azure AI Search, prompt orchestration

## How I work

- Integration tests against a real database, not a mock of one. Unit tests where they pay for themselves.
- Infrastructure as code, and deploys that do not depend on a stored secret — federated credentials over client secrets.
- Observability from the first commit: structured logs, traces and health checks.

## Results I can point to

- **6x faster** reporting queries after reading execution plans instead of guessing
- **40% shorter** deploy time on Azure DevOps pipelines
- **7,000+ documents** migrated from SharePoint to Azure Blob Storage
- An undocumented legacy CRM mapped into a technical reference the team could work from

## Currently

Finishing a Computer Science degree at Palm Beach State College while building the MCP work above in the open. Certified **AZ-900** (Azure Fundamentals).

<sub>Open to Solutions Architect and Cloud Application Architect roles, remote in the US.</sub>
