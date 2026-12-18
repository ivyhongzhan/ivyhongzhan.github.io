---
layout: page
title: "Screening Transparency and Human Review in Recruitment Systems"
permalink: /research/recruitment-system/
nav: false
description: "Candidate screening workflow with clear screening criteria, missing field cues, usability evaluation, and Spring Boot and MySQL implementation."
---

## Screening Transparency and Human Review in Recruitment Systems

**Undergraduate Research Assistant · Wuchang University of Technology · Oct 2020 to Jun 2021**<br>
_Rebuilt in Java, Spring Boot, and MySQL with automated integration tests (2026)_

**[Live Demo]({{ '/assets/recruitment-demo.html' | relative_url }})** · **[Code & Integration Tests](https://github.com/ivyhongzhan/recruitment-management-system)** · **[Recruitment Lens Analytics]({{ '/assets/recruitment-lens.html' | relative_url }})**

## Research and usability study (2020 to 2021)

Motivated by observing high volume candidate screening workflows, I designed a review interface to help human reviewers spot missing details and rule mismatches during application screening. Instead of hiding screening logic behind an automated score, the interface places **screening criteria** and **indicators for missing fields** directly beside each candidate record.

- **Usability sessions (*N* = 8):** Ran sessions with eight participants talking through their review decisions, noted where missing fields or screening rules were overlooked in plain list views, and revised the interface layout and stage controls based on those observations.
- **System implementation:** Built the job posting, candidate screening, and stage tracking workflow in **Spring Boot and MySQL**.

## Engineering rebuild (2026)

In 2026, I rebuilt the recruitment pipeline from scratch in **Java, Spring Boot, Spring Data JPA, and MySQL 8.4** with automated tests:

- **Six hiring stages:** Ordered transitions (`Applied`, `Screening`, `Interview`, `Offer`, `Hired`, and `Rejected`) with clear stage counts and denominators.
- **Validation checks:** Duplicate application prevention, closed job intake checks, and version checks to catch concurrent edits.
- **Event history:** Persistent log of stage changes and timestamps, tested against MySQL 8.4 in GitHub Actions ([CI runs](https://github.com/ivyhongzhan/recruitment-management-system/actions)).

## Browser demos

- **[Candidate Pipeline Demo]({{ '/assets/recruitment-demo.html' | relative_url }})**: Browser prototype using `localStorage` and 14 synthetic applicant records to show explicit role criteria, missing-field indicators, six-stage transition checks, and operation-event history.
- **[Recruitment Lens]({{ '/assets/recruitment-lens.html' | relative_url }})**: Descriptive analytics view over 360 sample applications for exploring stage reach rates and source channels ([source](https://github.com/ivyhongzhan/recruitment-management-system/tree/main/analytics-lens)).

[Back to home]({{ '/' | relative_url }}) · [Research overview]({{ '/research/' | relative_url }})
