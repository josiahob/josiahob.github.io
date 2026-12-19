---
permalink: /
title: "Josiah Obeka"
description: "AI safety researcher and technical generalist working on AI-enabled cybersecurity, model security, and AI governance."
author_profile: false
portfolio: true
redirect_from:
  - /about/
  - /about.html
---

<p class="portfolio-tagline">{{ site.author.bio | escape }}</p>

I am an AI safety researcher and technical generalist with a background in cybersecurity. My research interest spans AI-enabled security, multiagent interaction and safety, security of AI models, and AI governance. I recently just completed the sentient futures AI safety fellowship where i worked on multi agent trust, focusing on domains like cybersecurity, commerce and healthcare.

I also build and run programs that help people do AI safety research and develop practical AI skills. I oversee operations, community building, and education programs as co-founder and COO of 1Talent Africa. I lead BASE Research’s Paper-to-Practice team. On my technical blog, [The Security Lens](https://hashnode.com/@josiahwrites), I write about topics in Security and AI.

Beyond my AI safety and Cybersecurity work, I co-host a podcast called *Still Figuring Tech Out*, where we discuss the world of emerging technology from a security perspective and also help early-career techies break into the field as we navigate it ourselves.

<nav class="portfolio-shortcuts" aria-label="Explore the portfolio">
  <a href="#selected-research">Research <span aria-hidden="true">→</span></a>
  <a href="{{ '/engagement/' | relative_url }}">Leadership <span aria-hidden="true">→</span></a>
  <a href="{{ '/governance/' | relative_url }}">Governance <span aria-hidden="true">→</span></a>
</nav>

## Selected research

<article class="portfolio-feature" aria-labelledby="agentic-experience-ux-criteria-for-trust-in-agent-to-agent-interaction">
  <h3 id="agentic-experience-ux-criteria-for-trust-in-agent-to-agent-interaction">Agentic Experience</h3>
  <p class="portfolio-subtitle">UX Criteria for Trust in Agent-to-Agent Interaction</p>
  <p class="portfolio-meta">Sentient Futures · Co-authored manuscript submitted to arXiv, December 2026</p>
  <p>How do AI agents maintain trust when they serve principals with competing goals?</p>
  <div class="portfolio-actions">
    <a class="portfolio-button" href="https://github.com/veripol/agentic_trust">View evaluation code</a>
  </div>
<details class="portfolio-disclosure">
  <summary>Explore project</summary>
  <div class="portfolio-details">
    <h4>My contribution</h4>
    <p>I led the technical work, building the multi-agent environment, scenarios, and deterministic evaluation harness end to end.</p>
    <h4>Evaluation</h4>
    <p>The study covered 35 goals across cybersecurity, healthcare, and commerce and ran 1,300 experiments. We used the results to examine where trust and contract failures arose and make the case for enforcing agent contracts within the system.</p>
  </div>
</details>
</article>

<details class="portfolio-disclosure">
  <summary>Safety evaluation of open-weight models</summary>
  <div class="portfolio-details">
    <p>I’m extending RAND’s proportional evaluation framework by checking coding reliability across ten model families and adding deployment timing as a dimension of the assessment. The manuscript is in final revision.</p>
  </div>
</details>

<details class="portfolio-disclosure">
  <summary>LLM judgment in security incident triage</summary>
  <div class="portfolio-details">
    <p>I’m developing a 32-cell factorial vignette evaluation to test how language models prioritize incidents when the evidence is incomplete. The design uses a CVSS-anchored scoring rubric to assess model judgments.</p>
  </div>
</details>

<details class="portfolio-disclosure">
  <summary>Machine learning for network intrusion detection</summary>
  <div class="portfolio-details">
    <p>I built an end-to-end MLOps pipeline on the UNSW-NB15 benchmark. It automates training and hyperparameter tuning across three ensemble models, masks sensitive fields, and serves predictions through a FastAPI endpoint.</p>
    <p><a href="https://github.com/josiahob/ML_Intrusion_Detection">Intrusion detection code</a></p>
  </div>
</details>

## Research leadership and operations

I lead a five-person team at **BASE Research**, where I design the Paper-to-Practice program and coordinate research sprints that help members extend existing AI security papers. As **co-founder and COO of 1Talent Africa**, I lead operations, talent outreach, and recurring education programs. Our in-person workshops have trained 80+ participants in practical AI skills.

[Program leadership and public engagement](/engagement/)

## Governance and technical writing

I submitted feedback to the European Commission’s consultation on draft EU AI Act guidelines for high-risk classification, including how practitioners should classify monitoring-only systems in critical infrastructure when manual or redundant fallback is unavailable. [Consultation and selected writing](/governance/)

## Background

I completed the AI Safety Fundamentals Fellowship run by MIT AI Alignment (MAIA), studying reward misspecification, AI control, and compute governance. At CyberPlural, I worked in cybersecurity governance, risk, and compliance, supporting risk assessments and remediation under ISO/IEC 27001 and PCI DSS.

[Email](mailto:josiahobeka1@gmail.com) · [LinkedIn](https://www.linkedin.com/in/josiah-obeka) · [GitHub](https://github.com/0xjobek) · [Technical blog](https://hashnode.com/@josiahwrites)
