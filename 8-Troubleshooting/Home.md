# Troubleshooting

Common issues, error codes, and debugging guides for ABO.

---

## Table of Contents

- [Common Issues](#common-issues)
- [Error Codes](#error-codes)
- [Debugging Guides](#debugging-guides)
- [Getting Help](#getting-help)

## Common Issues

### Application Won't Start

| Symptom | Possible Cause | Solution |
|---------|----------------|----------|
| `dotnet run` fails with "no executable found" | .NET SDK not installed or not in PATH | Install .NET 9+ SDK and verify with `dotnet --version` |
| Build errors about missing dependencies | NuGet packages not restored | Run `dotnet restore Abo.sln` before building |
| "Data directory not found" error | Missing `Data` folder | Create `Abo.Pm/Data` directory and configure `environments.json` |

### Configuration Issues

| Symptom | Possible Cause | Solution |
|---------|----------------|----------|
| Wiki connection fails | Invalid wiki configuration or API token | Check `environments.json` settings and verify API tokens in secrets |
| Issue tracker connection fails | GitHub token missing or invalid | Ensure `Integrations:GitHub:Token` is set correctly |
| "Environment validation failed" | Directory path doesn't exist | Verify the `Dir` path in `environments.json` exists and is accessible |

### Runtime Issues

| Symptom | Possible Cause | Solution |
|---------|----------------|----------|
| Agent not responding | LLM endpoint unreachable | Check `Config:ApiEndpoint` and network connectivity |
| "Loop limit exceeded" | Agent stuck in conversation | Review LLM traffic logs; consider adjusting model or system prompt |
| Mattermost bot not responding | WebSocket connection failed | Verify `Integrations:Mattermost:BaseUrl` and `BotToken` |

---

## Error Codes

### Application Errors

| Error Code | Description | Resolution |
|------------|-------------|------------|
| `ENV_001` | Environment directory not found | Create the directory specified in `environments.json` |
| `ENV_002` | Invalid environment configuration | Check JSON syntax in `environments.json` |
| `AUTH_001` | Authentication failed | Verify API tokens and credentials |
| `CONN_001` | Connection timeout | Check network connectivity and endpoint URLs |

### Agent Errors

| Error Code | Description | Resolution |
|------------|-------------|------------|
| `AGENT_001` | Model not found | Verify `Config:ModelName` matches available models |
| `AGENT_002` | Tool execution failed | Check tool permissions and input parameters |
| `AGENT_003` | Loop limit exceeded | Review conversation; consider simplifying task |

---

## Debugging Guides

### Enable Debug Logging

1. Set log level to Debug in `appsettings.json`:
```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Debug"
    }
  }
}
```

2. Review logs in console output or log files.

### Analyze LLM Traffic

ABO logs all LLM requests and responses to `Data/llm_traffic.jsonl`. Use the API endpoint:

```
GET /api/llm-traffic?limit=10
```

This returns the 10 most recent LLM interactions for debugging.

### Check Session State

View active sessions and their status:

```
GET /api/sessions
```

### Verify Connector Health

Test wiki and issue tracker connections:

```
GET /api/status
```

---

## Getting Help

If you encounter issues not covered here:

1. **Check the logs** — Review application logs in `/Abo.Pm/Data/Logs/` for detailed error messages
2. **Search existing issues** — Check [GitHub Issues](https://github.com/agsoro/abo/issues) for known bugs and solutions
3. **Review the wiki** — Search the [wiki](https://github.com/agsoro/abo/wiki) for related topics
4. **Open a new issue** — Include:
   - Steps to reproduce
   - Expected vs actual behavior
   - Environment details (OS, .NET version, ABO version)
   - Relevant log excerpts

### Community Resources

- **GitHub Discussions** — Ask questions and share solutions
- **Mattermost Community** — Real-time chat support (if configured)

---

*See also: [Architecture Overview](../2-Architecture/architecture-overview) | [Configuration – appsettings](../5-Configuration/configuration-appsettings)*

---

| Property | Value |
|---|---|
| Last Updated | 2025-01-27 |
| Audience | All |
| Maintained By | Documentation Team |