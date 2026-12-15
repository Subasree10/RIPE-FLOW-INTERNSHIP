# GodwinMix MCP Integration

## Overview

This project documents my hands-on exploration and integration of **GodwinMix with OpenCode using the Model Context Protocol (MCP)**.

The objective was to understand how an AI coding agent can communicate with GodwinMix, inspect its internal state, interact with video sources, manage scenes, and perform basic video switching operations through MCP tools.

## Objectives

- Understand GodwinMix and its command-line interface.
- Explore Model Context Protocol (MCP).
- Connect GodwinMix MCP with OpenCode.
- Explore the tools exposed by GodwinMix.
- Manage video sources and scenes.
- Control preview and programme states.
- Experiment with automated video switching.
- Investigate application and playback issues.

## Technologies Used

| Technology | Purpose |
|---|---|
| GodwinMix | Video mixing and source management |
| OpenCode | AI coding agent and MCP client |
| MCP | Communication between the AI agent and GodwinMix |
| Windows PowerShell | Environment setup and command execution |

## Project Structure

```text
GodwinMix-MCP/
│
├── README.md
├── setup.md
├── mcp-integration.md
├── video-source-management.md
├── scene-preview-management.md
├── video-switching-demo.md
└── troubleshooting.md
```

## Work Completed

### 1. Environment Setup
- Installed and explored GodwinMix on Windows.
- Located the GodwinMix executable.
- Explored the GodwinMix CLI.
- Investigated available commands and MCP functionality.

### 2. MCP Integration
- Configured GodwinMix MCP integration with OpenCode.
- Generated the OpenCode MCP configuration.
- Investigated initial connection failures.
- Verified the connection using OpenCode's MCP server listing.

### 3. Video Source Management
- Inspected available video sources.
- Worked with two video sources.
- Explored adding a laptop screen recording as a source.
- Investigated source IDs, playback positions and durations.

### 4. Scene and Preview Management
- Inspected existing scenes.
- Explored scene IDs and item counts.
- Tested preview arming.
- Investigated the relationship between preview and programme output.

### 5. Video Switching Experiment
Performed a basic video switching workflow:

1. Selected Video Source A.
2. Took Source A to programme.
3. Maintained a 3-second hold.
4. Applied a 1000 ms fade transition.
5. Switched to Video Source B.
6. Verified the programme source.

## Key Learnings

- Understanding MCP architecture.
- Connecting an AI agent to an external application.
- Exploring MCP tools and tool calls.
- Managing video sources through application tools.
- Understanding scene, preview and programme states.
- Testing automated video switching.
- Debugging application connection and playback issues.

## Outcome

Successfully connected GodwinMix MCP with OpenCode and performed basic video source inspection, scene management, preview control, seeking and two-video switching experiments.

This repository contains the setup process, experiments, technical observations and troubleshooting notes from the integration work.
