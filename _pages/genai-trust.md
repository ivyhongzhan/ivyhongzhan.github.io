---
layout: page
title: "Pooled Shares Mask Community Reversals in AI Trust Discourse on Reddit"
permalink: /research/genai-trust/
nav: false
description: "Pooled Shares Mask Community Reversals in AI Trust Discourse on Reddit."
---

## Pooled Shares Mask Community Reversals in AI Trust Discourse on Reddit

**Hong Zhan · Feb 2026 to Nov 2026**<br>
_Under review at Journal of Computational Social Science_

## Research question

How do pooled shares of trust and distrust in generative AI compare with distributions inside individual Reddit communities and across half year periods?

## Study design

I analyzed public Reddit annotation records released by Pessianzadeh et al. (2026), examining **8,519 classification records** across five technical subreddits alongside **4,964 dimension records** from the companion dimension archive.

I compared pooled, community, and half year distributions from the first half of 2023 through the first half of 2025. As an exploratory supplementary description, I also summarized the separate dimensions archive using a substitute model output field (`Output_gpt-4.1-2025-04-14_few`, without dimension-level reliability metrics) because the source study's mixed-field map could not be reproduced from the public release.

## Key findings

- **The pooled leader flips across communities.** _Neither_ accounts for **41.7%** of pooled records and _Trust_ accounts for **40.0%**, largely because ChatGPTCoding contributes **5,332 of 8,519 posts (62.6%)**. Looking at each community separately, _Trust_ leads in programming (**46.2%**, +7.4 percentage points over _Neither_) and ChatGPTCoding (**43.1%**, +5.4 percentage points), whereas _Neither_ leads in webdev (**50.4%**), GitHub (**47.6%**), and compsci (**53.0%**), with Cramér’s _V_ = 0.073.
- **Exploratory dimension indicators (supplementary).** In the exploratory dimensions analysis (*N* = 4,964), Competence is the most frequent model-assigned indicator (**70.6%**), followed by Reliability (**49.4%**) and Familiarity (**45.2%**).
- **Aggregation hides composition shifts.** Reporting community and temporal distributions alongside pooled totals shows where overall shares are driven by a single large forum or uneven time coverage.

![Pooled and community distributions of trust and distrust]({{ '/assets/img/research/pooled-shares-thumb.png' | relative_url }})

_Figure 1. Classification and dimension profiles across five technical Reddit communities._

## Code and materials

The [reproduction pipeline](https://github.com/ivyhongzhan/genai-trust-reddit-analysis) regenerates all tables and figures from the public Zenodo release and includes automated verification checks and unit tests.

[SSRN Preprint](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=7671698) · [Code and Pipeline](https://github.com/ivyhongzhan/genai-trust-reddit-analysis) · [Zenodo Supplement](https://doi.org/10.5281/zenodo.23666151) · [Source Dataset](https://doi.org/10.5281/zenodo.20331918)

[Back to home]({{ '/' | relative_url }}) · [Research overview]({{ '/research/' | relative_url }})
