# GodwinMix Setup and Environment Configuration

## 1. Overview

This document describes the initial setup and environment exploration performed to work with GodwinMix on Windows.

The objective was to access GodwinMix through its command-line interface and prepare it for MCP integration with OpenCode.

## 2. Environment

The following environment was used:

| Component | Environment |
|---|---|
| Operating System | Windows |
| Terminal | Windows PowerShell |
| Video Application | GodwinMix |
| AI Coding Agent | OpenCode |
| Integration Protocol | MCP |

## 3. GodwinMix Installation

GodwinMix was installed on the Windows system.

The installation directory used during the experiments was:

```text
C:\Program Files\GodwinMix
```

The executable was located at:

```text
C:\Program Files\GodwinMix\godwinmix.exe
```

## 4. Verify Installation

Open PowerShell and execute:

```powershell
Test-Path "C:\Program Files\GodwinMix\godwinmix.exe"
```

If the installation exists, the command returns:

```text
True
```

## 5. Explore the CLI

To inspect available GodwinMix tools, execute:

```powershell
& "C:\Program Files\GodwinMix\godwinmix.exe" tool list
```

This command displays the tools available through the GodwinMix CLI.

The tools explored included:

- `get_state`
- `add_source`
- `arm_preview`
- `seek_source`

The available tools can vary depending on the installed version.

## 6. MCP Preparation

The next step was to investigate the MCP functionality provided by GodwinMix.

The MCP server acts as a communication layer between GodwinMix and an MCP-compatible client such as OpenCode.

The local connection configuration was explored using the GodwinMix CLI.

The default MCP endpoint investigated was:

```text
127.0.0.1:8080
```

The actual MCP transport was also observed using a local WebSocket endpoint:

```text
ws://127.0.0.1:<port>/rpc
```

The WebSocket port should be taken from the running server output rather than assumed to be fixed.

## 7. OpenCode Preparation

OpenCode was used as the MCP client.

GodwinMix's agent setup generated configuration and supporting instruction files for OpenCode.

The configuration location observed was:

```text
~\.config\opencode\opencode.json
```

Additional generated files included:

- `godwinmix.md`
- `godwinmix-operate`
- `godwinmix-develop`

## 8. Installation Verification

The following checks were performed:

1. Verified the GodwinMix executable.
2. Inspected the available CLI tools.
3. Explored MCP server configuration.
4. Generated OpenCode integration files.
5. Checked the MCP server connection through OpenCode.

## 9. Result

The GodwinMix environment was prepared for MCP integration, and the application CLI and available tools were explored.

The connection and integration details are documented separately in `mcp-integration.md`.
