# Week 1 – Internship Work

This repository documents my technical learning, hands-on experiments, tool integrations, and troubleshooting activities completed during the first week of my internship.

The work primarily focused on exploring **GodwinMix MCP integration** and **DeskVNC remote desktop connectivity**, with an emphasis on understanding how AI agents can interact with external applications and tools.

## Projects

### 1. GodwinMix – MCP Integration and Video Automation

Explored GodwinMix and integrated it with OpenCode through the Model Context Protocol (MCP).

**Work completed:**
- Set up and explored the GodwinMix CLI on Windows.
- Configured GodwinMix MCP integration with OpenCode.
- Generated and examined MCP configuration files.
- Verified the MCP server connection through OpenCode.
- Explored available MCP tools for inspecting and controlling GodwinMix.
- Experimented with video source management and scene configuration.
- Inspected preview and programme states.
- Tested video seeking and playback controls.
- Implemented a basic two-video switching workflow using MCP tool calls.
- Tested a 3-second hold followed by a 1000 ms fade transition between video sources.
- Investigated playback issues, black frames, and scene-state inconsistencies.

**Key Learning:**
- Model Context Protocol (MCP)
- AI agent and application integration
- OpenCode configuration
- GodwinMix CLI
- Video source and scene management
- Preview and programme control
- Automated video switching

### 2. DeskVNC – Remote Desktop Integration

Explored DeskVNC and investigated its integration with OpenCode for AI-agent-based remote desktop interaction.

**Work completed:**
- Explored DeskVNC remote desktop connectivity.
- Investigated browser-based remote desktop access.
- Explored the OpenCode integration workflow.
- Attempted to inspect an existing desktop connection.
- Investigated connection failures and the `LIMB_GONE` error.
- Verified that the specified connection was no longer available.
- Stopped the workflow safely without acquiring desktop control or sending desktop input.

**Key Learning:**
- Remote desktop connectivity
- Browser-based desktop access
- AI-agent and desktop interaction concepts
- Connection inspection and troubleshooting

## Repository Structure

```text
Week-1-Internship/
│
├── README.md
│
├── GodwinMix-MCP/
│   ├── README.md
│   ├── setup.md
│   ├── mcp-integration.md
│   ├── video-source-management.md
│   ├── scene-preview-management.md
│   ├── video-switching-demo.md
│   └── troubleshooting.md
│
└── DeskVNC/
    ├── README.md
    ├── connection-setup.md
    ├── opencode-integration.md
    └── troubleshooting.md
```

## Technologies and Tools

- GodwinMix
- Model Context Protocol (MCP)
- OpenCode
- Windows PowerShell
- DeskVNC
- Command-Line Interface (CLI)

## Key Takeaways

During Week 1, I gained practical exposure to connecting AI agents with external applications using MCP. I explored how AI agents can inspect application states, invoke tools, manage video sources, and automate basic operations.

I also explored remote desktop integration through DeskVNC and gained experience investigating connection issues and troubleshooting integration workflows.

## Week 1 Outcome

- Successfully established GodwinMix MCP connectivity with OpenCode.
- Explored GodwinMix's MCP tool capabilities.
- Demonstrated basic automated video switching between two sources.
- Experimented with scene, preview, and playback management.
- Explored DeskVNC and investigated its OpenCode integration workflow.

---

**Focus:** AI Agent Integration | Model Context Protocol | Application Automation | Remote Desktop Exploration
