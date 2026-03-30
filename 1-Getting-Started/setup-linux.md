# Running ABO on Linux (Ubuntu / Debian)

This guide covers how to install, configure, and run ABO on Ubuntu or Debian Linux, including setting up `pyenv` for multi-version Python management without requiring `sudo`.

---

## Table of Contents

- [Prerequisites](#prerequisites)
- [Clone ABO](#clone-abo)
- [Install pyenv (No Sudo Required)](#install-pyenv-no-sudo-required)
- [Install a Python Version via pyenv](#install-a-python-version-via-pyenv)
- [Set Python Version per Repository](#set-python-version-per-repository)
- [Configure `environments.json` for Linux](#configure-environmentsjson-for-linux)
- [Configure Secrets](#configure-secrets)
- [Build and Run ABO](#build-and-run-abo)
- [OS-Aware Python Execution](#os-aware-python-execution)
- [Troubleshooting](#troubleshooting)
- [See also](#see-also)

## Prerequisites

| Requirement | Version | Install Command |
|---|---|---|
| Ubuntu / Debian | 20.04 LTS+ / Debian 11+ | — |
| .NET SDK | 9.0+ | See below |
| Git | 2.x+ | `sudo apt install git` |
| `curl` / `bash` | — | Pre-installed |
| `python3` | 3.8+ (system) | `sudo apt install python3 python3-pip` |

### Install .NET 9 SDK

```bash
# Install via Microsoft package feed
wget https://packages.microsoft.com/config/ubuntu/$(lsb_release -rs)/packages-microsoft-prod.deb -O packages-microsoft-prod.deb
sudo dpkg -i packages-microsoft-prod.deb
sudo apt update
sudo apt install dotnet-sdk-9.0
```

Verify: `dotnet --version` should output `9.x.x`.

---

## Clone ABO

```bash
git clone https://github.com/agsoro/abo.git ~/repos/abo
cd ~/repos/abo
```

---

## Install pyenv (No Sudo Required)

`pyenv` allows per-user installation and management of multiple Python versions. It installs entirely in your home directory (`~/.pyenv`).

### 1. Install Dependencies (requires sudo once)

```bash
sudo apt install -y make build-essential libssl-dev zlib1g-dev \
  libbz2-dev libreadline-dev libsqlite3-dev wget curl llvm \
  libncursesw5-dev xz-utils tk-dev libxml2-dev libxmlsec1-dev \
  libffi-dev liblzma-dev
```

> These are build dependencies for compiling Python versions. This is the only step requiring `sudo`.

### 2. Install pyenv

```bash
curl https://pyenv.run | bash
```

This installs `pyenv` to `~/.pyenv`.

### 3. Configure Shell (bash example)

Add to `~/.bashrc` (or `~/.zshrc` for Zsh):

```bash
export PYENV_ROOT="$HOME/.pyenv"
export PATH="$PYENV_ROOT/bin:$PATH"
eval "$(pyenv init -)"
eval "$(pyenv virtualenv-init -)"
```

Apply immediately:

```bash
source ~/.bashrc
```

### 4. Verify Installation

```bash
pyenv --version
# pyenv 2.x.x
```

---

## Install a Python Version via pyenv

```bash
# List available versions
pyenv install --list | grep " 3\."

# Install Python 3.11.9 (example)
pyenv install 3.11.9

# Set as global default
pyenv global 3.11.9

# Verify
python3 --version
# Python 3.11.9
```

---

## Set Python Version per Repository

In a target repo directory, create a `.python-version` file:

```bash
cd ~/repos/my-project
pyenv local 3.11.9
# Creates .python-version file — pyenv auto-selects 3.11.9 in this dir
```

ABO agents can use the `shell` tool to perform these steps:

```
shell("pyenv", "install 3.11.9")
shell("pyenv", "local 3.11.9")
shell("pyenv", "versions")
```

---

## Configure `environments.json` for Linux

Located at `Abo.Pm/Data/Environments/environments.json`.

**Key differences from Windows configuration:**
- `"Os"`: `"linux"` (not `"win"`)
- `"Dir"`: POSIX path with forward slashes (e.g., `/home/user/repos/abo`)
- No drive letters, no backslashes

### Example Linux Entry

```json
{
    "Name": "abo",
    "Type": "local",
    "Os": "linux",
    "Dir": "/home/user/repos/abo",
    "IssueTracker": {
        "Type": "github",
        "Owner": "agsoro",
        "Repository": "abo",
        "ProjectTitles": {
            "planned": "planned",
            "requested": "requested",
            "release-current": "release 1.1",
            "release-next": "release 1.2"
        }
    },
    "Wiki": {
        "Type": "github",
        "RootPath": "agsoro/abo"
    }
}
```

Replace `/home/user/repos/abo` with the actual absolute path to your cloned ABO repository.

---

## Configure Secrets

Secrets are configured in `appsettings.secrets.json` (not committed to source control). See [Secrets Configuration](../5-Configuration/configuration-secrets) for details.

---

## Build and Run ABO

```bash
cd ~/repos/abo

# Build the solution
dotnet build Abo.sln

# Run the ABO PM service
cd Abo.Pm
dotnet run
```

ABO is a .NET 9 application and runs natively on Linux without any OS-specific adjustments (all .NET APIs used are cross-platform).

---

## OS-Aware Python Execution

When `Os` is set to `"linux"` in `environments.json`, ABO automatically uses `python3` as the Python executable (not `python`). This matches the standard Debian/Ubuntu binary.

| `Os` value | Python executable used |
|---|---|
| `win` | `python` |
| `linux` | `python3` |
| `mac` | `python3` |

This is handled transparently by `LocalWorkspaceConnector.RunPythonAsync()` — no agent-level changes are needed.

---

## Troubleshooting

### `python3: command not found`
Install via `sudo apt install python3` or ensure pyenv shims are in `PATH` (see pyenv setup above).

### `dotnet: command not found`
Verify .NET 9 SDK installation: `which dotnet`. Re-run the .NET install steps.

### `pyenv: command not found`
Ensure `~/.pyenv/bin` is in `PATH` and you've run `source ~/.bashrc` after editing the config.

### Permission errors on `Dir`
Ensure the directory is owned by your user: `ls -la ~/repos/abo`. ABO never requires `sudo` for runtime operations.

---

*See also: [Configuration – Environments](../5-Configuration/configuration-environments) | [Secrets Configuration](../5-Configuration/configuration-secrets) | [Tools – Connector](../4-Tools/tools-connector)*

---

| Property | Value |
|---|---|
| Last Updated | 2025-01-27 |
| Audience | End Users |
| Maintained By | Documentation Team |