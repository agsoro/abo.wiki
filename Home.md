# Troubleshooting

Common issues, error codes, and debugging guides for ABO.

---

## Quick Reference

| Error | Cause | Solution |
|-------|-------|----------|
| Build fails | .NET SDK not installed or wrong version | Run `dotnet --version`; install .NET 9 SDK if needed |
| Wiki connection fails | Incorrect `environments.json` or missing token | Verify wiki configuration and API tokens |
| Tests failing | Missing dependencies | Run `dotnet restore` before `dotnet build` |
| Port already in use | Another process using the port | Change port in `appsettings.json` or stop conflicting service |
| Agent not responding | Session timeout or model configuration | Check `/api/status` for agent health |

---

## Installation Issues

### .NET SDK Not Found

**Symptom:** `dotnet: command not found`

**Solution:**
1. Verify .NET is installed: `dotnet --version`
2. If not installed, download from [dotnet.microsoft.com](https://dotnet.microsoft.com/download)
3. For Linux, use the Microsoft package feed:
   ```bash
   wget https://packages.microsoft.com/config/ubuntu/$(lsb_release -rs)/packages-microsoft-prod.deb
   sudo dpkg -i packages-microsoft-prod.deb
   sudo apt update
   sudo apt install dotnet-sdk-9.0
   ```

---

### Build Errors

**Symptom:** `dotnet build` fails with errors

**Solutions:**
1. Restore dependencies first:
   ```bash
   dotnet restore Abo.sln
   ```
2. Clean and rebuild:
   ```bash
   dotnet clean Abo.sln
   dotnet build Abo.sln
   ```
3. Verify solution file exists: `ls Abo.sln`

---

## Configuration Issues

### Environment Validation Failures

**Symptom:** `EnvironmentValidationService` logs warnings at startup

**Common causes:**
- Missing `environments.json` file
- Directory path doesn't exist
- Invalid JSON syntax

**Solution:**
1. Check `Abo.Pm/Data/Environments/environments.json` exists
2. Validate JSON syntax using a JSON linter
3. Ensure all referenced directories exist

---

### Secrets Not Loading

**Symptom:** Integration connections fail with authentication errors

**For local development:**
```bash
dotnet user-secrets set "Integrations:GitHub:Token" "your-token" --project Abo.Pm
dotnet user-secrets set "Integrations:Mattermost:BotToken" "your-token" --project Abo.Pm
```

**For production:** Use environment variables:
```bash
export Integrations__GitHub__Token="your-token"
export Integrations__Mattermost__BotToken="your-token"
```

---

## Runtime Issues

### Application Won't Start

**Checklist:**
1. ✅ Port 5000 is available (or configured correctly in `appsettings.json`)
2. ✅ `Data` directory exists at `Abo.Pm/Data`
3. ✅ `environments.json` is valid and complete

**Startup command:**
```bash
dotnet run --project Abo.Pm --verbosity detailed
```

---

### Agent Not Processing Issues

**Symptom:** Issues remain in `open` status, no agent activity

**Solutions:**
1. Verify `CronjobAutoStartService` is running (check logs)
2. Manually trigger processing via Mattermost: `@abo status`
3. Check agent health: `curl http://localhost:5000/api/status`

---

### Session Timeout

**Symptom:** "Session expired" or "Agent disconnected"

**Cause:** Active sessions timeout after 30 minutes of inactivity

**Solution:** Re-trigger the agent by sending a new command via Mattermost or Web UI

---

## Integration Issues

### Mattermost Connection Failed

**Symptom:** Bot not responding to messages

**Solutions:**
1. Verify `Integrations:Mattermost:BaseUrl` is correct
2. Check bot token hasn't expired
3. Ensure bot is added to the channel
4. Check Mattermost server is accessible

---

### GitHub API Rate Limiting

**Symptom:** `429 Too Many Requests` errors

**Solution:**
1. Use a GitHub Personal Access Token (increases rate limit)
2. Add token via user secrets or environment variable
3. Wait for rate limit reset (GitHub: 5000 requests/hour with token)

---

## Health Checks

### Verify System Status

```bash
# Application health
curl http://localhost:5000/api/health

# Expected response:
# {"status":"healthy","environment":"Development","timestamp":"..."}

# Agent status
curl http://localhost:5000/api/status
```

---

### View Logs

Logs are written to:
- Console (stdout during `dotnet run`)
- `Abo.Pm/Data/Logs/` (if file logging configured)

**LLM Traffic Log:**
```bash
curl http://localhost:5000/api/llm-traffic?limit=10
```

---

## Getting Help

If you encounter issues not covered here:

1. Check the [GitHub Issues](https://github.com/agsoro/abo/issues) for known bugs
2. Review the logs in `Abo.Pm/Data/Logs/` for detailed error messages
3. Search the [wiki](https://github.com/agsoro/abo/wiki) for related topics
4. Open a new issue with:
   - Steps to reproduce
   - Expected vs actual behavior
   - Environment details (.NET version, OS, configuration)

---

## Related Pages

| Category | Page |
|----------|------|
| 📋 Getting Started | [Quickstart](../quickstart), [Installation](1-Getting-Started/setup-linux) |
| ⚙️ Configuration | [appsettings](5-Configuration/configuration-appsettings), [Environments](5-Configuration/configuration-environments), [Secrets](5-Configuration/configuration-secrets) |
| 🏗️ Architecture | [Architecture Overview](2-Architecture/architecture-overview) |
| 💬 Integrations | [Mattermost](6-Services/services-integrations), [GitHub](6-Services/services-integrations) |

---

*Last updated: January 2025*
