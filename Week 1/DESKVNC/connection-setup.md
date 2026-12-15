# DeskVNC – Connection Setup and Exploration

## 1. Introduction

This document describes my initial exploration of DeskVNC and its remote desktop connectivity workflow.

The objective was to understand how a remote desktop session can be accessed and how the connection can be inspected before attempting further interaction.

## 2. Understanding DeskVNC

DeskVNC is the remote desktop environment explored during this internship task.

Remote desktop technology allows users to access and interact with a desktop environment through a remote connection.

During this experiment, I focused on understanding the connection workflow and browser-based access.

## 3. Browser-Based Access

I explored the possibility of accessing the DeskVNC environment through a browser.

The areas of exploration included:

- Understanding the remote desktop access workflow.
- Investigating browser-based connectivity.
- Exploring how a remote desktop session is made available.
- Understanding the relationship between the browser and remote desktop environment.

## 4. Connection Workflow

The general remote desktop workflow can be represented as:

```text
       Local System
            |
            v
       Web Browser
            |
            v
     Remote Desktop
        Connection
            |
            v
       DeskVNC
            |
            v
      Remote Desktop
        Environment
```

This diagram represents the general workflow explored, not a verified successful connection in this experiment.

## 5. Connection Inspection

Before attempting desktop interaction, I explored the connection inspection process through OpenCode.

The objective was to identify whether the required desktop connection was available.

The inspection was performed as a read-only operation.

## 6. Safety During Connection Testing

The connection inspection encountered an unavailable connection.

The workflow was stopped without:

- Acquiring desktop control.
- Sending mouse input.
- Sending keyboard input.
- Modifying the remote desktop environment.

This ensured that no unintended desktop operations were performed.

## 7. Observations

- Remote desktop access depends on an available connection.
- A connection must be verified before attempting interaction.
- An unavailable connection prevents further desktop operations.
- Connection inspection should happen before acquiring control.

## 8. Result

Explored the DeskVNC remote desktop connection workflow and investigated browser-based access and connection inspection.

A successful remote desktop session was not established as part of this experiment.
