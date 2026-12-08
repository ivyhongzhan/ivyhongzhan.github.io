---
layout: academic-home
title: About
permalink: /
nav: false
description: Academic website of Hong (Ivy) Zhan — research in human–computer interaction, information science, and computational social science.
---

## About

Hi, I’m Ivy. I study AI, information systems, and human behavior. I hold an MSc in Social Media and Management from the University of York and a BEng in Computer Science and Technology. My work bridges computational analysis, qualitative inquiry, and interactive system design to understand how people evaluate and act on digital information and generative AI.

I currently have sole-authored manuscripts under review examining the measurement validity of LLM-based annotation, cross-community differences in AI-trust discourse, and international students’ collaborative information practices.

Before transitioning to research, I worked as a Strategy Analyst at TikTok Shop in London, modeling user behavior on a large-scale content-driven e-commerce platform using SQL, Python, and R. Earlier, I founded and led a 30-person recruitment operations company, where I independently designed and built its core Spring Boot/MySQL scheduling and workflow system supporting 3,000+ full-time placements and 100,000+ part-time shift matches. I have also volunteered in data and civic-tech roles with DataKind (London) and BetaNYC (New York).

## Research

My research sits at the intersection of human–computer interaction, information science, and computational social science. Specifically, I investigate how people form trust judgments around generative AI and online information, and how researchers can reliably measure these behaviors at scale. Representative work is <span class="hz-paper-highlight-key">highlighted</span>.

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
        <img src="{{ '/assets/img/research/llm-labels-trust-reddit-thumb.png' | relative_url }}" alt="Between-community direction reversal diagnostics across seven LLM output fields" width="640" height="572" loading="lazy">
      </a>
    </div>
    <div class="hz-paper-info">
      <a class="hz-paper-title" href="{{ '/research/llm-labels-trust-reddit/demo/' | relative_url }}">How LLM Labels Change Comparisons of Trust Discourse Across Reddit Communities</a>
      <div class="hz-paper-authors"><strong>Hong Zhan</strong></div>
      <div class="hz-paper-venue">Under review at PACM HCI (CSCW), 2026</div>
      <div class="hz-paper-links">
        <a href="{{ '/assets/pdf/llm-labels-trust-reddit.pdf' | relative_url }}" target="_blank" rel="noopener noreferrer">paper</a> /
        <a href="{{ '/research/llm-labels-trust-reddit/demo/' | relative_url }}">interactive demo</a> /
        <a href="https://github.com/ivyhongzhan/llm-labels-trust-reddit" target="_blank" rel="noopener noreferrer">code</a> /
        <a href="https://doi.org/10.5281/zenodo.24649333" target="_blank" rel="noopener noreferrer">supplement</a>
      </div>
      <p class="hz-paper-desc">Audits a two-stage archive of 230,567 Reddit posts across 39 subreddits and seven OpenAI configurations, showing that within-community leaders (<em>Competence</em> first in 28 of 29 subreddits) hold across models while 42.8% of 3,766 pairwise between-community comparisons reverse direction across output fields, alongside two-sided Stage 1 gating disagreement against 2,633 human-coded records.</p>
    </div>
  </article>

  <article class="hz-paper-row highlighted">
    <div class="hz-paper-media">
      <a href="{{ '/research/masters/' | relative_url }}">
        <img src="{{ '/assets/img/research/articulation-work-thumb.png' | relative_url }}" alt="Multi-source consultation across 55 first-hand information episodes" width="640" height="427" loading="lazy">
      </a>
    </div>
    <div class="hz-paper-info">
      <a class="hz-paper-title" href="{{ '/research/masters/' | relative_url }}">Making University Policies Actionable Through Collaborative Articulation Work Among Chinese International Students</a>
      <div class="hz-paper-authors"><strong>Hong Zhan</strong></div>
      <div class="hz-paper-venue">Under review at PACM HCI (CSCW), 2026</div>
      <div class="hz-paper-links">
        <a href="{{ '/research/masters/' | relative_url }}">project page</a> /
        <a href="https://github.com/ivyhongzhan/university-policy-articulation-work" target="_blank" rel="noopener noreferrer">materials</a> /
        <a href="https://github.com/ivyhongzhan/msc-qualitative-analysis-toolkit" target="_blank" rel="noopener noreferrer">analysis toolkit</a>
      </div>
      <p class="hz-paper-desc">Draws on 15 ethics-approved Mandarin interviews at a UK university (55 first-hand information episodes and 13 cautionary accounts coded in NVivo with member checking) to separate source credibility, personal applicability, and actionability across Chinese-language social platforms, institutional documents, and peer networks.</p>
    </div>
  </article>

  <article class="hz-paper-row highlighted">
    <div class="hz-paper-media">
      <a href="{{ '/research/genai-trust/' | relative_url }}">
        <img src="https://raw.githubusercontent.com/ivyhongzhan/genai-trust-reddit-analysis/main/figures/rq1_figure.png" alt="Pooled and community-specific distributions of trust and distrust across five technical Reddit communities" loading="lazy">
      </a>
    </div>
    <div class="hz-paper-info">
      <a class="hz-paper-title" href="{{ '/research/genai-trust/' | relative_url }}">Pooled Shares Mask Community Reversals in AI Trust Discourse on Reddit</a>
      <div class="hz-paper-authors"><strong>Hong Zhan</strong></div>
      <div class="hz-paper-venue">Under review at Journal of Computational Social Science, 2026</div>
      <div class="hz-paper-links">
        <a href="{{ '/research/genai-trust/' | relative_url }}">project page</a> /
        <a href="https://papers.ssrn.com/sol3/papers.cfm?abstract_id=7671698" target="_blank" rel="noopener noreferrer">SSRN</a> /
        <a href="https://github.com/ivyhongzhan/genai-trust-reddit-analysis" target="_blank" rel="noopener noreferrer">code</a> /
        <a href="https://zenodo.org/records/23666151" target="_blank" rel="noopener noreferrer">Zenodo</a>
      </div>
      <p class="hz-paper-desc">Across 8,519 canonical-label records from five technical Reddit communities (with ChatGPTCoding contributing 62.6%), pooled shares nearly tie between <em>Neither</em> (41.7%) and <em>Trust</em> (40.0%), but this ordering reverses in two of five communities (+7.4 pp in programming to &minus;22.5 pp in compsci; Cram&eacute;r&rsquo;s <em>V</em> = 0.073). In the separate dimensions archive (<em>N</em> = 4,964), <em>Competence</em> leads at 70.6%.</p>
    </div>
  </article>

  <article class="hz-paper-row">
    <div class="hz-paper-media">
      <a href="{{ '/research/ai-trust-verification/' | relative_url }}">
        <img src="{{ '/assets/img/research/ai-trust-verification-thumb.png' | relative_url }}" alt="AI Trust and Verification claim-by-claim review workspace" width="640" height="418" loading="lazy">
      </a>
    </div>
    <div class="hz-paper-info">
      <a class="hz-paper-title" href="{{ '/research/ai-trust-verification/' | relative_url }}">AI Trust &amp; Verification Workspace</a>
      <div class="hz-paper-authors"><strong>Hong Zhan</strong></div>
      <div class="hz-paper-venue">Research Prototype &amp; Experimental Study Protocol, 2026</div>
      <div class="hz-paper-links">
        <a href="{{ '/research/ai-trust-verification/' | relative_url }}">case study</a> /
        <a href="https://ivyhongzhan.github.io/ai-trust-verification/" target="_blank" rel="noopener noreferrer">live demo</a> /
        <a href="https://github.com/ivyhongzhan/ai-trust-verification" target="_blank" rel="noopener noreferrer">code</a>
      </div>
      <p class="hz-paper-desc">A React and TypeScript workspace motivated by the Reddit audit findings in which users review AI-generated claims one at a time, track source limitations, and record reasons to trust and distrust separately before acting, paired with a randomized study protocol comparing structured review with free-form notes (data collection not yet started).</p>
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
      <div class="hz-paper-venue">Undergraduate Research, Wuchang University of Technology, 2020–2021 (Rebuilt 2026)</div>
      <div class="hz-paper-links">
        <a href="{{ '/research/recruitment-system/' | relative_url }}">case study</a> /
        <a href="{{ '/assets/recruitment-demo.html' | relative_url }}">live demo</a> /
        <a href="https://github.com/ivyhongzhan/recruitment-management-system" target="_blank" rel="noopener noreferrer">code</a>
      </div>
      <p class="hz-paper-desc">Designed a candidate-review interface with explicit screening criteria and missing-field indicators, tested in think-aloud usability sessions (<em>N</em> = 8) whether structured cues help reviewers catch missing information and rule-matching errors, and implemented the six-stage workflow in Spring Boot and MySQL with automated tests.</p>
    </div>
  </article>
</section>

## Education

**[University of York](https://www.york.ac.uk/), United Kingdom**

MSc in Social Media and Management (with Merit) · 2022–2023

**[Wuchang University of Technology](https://www.wut.edu.cn/), China**

BEng in Computer Science and Technology · 2017–2021
