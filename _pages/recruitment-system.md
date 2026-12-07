---
layout: page
title: "Screening Transparency and Human Review in Recruitment Systems"
permalink: /research/recruitment-system/
nav: false
description: "Human-centered candidate screening workflow with explicit criteria, missing-field indicators, think-aloud usability evaluation, and Spring Boot/MySQL implementation."
---

## Screening Transparency and Human Review in Recruitment Systems

**Undergraduate Research Assistant · Wuchang University of Technology · Oct 2020 – Jun 2021**<br>
*Full-stack workflow rebuilt in Java/Spring Boot & MySQL with automated integration tests (2026)*

**[Live Demo]({{ '/assets/recruitment-demo.html' | relative_url }})** · **[Code & Integration Tests](https://github.com/ivyhongzhan/recruitment-management-system)** · **[Workflow Analytics Module]({{ '/assets/recruitment-lens.html' | relative_url }})**

## Research focus & usability evaluation (2020–2021)

Drawing on first-hand observations of high-volume candidate screening and scheduling workflows, I proposed and designed a structured review interface aimed at reducing human oversight during application screening. Rather than opaque automated scoring, the interface keeps human reviewers in control while surfacing **explicit screening criteria** and **missing-field indicators** alongside candidate records.

- **Think-aloud usability testing (*N* = 8):** Planned and conducted think-aloud sessions with eight reviewers evaluating candidate applications, identifying where reviewers overlooked missing fields or misapplied screening rules under unstructured views, and revised the layout and stage-transition cues in response.
- **Original implementation:** Built the end-to-end job posting, candidate screening, and stage-tracking workflow in **Spring Boot and MySQL**.

## Full-stack engineering reconstruction (2026)

To provide an inspectable, reproducible software artifact alongside my research portfolio, I rebuilt the six-stage recruitment workflow from scratch in **Java, Spring Boot, Spring Data JPA, and MySQL 8.4**:

- **Explicit six-stage pipeline:** Ordered transitions (`Applied → Screening → Interview → Offer → Hired`, plus `Rejected`) with explicit stage counts and denominators.
- **Validation & concurrency guards:** Duplicate-application checks, closed-posting intake rules, and optimistic version checks that catch stale edits.
- **Inspectable operation history:** Persistent event log recording accepted state transitions and timestamps, verified by automated Java/MySQL integration tests in CI ([GitHub Actions](https://github.com/ivyhongzhan/recruitment-management-system/actions)).

## Interactive browser demonstrations

- **[Candidate Pipeline Demo]({{ '/assets/recruitment-demo.html' | relative_url }})** — A standalone client-side workspace (`localStorage` with synthetic applicant records, not connected to MySQL) illustrating the six-stage board/table views, stage-transition validation, and event history.
- **[Recruitment Lens (Analytics Prototype)]({{ '/assets/recruitment-lens.html' | relative_url }})** — A read-only descriptive analytics view over 360 synthetic applications for inspecting stage-reach denominators and channel distributions ([source](https://github.com/ivyhongzhan/recruitment-management-system/tree/main/analytics-lens)).

[Back to home]({{ '/' | relative_url }}) · [Research overview]({{ '/research/' | relative_url }})
