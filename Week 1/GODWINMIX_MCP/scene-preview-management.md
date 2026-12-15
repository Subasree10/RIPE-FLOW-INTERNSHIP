# Scene and Preview Management in GodwinMix

## 1. Introduction

This document explains my exploration of scenes, preview states and programme output in GodwinMix.

The objective was to understand how scenes organize video sources and how preview arming affects the video mixing workflow.

## 2. Understanding Scenes

A scene is a collection of media items or sources arranged for a particular output configuration.

During the experiment, I inspected the available scenes and their properties.

The following information was examined:

- Scene name
- Scene ID
- Armed state
- Number of items
- Associated media sources

## 3. Scenes Explored

Two scenes were inspected during the experiment.

### Scene

```text
Scene ID: 01a25595...
Initial armed state: true
Number of items: 2
```

### MCP Demo Scene

```text
Scene ID: 01a26ecd...
Initial armed state: false
Number of items: 2
```

The IDs above are shortened for readability. The complete IDs can be retrieved from the GodwinMix application state.

## 4. Preview and Programme

GodwinMix provides different output states that need to be understood separately.

### Preview

Preview represents the content prepared for a potential transition to programme.

### Programme

Programme represents the content currently being sent to the live output.

An important observation during the experiment was that arming a scene for preview did not automatically change the current programme source.

## 5. Testing Preview Arming

The `arm_preview` tool was used to test preview configuration.

The MCP Demo Scene was selected and armed.

The operation was performed without intentionally taking the scene to programme.

After the operation, the scene states were inspected again.

The experiment helped establish that preview preparation and programme switching are separate operations.

## 6. Scene-State Investigation

During the experiment, the following conditions were investigated:

- A scene could be armed or disarmed.
- The preview state could be changed independently of programme output.
- The programme could report a source even when the preview was empty.
- Scene configuration needed to be inspected before performing switching operations.

## 7. Programme and Preview Verification

The application state was inspected before and after scene operations.

The following information was checked:

1. Current programme source.
2. Current scene.
3. Scene armed state.
4. Preview configuration.
5. Number of items in each scene.

These checks helped avoid confusing preview changes with programme changes.

## 8. Important Observations

One issue encountered during testing was that the programme output became empty after the relevant scenes were disarmed.

The preview was subsequently armed again using the MCP Demo Scene.

This highlighted the importance of checking scene states before attempting a video switching operation.

## 9. Result

Successfully explored scene inspection, scene arming and preview management through GodwinMix MCP.

The experiment provided a better understanding of the relationship between scenes, preview and programme output.
