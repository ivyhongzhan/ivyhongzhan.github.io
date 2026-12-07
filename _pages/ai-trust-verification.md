---
layout: page
title: "AI Trust & Verification Workspace"
permalink: /research/ai-trust-verification/
nav: false
description: "Claim-level review workspace and experimental study protocol for evaluating AI-generated information."
---

## AI Trust & Verification Workspace

**Independent Research · Prototype & Experimental Study Protocol · May 2026 – Nov 2026**

**[Live Demo](https://ivyhongzhan.github.io/ai-trust-verification/)** · **[Code & Tests](https://github.com/ivyhongzhan/ai-trust-verification)** · **[Design Rationale](https://github.com/ivyhongzhan/ai-trust-verification/blob/main/docs/RESEARCH_RATIONALE.md)** · **[Study Protocol](https://github.com/ivyhongzhan/ai-trust-verification/blob/main/docs/STUDY_PROTOCOL.md)**

## Motivation & connection to my empirical research

In my audit of LLM-labeled AI-trust discourse across 39 Reddit communities ([Interactive Audit Demo]({{ '/research/llm-labels-trust-reddit/demo/' | relative_url }})), trust and distrust function as distinct, multi-dimensional judgments rather than opposite ends of a single score, and community-level text labels alone cannot observe how individuals verify claims before acting on an AI answer.

Motivated by those measurement and behavioral findings, I built **AI Trust & Verification Workspace** to examine an individual-level interaction question:

> How does a structured claim–evidence workspace, compared with reading an AI answer alongside free-form notes, affect judgment quality and verification effort across different stakes of intended use?

## System design

Built with **React, TypeScript, and Vite**, the workspace structures verification around individual claims rather than whole-response thumbs-up/down ratings:

- **Intended-use framing:** Contrasts low-stakes personal planning with higher-stakes public communication scenarios before review begins.
- **Claim-level decomposition:** Breaks an AI-generated response into discrete, editable claims with explicit completion status (`Unreviewed`, `Supported`, `Contradicted`, `Mixed`, `Unresolved`).
- **Source-limitation tracking:** Lets reviewers attach source excerpts to each claim, classify evidential relationships (supporting, challenging, contextual), and document missing scope conditions or provenance limits.
- **Separate trust and distrust rationales:** Provides distinct fields for recording reasons to trust, reasons to distrust, and remaining uncertainty prior to an action decision, with browser persistence and JSON/Markdown export.

## Experimental study protocol

Alongside the software artifact, I wrote a **randomized experimental protocol** and synthetic scenario packs comparing structured claim-by-claim evidence review against free-form note-taking across personal-planning and public-communication tasks, specifying measures for evidence-grounded judgment quality and review effort.

*Status:* Working prototype, scenario materials, and study protocol are complete; participant data collection has not started. The live demo uses synthetic scenarios for inspection.

[Back to home]({{ '/' | relative_url }}) · [Research overview]({{ '/research/' | relative_url }})
