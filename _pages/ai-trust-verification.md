---
layout: page
title: "AI Trust & Verification Workspace"
permalink: /research/ai-trust-verification/
nav: false
description: "Workspace and experimental study protocol for reviewing AI answers one claim at a time."
---

## AI Trust & Verification Workspace

**Hong Zhan · May 2026 to Nov 2026**

**[Live Demo](https://ivyhongzhan.github.io/ai-trust-verification/)** · **[Code & Tests](https://github.com/ivyhongzhan/ai-trust-verification)** · **[Design Rationale](https://github.com/ivyhongzhan/ai-trust-verification/blob/main/docs/RESEARCH_RATIONALE.md)** · **[Study Protocol](https://github.com/ivyhongzhan/ai-trust-verification/blob/main/docs/STUDY_PROTOCOL.md)**

## Background

In my audit of LLM annotations on AI trust discussions across 39 Reddit communities ([Interactive Audit Demo]({{ '/research/llm-labels-trust-reddit/demo/' | relative_url }})), trust and distrust appear as separate judgments rather than opposite ends of one scale, and aggregate text labels cannot show how an individual checks an AI answer before acting on it.

I built **AI Trust & Verification Workspace** to study that verification process directly:

> How does reviewing an AI answer one claim at a time with structured evidence fields compare with reading the answer alongside plain notes when people judge accuracy and decide how to use it?

## Interface design

Built with **React, TypeScript, and Vite**, the workspace breaks verification down to individual claims rather than rating a whole response at once:

- **Intended use context:** Contrasts personal planning with public communication tasks so reviewers weigh what is at stake before checking claims.
- **Claim breakdown:** Splits an AI answer into editable claims with explicit review states (`Unreviewed`, `Supported`, `Contradicted`, `Mixed evidence`, `Unresolved`).
- **Source limits:** Attaches source excerpts tagged as supporting, challenging, or context, with a required note on scope and limitations.
- **Separate trust and doubt fields:** Keeps reasons to rely on an answer and reasons for doubt in distinct boxes before an overall use decision, with local browser storage and JSON/Markdown export.
- **Control condition preview:** Includes a toggle between the structured workspace and the plain-notes control arm from the study protocol.

## Study protocol

Alongside the prototype, I prepared a two-arm randomized study protocol and sample materials comparing the structured workspace against plain notes across personal planning and public communication tasks to evaluate judgment quality and review effort. Data collection has not started yet.

[Back to home]({{ '/' | relative_url }}) · [Research overview]({{ '/research/' | relative_url }})
