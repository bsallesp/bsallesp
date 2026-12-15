# Portfolio walkthrough

A four-minute guided tour of three independent samples. They demonstrate related skills; they are not presented as one deployed product.

## 0:00–0:30 — Set the context

> I build and modernize .NET systems on Azure. These samples show how I think across the application, infrastructure, and AI integration layers. I will focus on the decisions and the validation, not a long code tour.

Open the [profile README](README.md) and point to the three featured repositories.

## 0:30–1:30 — Application and data boundary

Open [dotnet-azure-reference](https://github.com/bsallesp/dotnet-azure-reference). Show the minimal API, validation/ProblemDetails path, EF Core persistence, and the unit/integration test split.

Explain one important choice: integration tests use SQL Server through Testcontainers so the persistence behavior is exercised against the real database engine. The local integration suite requires Docker; if Docker is unavailable, say so and show the test code rather than implying those tests ran.

## 1:30–2:30 — Repeatable Azure infrastructure

Open [azure-bicep-modules](https://github.com/bsallesp/azure-bicep-modules). Show one module and its optional private-endpoint path, then the local build/lint commands. The examples validate without an Azure subscription; a real deployment or `what-if` needs an authenticated Azure environment.

Describe the module repository as reusable infrastructure examples. Do not imply that every module is wired into the .NET sample.

## 2:30–3:30 — AI tool boundary

Open [mcp-server-dotnet](https://github.com/bsallesp/mcp-server-dotnet). Show the typed tools and the stdio protocol test. Explain that the SQL guard is a demo input filter, not a security boundary: the sample database connection is writable. For production, enforce read-only access in the database and scope access to approved views and tenants.

## 3:30–4:00 — Close with a concrete offer

> A practical first engagement could be a short modernization or AI integration assessment: map one existing workflow, identify data/security boundaries, and deliver a tested proof of concept with an architecture and rollout plan.

Invite the viewer to bring one slow, fragile, or hard-to-integrate workflow. Do not promise production readiness from these samples alone.

## Before recording

- Run `dotnet test` in the .NET and MCP repositories and state which tests actually ran.
- Run the Bicep build/lint commands and note any warnings.
- Keep GitHub Actions disabled unless there is a specific reason to enable them.
- Avoid recording secrets, personal data, or paid Azure resources.
- Keep the walkthrough under four minutes; show one representative file per repository.
