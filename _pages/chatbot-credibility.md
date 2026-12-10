---
layout: page
title: "Can User Messages Predict How Trustworthy or Credible a Chatbot Seems?"
permalink: /research/chatbot-credibility/
nav: false
description: "Testing whether user messages predict perceived chatbot trustworthiness or credibility across GPT-3, ELIZA, and MIcha."
---

## Can User Messages Predict How Trustworthy or Credible a Chatbot Seems?

**Hong Zhan**<br>
_Submitted to the AEJMC Southeast Colloquium, 2026_

**[paper]({{ '/assets/pdf/chatbot-credibility.pdf' | relative_url }})** / **[code](https://github.com/ivyhongzhan/chatbot-credibility/tree/main/code)** / **[supplement (Zenodo)](https://doi.org/10.5281/zenodo.25006127)** / **[GitHub repository](https://github.com/ivyhongzhan/chatbot-credibility)**

## Research question

When someone chats with a conversational agent, how much do their own messages reveal about whether they found the agent trustworthy or credible?

## Study design

I analyzed two public conversation datasets paired with participant ratings:

- **Study 1 (Pataranutaporn et al., 2023):** Participants chatted with **GPT-3** (*n* = 160) or **ELIZA** (*n* = 150) under different descriptions of the agent's motives and then rated trustworthiness on a 1 to 7 scale.
- **Study 2 (Meyer & Elsweiler, 2025):** Participants (*n* = 120) interacted with **MIcha** and rated its credibility on a 1 to 5 scale.

Using TF-IDF unigrams and bigrams with ridge regression, I compared predictions made from user messages against the training set median rating across fivefold cross validation and across held out motive conditions, and manually coded 30 GPT-3 conversations for explicit expressions of trust.

## Key findings

- **Limited gains over a constant median baseline:** In fivefold cross validation on GPT-3, predictions tracked rating order (Spearman's *ρ* = 0.453) and lowered mean absolute error from 1.431 to 1.374 (a reduction of 0.057 points, 95% bootstrap interval from -0.049 to +0.165). Under held out motive conditions, error increased by 0.022 points.
- **Higher error on ELIZA and MIcha:** Across fivefold evaluation, text predictions increased mean absolute error by 0.211 points for ELIZA and 0.114 points for MIcha relative to the training median.
- **Stronger signal for perceived effectiveness than trustworthiness:** On the same GPT-3 conversations, user messages reduced error for perceived effectiveness by 0.244 points in fivefold cross validation and 0.277 points under held out motive descriptions.
- **Rare explicit trust talk in logs:** Manual coding found no clear expression of trust in 27 of 30 GPT-3 conversations, even though ratings in those 27 cases spanned the full scale.

![User message prediction versus training median baseline]({{ '/assets/img/research/chatbot-credibility-thumb.png' | relative_url }})

_Figure 1. Mean absolute error reduction over the training median across five evaluations (Table 3)._

[Back to home]({{ '/' | relative_url }}) · [Research overview]({{ '/research/' | relative_url }})
