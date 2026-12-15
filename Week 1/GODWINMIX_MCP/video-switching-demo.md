# Automated Video Switching Using GodwinMix MCP

## 1. Introduction

This document describes my practical experiment involving two video sources in GodwinMix.

The objective was to test whether video switching operations could be performed through OpenCode using GodwinMix MCP tools.

The experiment involved taking one video source to programme, holding it for a specified duration and transitioning to another video source.

## 2. Objective

To demonstrate a basic automated video switching workflow using MCP.

The intended sequence was:

1. Select Video Source A.
2. Display Source A on programme.
3. Maintain the output for 3 seconds.
4. Apply a fade transition.
5. Switch to Video Source B.
6. Verify the resulting programme state.

## 3. Video Sources

Two video sources were used.

### Video Source A

```text
ID: 125271-733046525-medium-mp4
```

### Video Source B

```text
ID: 197969-906217195-medium-mp4
```

Both sources were already registered in GodwinMix.

## 4. Workflow

### Step 1: Inspect Application State

The current GodwinMix state was inspected before performing the switching experiment.

This was done to identify the available sources and understand the existing programme and scene configuration.

### Step 2: Select Source A

Source A was selected as the initial video source.

The programme state was checked to confirm that Source A was on programme.

### Step 3: Hold Source A

Source A was maintained on programme for approximately 3 seconds.

This provided a short interval before the next transition.

### Step 4: Apply Fade Transition

A fade transition was configured with a duration of:

```text
1000 milliseconds
```

This represented a 1-second transition.

### Step 5: Switch to Source B

After the hold period, the transition to Source B was performed.

The resulting programme state was inspected.

### Step 6: Verify Programme Output

The application state was checked to confirm that Source B had become the programme source.

The experiment successfully demonstrated the intended source-switching sequence.

## 5. Switching Sequence

```text
       START
         |
         v
   Inspect State
         |
         v
    Select Source A
         |
         v
   Take A to Programme
         |
         v
    Hold for 3 Seconds
         |
         v
   Fade Transition
     (1000 ms)
         |
         v
    Switch to Source B
         |
         v
   Verify Programme
         |
         v
        END
```

## 6. MCP Interaction

The experiment was performed through OpenCode using the connected GodwinMix MCP server.

The workflow involved:

- Inspecting the application state.
- Identifying the source IDs.
- Invoking the relevant switching operations.
- Applying the configured transition.
- Checking the resulting programme state.

The exact tool arguments should be taken from the corresponding MCP tool schemas rather than assuming a particular command format.

## 7. Challenges Encountered

### Preview Became Empty

During a later test, the programme was reporting Source B while the preview was empty.

The scene armed states were inspected.

Both scenes were found to be disarmed at that point.

The MCP Demo Scene was subsequently armed for preview.

### Playback Position

Source A was initially at the end of its playback.

To make the experiment more meaningful, the source was moved back to the beginning using `seek_source`.

### Output Verification

The programme state was checked after switching rather than assuming that a successful tool response alone guaranteed the expected output.

## 8. Results

| Parameter | Result |
|---|---|
| Initial source | Source A |
| Initial programme | Source A |
| Hold duration | 3 seconds |
| Transition type | Fade |
| Transition duration | 1000 ms |
| Final source | Source B |
| Programme verification | Successful |

## 9. Key Learnings

- How an AI agent can interact with a video-mixing application through MCP.
- How to identify sources using unique IDs.
- How to perform basic source switching.
- How transition duration affects the switching workflow.
- Why preview and programme states must be inspected separately.
- Why source playback position should be checked before a demonstration.

## 10. Conclusion

Successfully performed a basic two-video switching experiment using GodwinMix MCP through OpenCode.

The experiment demonstrated how an AI agent can interact with an external video-mixing application through structured tool calls and automate basic operations.
