# GodwinMix MCP – Troubleshooting and Technical Observations

## 1. Introduction

This document records the issues encountered during my GodwinMix setup, OpenCode MCP integration and video management experiments.

It also documents the investigation steps and observations made while resolving or understanding these issues.

## 2. Issue: GodwinMix Command Not Recognized

### Problem

The `godwinmix` command was not recognized when executed directly in PowerShell.

### Investigation

The GodwinMix executable was located inside:

```text
C:\Program Files\GodwinMix
```

The full executable path was tested instead of relying on the command being available through PATH.

### Command Used

```powershell
& "C:\Program Files\GodwinMix\godwinmix.exe" tool list
```

### Observation

The full executable path allowed the CLI to be invoked.

The issue was associated with command discovery through the Windows PATH environment variable.

---

## 3. Issue: MCP Server Connection Failure

### Problem

Initially, OpenCode could not establish a successful connection with the GodwinMix MCP server.

### Investigation

The following checks were performed:

- Checked whether the MCP server was configured.
- Inspected the OpenCode MCP server list.
- Investigated the local connection endpoint.
- Inspected the GodwinMix MCP process output.
- Investigated an initial process exit with code 53.

### Observation

The MCP transport output showed a local WebSocket endpoint using:

```text
ws://127.0.0.1:<port>/rpc
```

The actual port was obtained from the running server output.

### Result

After further setup and troubleshooting, OpenCode successfully recognized the server.

Verification:

```powershell
opencode mcp list
```

Observed result:

```text
✓ godwinmix connected
```

---

## 4. Issue: Duplicate Video Sources

### Problem

Multiple source records appeared in the GodwinMix source list.

Some records referred to duplicate entries of the same underlying video files.

### Investigation

The source list and source IDs were inspected.

### Observation

A single media file can have multiple registered source records.

### Learning

Always inspect the source ID before performing operations. Do not assume that two source records represent different media files.

---

## 5. Issue: Black Frames During Video Playback

### Problem

A laptop screen recording displayed alternating black frames and video frames inside GodwinMix.

The original video did not show the same black-screen behaviour when played independently.

### Investigation

The following aspects were examined:

- Original media file.
- Registered video source.
- Source playback behaviour.
- Source configuration.
- Playback continuity.

### Observation

The issue appeared during playback inside GodwinMix rather than in the original video itself.

### Status

The issue was investigated but a confirmed root cause was not established during the documented experiment.

Further investigation is required.

---

## 6. Issue: Empty Preview

### Problem

During the video switching experiments, the programme reported Source B while the preview appeared empty.

### Investigation

The scene states were inspected.

The observed state was:

| Scene | Armed State |
|---|---|
| Scene | False |
| MCP Demo Scene | False |

### Action

The MCP Demo Scene was armed again using the `arm_preview` tool.

### Learning

Preview configuration and programme output should be checked independently.

A source being on programme does not guarantee that the preview is populated.

---

## 7. Issue: Video Source at the End of Playback

### Problem

Source A was at the end of its playback during a switching experiment.

This made it unsuitable for demonstrating continuous video playback.

### Investigation

The playback position and duration were inspected.

### Action

The `seek_source` tool was used to move Source A back to the beginning.

Observed arguments:

```json
{
  "id": "125271-733046525-medium-mp4",
  "position_ms": 0
}
```

Observed response:

```json
{
  "position_ms": 0,
  "duration_ms": 7366,
  "should_retry": true
}
```

### Result

The source playback position was reset to the beginning for further testing.

---

## 8. Important Debugging Practices

The following practices were useful during the experiments:

1. Inspect the application state before making changes.
2. Verify the correct source ID before invoking a tool.
3. Check scene armed states before switching.
4. Distinguish preview state from programme state.
5. Inspect tool responses after each operation.
6. Verify playback positions when working with videos.
7. Avoid modifying existing programme output unnecessarily.
8. Investigate errors before repeating operations.

## 9. Summary

The experiments involved several setup and application-level challenges.

The GodwinMix MCP connection was successfully established with OpenCode.

Basic video source management, scene inspection, preview control, seeking and two-video switching were also explored.

The intermittent black-frame playback issue was investigated, but its root cause remained unresolved at the end of the documented work.
