---
name: kling-ai
description: Connect GitHub Copilot to the official Kling AI Global Remote MCP server (kling.ai) via OAuth 2.1, inspect live who_am_i model capabilities and credit balances, and run confirmed text/image/audio/video generation workflows.
license: MIT
---

# Kling AI (Global) for GitHub Copilot

This skill guides GitHub Copilot when working with the hosted Global Kling AI Remote MCP server declared in `mcp.json` (`https://kling.ai/mcp/plugin`).

For China Mainland accounts (`klingai.com`), use the sibling `kling-ai-cn` plugin instead. Accounts, credits, and tasks do not transfer across regions.

## Core Operational Rules

1. **Discover before proposing**: Before proposing parameters or models, inspect live tool definitions (`tools/list`) and call `who_am_i` for the target tool (`text_to_video`, `image_to_video`, `omni_ref_video`, `draft_to_final_video`, `text_to_image`, `image_to_image`, `text_to_audio`, `audio_edit`, `motion_control`). Never assume a model or resolution is enabled without checking live `who_am_i`.
2. **Skill catalog routing**: If live `who_am_i` instructs calling `skill_catalog` for a workflow ID, load that workflow before drafting settings and pass `workflowSource` when declared.
3. **Explicit approval before credit spend**: Writing or refining prompts requires no account calls. Before calling any paid generation or upscale tool, run `query_membership_and_credits`, present the exact mode, model, duration, resolution, aspect ratio, count, and input references, and wait for user confirmation.
4. **Poll asynchronously**: Generation returns a `generationId`. Poll status with `query_tasks` rather than resubmitting, and download or inspect media URLs promptly since result URLs expire.

## Model & Tool Routing Summary

See [model and tool routing notes](references/routing.md) for verified parameter constraints covering Kling 4.5 Preview (`kling-video-v4_5_preview`, `draft_to_final_video`), Kling 4.0, Kling 4.0 Flash, Kling Image 4.0, and Kling Audio 1.0 rollout checks.
