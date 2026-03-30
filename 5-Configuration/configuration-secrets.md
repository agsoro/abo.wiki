# Configuration – Secrets & Integrations

ABO interacts with multiple internal and external systems (e.g., XpectoLive Backoffice, Mattermost, GitHub). To ensure security and follow .NET best practices, ABO uses the **.NET Core configuration pipeline** for secret management.

---

## Table of Contents

- [Where Are Secrets Stored?](#where-are-secrets-stored)
- [Global Integration Secrets](#global-integration-secrets)
- [Using APIs in Tools via Dependency Injection](#using-apis-in-tools-via-dependency-injection)

## Where Are Secrets Stored?

Secrets should **never** be stored in plain text in `appsettings.json` or checked into version control.

### 1. Local Development (User Secrets)

During development, use the [.NET Secret Manager](https://learn.microsoft.com/en-us/aspnet/core/security/app-secrets):

```bash
dotnet user-secrets set "Integrations:XpectoLive:ApiKey" "your-dev-api-key"
dotnet user-secrets set "Integrations:Mattermost:BotToken" "your-bot-token"
dotnet user-secrets set "Integrations:GitHub:Token" "your-github-pat"
```

### 2. Production / Deployment

- **Environment Variables**: Ideal for containerized deployments (Docker/Kubernetes). Use `__` as separator for nested keys, e.g., `Integrations__GitHub__Token`.
- **Azure Key Vault / AWS Secrets Manager**: For enterprise environments, integrate directly into the `IConfiguration` builder at startup.

---

## Global Integration Secrets

```json
{
  "Integrations": {
    "XpectoLive": {
      "BaseUrl": "https://backoffice.xpectolive.com/api",
      "ApiKey": "SECRET_IN_VAULT_OR_ENV"
    },
    "Mattermost": {
      "BaseUrl": "https://work.xpecto.com/chat",
      "BotToken": "SECRET_IN_VAULT_OR_ENV"
    },
    "GitHub": {
      "Token": "SECRET_IN_VAULT_OR_ENV",
      "UserAgent": "Abo-Agent"
    }
  }
}
```

### All Integration Keys

| Key | Description |
|---|---|
| `Integrations:XpectoLive:BaseUrl` | Base URL of the XpectoLive Backoffice REST API |
| `Integrations:XpectoLive:ApiKey` | API key for XpectoLive (**Secret!**) |
| `Integrations:Mattermost:BaseUrl` | Base URL of the Mattermost instance |
| `Integrations:Mattermost:BotToken` | Bot token for the Mattermost bot (**Secret!**) |
| `Integrations:GitHub:Token` | Personal Access Token for GitHub API (**Secret!**) |
| `Integrations:GitHub:UserAgent` | User-Agent string required by GitHub API |

---

## Using APIs in Tools via Dependency Injection

When creating a custom tool, use **Dependency Injection (DI)** to receive typed settings or pre-configured `HttpClient` instances:

```csharp
public class GetXpectoLiveTickets : IAboTool
{
    private readonly HttpClient _httpClient;

    public GetXpectoLiveTickets(IHttpClientFactory httpClientFactory)
    {
        _httpClient = httpClientFactory.CreateClient("XpectoLiveClient");
    }

    public async Task<string> ExecuteAsync(string argumentsJson)
    {
        // ... REST call to XpectoLive APIs ...
    }
}
```

Named `HttpClient` instances (e.g., `"XpectoLiveClient"`, `"MattermostClient"`) are pre-configured with `BaseUrl` and authentication headers in `Program.cs`.

---

*See also: [appsettings Configuration](./configuration-appsettings) | [Environments Configuration](./configuration-environments) | [Services – Integrations](../6-Services/services-integrations)*

---

| Property | Value |
|---|---|
| Last Updated | 2025-01-27 |
| Audience | Developers |
| Maintained By | Architecture Team |
