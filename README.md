# Bruno Salles Pereira

**Solutions Architect** — .NET & Azure, cloud modernization and AI systems. C#, ASP.NET Core, SQL Server, Bicep.

Boca Raton, FL · open to remote (US) · [LinkedIn](https://www.linkedin.com/in/brunosallespereira) · [brunosallesdev@gmail.com](mailto:brunosallesdev@gmail.com)

Nearly twenty years shipping, rescuing and modernising .NET systems: an undocumented legacy CRM turned into a technical reference the team could actually work from, SQL Server queries made six times faster by reading execution plans instead of guessing, a SharePoint estate moved to Azure Blob Storage, CI/CD pipelines people stopped dreading. The part I find most interesting today is giving LLMs safe, typed access to real systems — MCP servers, tool calling and retrieval.

## Featured work

Three repositories, each written to be reviewed rather than skimmed.

| Repository | What it shows | Stack |
|---|---|---|
| **[dotnet-azure-reference](https://github.com/bsallesp/dotnet-azure-reference)** | A .NET 10 service taken end to end: minimal API with ProblemDetails, EF Core migrations, unit and Testcontainers integration tests, Bicep infrastructure, and a GitHub Actions deploy using OIDC — no client secret anywhere. | .NET 10 · SQL Server · Bicep · Actions |
| **[mcp-server-dotnet](https://github.com/bsallesp/mcp-server-dotnet)** | A Model Context Protocol server in C#, with three typed tools and a SQL guard that accepts one read-only SELECT at a time, 50 rows maximum, and rejects writes, comments and multi-statement input. Ships with a protocol smoke test you can run. | C# · MCP · SQLite |
| **[azure-bicep-modules](https://github.com/bsallesp/azure-bicep-modules)** | Parameterised Bicep modules for App Service, Functions, Service Bus, Key Vault and Azure SQL, each with an optional private endpoint, built and linted in CI. | Bicep · Azure |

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
