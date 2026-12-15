# GodwinMix MCP Integration with OpenCode

## 1. Introduction

The Model Context Protocol (MCP) provides a standardized way for AI applications to communicate with external tools and services.

In this experiment, GodwinMix was connected to OpenCode through MCP.

The objective was to allow OpenCode to discover and invoke GodwinMix tools instead of relying only on manual interaction with the application.

## 2. Integration Architecture

The integration follows this communication flow:

```text
       User
        |
        v
     OpenCode
   (AI Agent)
        |
        v
   MCP Client
        |
        v
   MCP Server
    (GodwinMix)
        |
        v
   GodwinMix Application
        |
        v
 Video Sources / Scenes
 / Preview / Programme
```

### Components

**OpenCode**
- Acts as the AI coding agent.
- Receives user instructions.
- Discovers available MCP tools.
- Invokes tools based on the requested operation.

**MCP Server**
- Exposes GodwinMix functionality through MCP.
- Receives tool requests from OpenCode.
- Returns tool execution results.

**GodwinMix**
- Manages video sources and scenes.
- Maintains preview and programme states.
- Performs video mixing operations.

## 3. Configuration

GodwinMix provides an agent setup workflow to prepare its MCP integration with supported clients.

OpenCode was selected as the MCP client.

The generated OpenCode configuration was located at:

```text
~\.config\opencode\opencode.json
```

Additional generated integration files included:

- `godwinmix.md`
- `godwinmix-operate`
- `godwinmix-develop`

These files provide supporting instructions and capabilities for working with GodwinMix.

## 4. Connection Troubleshooting

During the initial integration, the connection did not work immediately.

The following issues were investigated:

- Initial TCP connection failure on port 8080.
- MCP server not appearing in the OpenCode server list.
- GodwinMix MCP process exiting with code 53.
- Local WebSocket communication using the `/rpc` endpoint.

The server output was inspected to understand the actual connection endpoint.

After configuration and troubleshooting, OpenCode successfully recognized the GodwinMix MCP server.

## 5. Connection Verification

The following command was used to inspect MCP server status:

```powershell
opencode mcp list
```

The successful result was:

```text
✓ godwinmix connected
```

This confirmed that OpenCode could recognize the GodwinMix MCP server.

## 6. Exploring MCP Tools

After establishing the connection, the available GodwinMix tools were explored.

Some of the tools investigated included:

| Tool | Purpose |
|---|---|
| `get_state` | Inspect the current application state |
| `add_source` | Add a media source |
| `arm_preview` | Arm a scene for preview |
| `seek_source` | Change the playback position of a source |

These tools allow an AI agent to interact with GodwinMix through structured tool calls.

## 7. Tool Execution Workflow

The general workflow followed during the experiment was:

1. Provide an operation request through OpenCode.
2. Allow OpenCode to identify the relevant MCP tool.
3. Pass the required arguments to the tool.
4. Receive the response from GodwinMix.
5. Inspect the returned state.
6. Verify the result in the application when appropriate.

## 8. What I Learned

- How MCP connects an AI agent with an external application.
- The role of an MCP client and MCP server.
- How OpenCode discovers available MCP servers.
- How tools are exposed through MCP.
- How tool arguments and responses support application interaction.
- How to investigate local connection failures.

## 9. Result

Successfully connected GodwinMix MCP with OpenCode and verified the connection using the OpenCode MCP server listing.

The integration provided access to GodwinMix tools for further experiments involving video sources, scenes and switching operations.
