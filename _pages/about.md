---
layout: academic-home
title: About
permalink: /
nav: false
description: Academic website of Hong (Ivy) Zhan, featuring research in human computer interaction, information science, and computational social science.
---

## About

Hi! My name is Hong, and you are very welcome to call me **Ivy**.

My research lies at the intersection of **Human–AI Interaction (HAI)** and **AI Evaluation**, with a particular focus on trust and human decision-making. I am especially interested in Large Language Models (LLMs), Agentic AI, and Multimodal AI, aiming to build reliable AI systems that empower people to make better decisions in real-world settings.

Methodologically, my work bridges computational analysis, Natural Language Processing (NLP), qualitative interviews, and interactive system design. I hold an MSc in Social Media and Management from the University of York, UK, and a BEng in Computer Science and Technology.

My current papers examine measurement validity in LLM text annotation, differences in AI trust discussions across online communities, and collaborative information practices among international students.

Before focusing on research, I worked as a Strategy Analyst at TikTok Shop in London, where I used SQL, Python, and R to model seller and buyer behavior on a large social commerce platform. Earlier, I founded and ran a recruitment operations company with a team of 30, where I built our core Spring Boot and MySQL scheduling and workflow system supporting more than 3,000 permanent placements and 100,000 shift matches. I have also volunteered on data and civic tech projects with DataKind in London and BetaNYC in New York.

## Research

I work in human computer interaction, information science, and computational social science. I study how people judge trust in generative AI and online information, and how we can measure those behaviors reliably at scale. Representative papers are <span class="hz-paper-highlight-key">highlighted</span>.

<style>
.hz-paper-highlight-key{background:#fdf8d8;padding:1px 6px;border-radius:3px}
.hz-paper-list{display:flex;flex-direction:column;gap:10px;margin:18px 0 26px}
.hz-paper-row{display:flex;gap:20px;align-items:flex-start;padding:14px 16px;border-radius:8px;transition:background .15s ease}
.hz-paper-row.highlighted{background:#fdf8d8}
.hz-paper-media{flex:0 0 165px;width:165px;padding-top:2px}
.hz-paper-media a{display:block;border-radius:6px;overflow:hidden;border:1px solid #dce4ec;background:#fff;box-shadow:0 1px 4px rgba(15,23,42,.05)}
.hz-paper-media img{display:block;width:100%;height:auto;object-fit:contain;background:#fff}
.hz-paper-info{flex:1;min-width:0}
.hz-paper-title{display:inline-block;font-size:1.02rem;font-weight:700;line-height:1.35;color:#172a41;text-decoration:none;margin-bottom:3px}
.hz-paper-title:hover{color:#205988;text-decoration:underline}
.hz-paper-authors{font-size:.86rem;color:#334155;line-height:1.42}
.hz-paper-venue{font-size:.85rem;color:#3f4e63;font-style:italic;margin-bottom:4px}
.hz-paper-links{font-size:.84rem;color:#475569;margin-bottom:6px;line-height:1.5}
.hz-paper-links a{color:#1b4f79;font-weight:600;text-decoration:none}
.hz-paper-links a:hover{text-decoration:underline}
.hz-paper-desc{font-size:.865rem;line-height:1.56;color:#334155;margin:0}
@media(max-width:680px){
  .hz-paper-row{flex-direction:column;gap:12px;padding:12px}
  .hz-paper-media{flex:none;width:100%;max-width:260px}
}
</style>

<section class="hz-paper-list" aria-label="Research and selected work">
  <article class="hz-paper-row highlighted">
    <div class="hz-paper-media">
      <a href="{{ '/research/llm-labels-trust-reddit/demo/' | relative_url }}">
        <img src="{{ '/assets/img/research/llm-labels-trust-reddit-thumb.png' | relative_url }}" alt="Direction reversal rates across seven LLM output fields" width="640" height="572" loading="lazy">
      </a>
    </div>
    <div class="hz-paper-info">
      <a class="hz-paper-title" href="{{ '/research/llm-labels-trust-reddit/demo/' | relative_url }}">How LLM Labels Change Comparisons of Trust Discourse Across Reddit Communities</a>
      <div class="hz-paper-authors"><strong>Hong Zhan</strong></div>
      <div class="hz-paper-venue">Under review at PACM HCI (CSCW), 2026</div>
      <div class="hz-paper-links">
        <a href="{{ '/assets/pdf/llm-labels-trust-reddit.pdf' | relative_url }}" target="_blank" rel="noopener noreferrer">paper</a> /
        <a href="{{ '/research/llm-labels-trust-reddit/demo/' | relative_url }}">demo</a> /
        <a href="https://github.com/ivyhongzhan/llm-labels-trust-reddit" target="_blank" rel="noopener noreferrer">code</a> /
        <a href="https://doi.org/10.5281/zenodo.24649333" target="_blank" rel="noopener noreferrer">supplement</a>
      </div>
      <p class="hz-paper-desc">Audits a public archive of 230,567 Reddit posts across 39 subreddits labeled under seven OpenAI configurations against 2,633 human annotations. <em>Competence</em> ranks first inside 28 of 29 eligible subreddits under all seven configurations, yet 42.8% of 3,766 pairwise comparisons across communities flip direction when the output field changes.</p>
    </div>
  </article>

  <article class="hz-paper-row highlighted">
    <div class="hz-paper-media">
      <a href="{{ '/research/masters/' | relative_url }}">
        <img src="{{ '/assets/img/research/articulation-work-thumb.png' | relative_url }}" alt="Sources consulted across 55 firsthand information episodes" width="640" height="427" loading="lazy">
      </a>
    </div>
    <div class="hz-paper-info">
      <a class="hz-paper-title" href="{{ '/research/masters/' | relative_url }}">Making Information Actionable: Articulation Work Among Chinese Students at a UK University</a>
      <div class="hz-paper-authors"><strong>Hong Zhan</strong></div>
      <div class="hz-paper-venue">Under review at PACM HCI (CSCW), 2026</div>
      <div class="hz-paper-links">
        <a href="{{ '/assets/pdf/university-policy-articulation-work.pdf' | relative_url }}" target="_blank" rel="noopener noreferrer">paper</a> /
        <a href="{{ '/research/masters/' | relative_url }}">project page</a> /
        <a href="https://github.com/ivyhongzhan/msc-qualitative-analysis-toolkit" target="_blank" rel="noopener noreferrer">code</a> /
        <a href="https://github.com/ivyhongzhan/university-policy-articulation-work" target="_blank" rel="noopener noreferrer">supplement</a>
      </div>
      <p class="hz-paper-desc">Through 15 Mandarin interviews at a UK university (55 firsthand information episodes and 13 cautionary accounts coded in NVivo), this study separates credibility and case-specific applicability from task-level actionability and distinguishes individual from cooperative articulation work across Chinese social platforms, institutional documents, and peer networks.</p>
    </div>
  </article>

  <article class="hz-paper-row highlighted">
    <div class="hz-paper-media">
      <a href="{{ '/research/genai-trust/' | relative_url }}">
        <img src="{{ '/assets/img/research/pooled-shares-thumb.png' | relative_url }}" alt="Pooled and community distributions of trust and distrust across five technical Reddit communities" width="640" height="747" loading="lazy">
      </a>
    </div>
    <div class="hz-paper-info">
      <a class="hz-paper-title" href="{{ '/research/genai-trust/' | relative_url }}">Pooled Shares Mask Community Reversals in AI Trust Discourse on Reddit</a>
      <div class="hz-paper-authors"><strong>Hong Zhan</strong></div>
      <div class="hz-paper-venue">Under review at Journal of Computational Social Science, 2026</div>
      <div class="hz-paper-links">
        <a href="{{ '/assets/pdf/pooled-shares-trust-reddit.pdf' | relative_url }}" target="_blank" rel="noopener noreferrer">paper</a> /
        <a href="{{ '/research/genai-trust/' | relative_url }}">project page</a> /
        <a href="https://github.com/ivyhongzhan/genai-trust-reddit-analysis" target="_blank" rel="noopener noreferrer">code</a> /
        <a href="https://zenodo.org/records/23666151" target="_blank" rel="noopener noreferrer">supplement</a>
      </div>
      <p class="hz-paper-desc">Across 8,519 posts from five technical subreddits, <em>Neither</em> (41.7%) and <em>Trust</em> (40.0%) nearly tie when pooled because ChatGPTCoding accounts for 62.6% of the sample. Breaking the data out by community shows that <em>Trust</em> leads in programming and ChatGPTCoding while trailing by 12.2 to 22.5 percentage points in webdev, GitHub, and compsci.</p>
    </div>
  </article>

  <article class="hz-paper-row">
    <div class="hz-paper-media">
      <a href="{{ '/research/chatbot-credibility/' | relative_url }}">
        <img src="{{ '/assets/img/research/chatbot-credibility-thumb.png' | relative_url }}" alt="Mean absolute error reduction over the training median across GPT-3, ELIZA, and MIcha" width="640" height="427" loading="lazy">
      </a>
    </div>
    <div class="hz-paper-info">
      <a class="hz-paper-title" href="{{ '/research/chatbot-credibility/' | relative_url }}">Can User Messages Predict How Trustworthy or Credible a Chatbot Seems?</a>
      <div class="hz-paper-authors"><strong>Hong Zhan</strong></div>
      <div class="hz-paper-venue">Submitted to the AEJMC Southeast Colloquium, 2026</div>
      <div class="hz-paper-links">
        <a href="{{ '/assets/pdf/chatbot-credibility.pdf' | relative_url }}" target="_blank" rel="noopener noreferrer">paper</a> /
        <a href="{{ '/research/chatbot-credibility/' | relative_url }}">project page</a> /
        <a href="https://github.com/ivyhongzhan/chatbot-credibility/tree/main/code" target="_blank" rel="noopener noreferrer">code</a> /
        <a href="https://doi.org/10.5281/zenodo.25006127" target="_blank" rel="noopener noreferrer">supplement</a>
      </div>
      <p class="hz-paper-desc">Tests whether a user's own messages predict perceived chatbot trustworthiness or credibility across GPT-3 (<em>n</em> = 160), ELIZA (<em>n</em> = 150), and MIcha (<em>n</em> = 120). While text models beat the training median for perceived effectiveness, they rarely outperform a constant baseline for trustworthiness or credibility, and 27 of 30 coded GPT-3 chats contained no explicit expression of trust.</p>
    </div>
  </article>

  <article class="hz-paper-row">
    <div class="hz-paper-media">
      <a href="{{ '/research/ai-trust-verification/' | relative_url }}">
        <img src="{{ '/assets/img/research/ai-trust-verification-thumb.png' | relative_url }}" alt="AI Trust and Verification review workspace" width="640" height="418" loading="lazy">
      </a>
    </div>
    <div class="hz-paper-info">
      <a class="hz-paper-title" href="{{ '/research/ai-trust-verification/' | relative_url }}">AI Trust &amp; Verification Workspace</a>
      <div class="hz-paper-authors"><strong>Hong Zhan</strong></div>
      <div class="hz-paper-venue">Research Prototype &amp; Study Protocol, 2026</div>
      <div class="hz-paper-links">
        <a href="{{ '/research/ai-trust-verification/' | relative_url }}">project page</a> /
        <a href="https://ivyhongzhan.github.io/ai-trust-verification/" target="_blank" rel="noopener noreferrer">demo</a> /
        <a href="https://github.com/ivyhongzhan/ai-trust-verification" target="_blank" rel="noopener noreferrer">code</a>
      </div>
      <p class="hz-paper-desc">React and TypeScript prototype built from the Reddit audit findings for reviewing AI answers claim by claim with source scope notes and separate trust/doubt fields, paired with a randomized study protocol comparing structured verification against plain notes.</p>
    </div>
  </article>

  <article class="hz-paper-row">
    <div class="hz-paper-media">
      <a href="{{ '/research/recruitment-system/' | relative_url }}">
        <img src="{{ '/assets/img/research/recruitment-system-thumb.png' | relative_url }}" alt="Candidate screening pipeline workspace across six hiring stages" width="640" height="415" loading="lazy">
      </a>
    </div>
    <div class="hz-paper-info">
      <a class="hz-paper-title" href="{{ '/research/recruitment-system/' | relative_url }}">Screening Transparency and Human Review in Recruitment Systems</a>
      <div class="hz-paper-authors"><strong>Hong Zhan</strong></div>
      <div class="hz-paper-venue">Undergraduate Research, Wuchang University of Technology, 2020 to 2021 (Rebuilt 2026)</div>
      <div class="hz-paper-links">
        <a href="{{ '/research/recruitment-system/' | relative_url }}">project page</a> /
        <a href="{{ '/assets/recruitment-demo.html' | relative_url }}">demo</a> /
        <a href="https://github.com/ivyhongzhan/recruitment-management-system" target="_blank" rel="noopener noreferrer">code</a>
      </div>
      <p class="hz-paper-desc">Designed an application review interface showing screening criteria and missing fields, ran usability sessions with eight reviewers talking through their decisions to see where errors slipped past, and built the workflow across six hiring stages in Spring Boot and MySQL with automated tests.</p>
    </div>
  </article>
</section>

## Education

**[University of York](https://www.york.ac.uk/), United Kingdom**

MSc in Social Media and Management (with Merit) · 2022 to 2023

**[Wuchang University of Technology](https://www.wut.edu.cn/), China**

BEng in Computer Science and Technology · 2017 to 2021
