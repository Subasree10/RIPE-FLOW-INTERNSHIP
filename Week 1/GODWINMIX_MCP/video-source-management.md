# Video Source Management in GodwinMix

## 1. Introduction

This document covers my experiments with managing video sources in GodwinMix through its available MCP tools.

The objective was to understand how video files are represented as sources, how their states can be inspected, and how playback operations can be performed.

## 2. Understanding Video Sources

A video source represents a media input that can be used within GodwinMix.

Each source contains information such as:

- Source ID
- Source name
- Media URI or file path
- Playback position
- Duration
- Source state

Source IDs are important because they identify individual sources during tool execution.

## 3. Inspecting Sources

The GodwinMix application state was inspected using its available state-inspection functionality.

The following information was examined:

- Registered video sources.
- Source identifiers.
- Source names.
- Scene associations.
- Playback state.

During the experiment, two main video sources were used.

### Source A

```text
ID: 125271-733046525-medium-mp4
```

### Source B

```text
ID: 197969-906217195-medium-mp4
```

These identifiers were used during the video switching and playback experiments.

## 4. Adding a Video Source

I experimented with adding a laptop screen recording as a video source.

The source was registered with the following name:

```text
Laptop Screen Recording
```

The source ID used was:

```text
laptop-screen-recording-audio
```

The media file was located in the Windows Videos Captures directory.

The source was added without changing the existing on-air programme.

## 5. Source Inspection

The source information was examined to understand how GodwinMix tracks media inputs.

Important observations included:

- Multiple source records can refer to the same underlying media file.
- Source IDs are used to identify individual source records.
- Source playback can be inspected independently.
- A source can exist without necessarily being on programme.

## 6. Seeking a Video Source

The `seek_source` tool was explored to change the playback position of a video source.

During the experiment, Source A was moved to the beginning.

Observed tool arguments:

```json
{
  "id": "125271-733046525-medium-mp4",
  "position_ms": 0
}
```

The response included:

```json
{
  "position_ms": 0,
  "duration_ms": 7366,
  "should_retry": true
}
```

This demonstrated that the source playback position could be controlled through an MCP tool call.

The `should_retry` field was also observed in the response and should be interpreted according to the tool's response contract.

## 7. Playback Position Inspection

The source playback position was inspected at multiple points.

Observed playback positions included:

- 133 ms
- 1133 ms
- 1866 ms

These observations helped verify that the source was progressing through playback.

## 8. Important Observations

### Duplicate Source Records

During inspection, multiple source records were visible, including duplicate entries associated with the same media files.

This highlighted the importance of checking source IDs before performing operations.

### Source vs Programme

Adding a video source does not automatically mean that the source is being displayed on programme.

A source must be used within the appropriate scene and output workflow.

### Playback Issues

A laptop screen recording showed intermittent black frames during playback.

The original video file did not contain the same black-screen pattern when viewed independently.

This issue was documented for further investigation.

## 9. Result

Successfully explored video source inspection, source identification, adding a media source and seeking a video to a specified playback position through GodwinMix.

This experiment provided practical understanding of media-source management through MCP.
