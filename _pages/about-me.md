---
layout: portfolio
title: "About"
permalink: /about/
description: "About Xingye Zhang: systems engineering, reliable AI agents, applied data science, and research engineering."
nav: about
body_class: about-page
---
<link rel="stylesheet" href="{{ '/assets/css/portfolio-v2.css' | relative_url }}">

<header class="page-hero">
  <div class="shell">
    <p class="eyebrow">About</p>
    <h1>I start with what could go wrong.</h1>
    <p class="page-intro">A test can pass while the product still gets in someone’s way. I like finding that gap and turning it into a test the next version has to pass.</p>
  </div>
</header>

<section class="section compact">
  <div class="shell about-grid">
    <aside class="about-aside">
      <img src="{{ '/assets/images/xingye-hero.jpg' | relative_url }}" alt="Xingye Zhang standing outdoors beside Molly" width="1600" height="1269">
      <p>Xingye &amp; Molly · Philadelphia, Pennsylvania</p>
    </aside>
    <div class="prose">
      <h2>From statistics to agent systems</h2>
      <p>I’m a Systems Engineering M.S. student at the <strong>University of Pennsylvania</strong> with a Statistics and Economics background from the <strong>University of Connecticut</strong>. Statistics taught me to ask what the data can support. Building software added a second question: what happens if someone acts on the answer?</p>
      <p>That question led me to study agents with UConn researchers. As a co-first author on two studies, I integrated tool-call interception into a Python evaluation pipeline and compared decisions from identical starting states. It matters whether a safeguard stops an error and whether the agent finds a better way forward.</p>
      <p><a class="text-link" href="{{ '/work/agent-evaluation/#research' | relative_url }}">How I measure recovery →</a></p>

      <h2>Designing the handoff</h2>
      <p>For RolePilot, I chose which decisions to leave to an agent and which rules to enforce in software. I guided AI-assisted implementation and directed reliability tests. A rewrite can be useful, but it changes what the person approved.</p>
      <p><a class="text-link" href="{{ '/work/rolepilot/#approval' | relative_url }}">Try revising an approved draft →</a></p>
      <h2>Testing the product people actually use</h2>
      <p>On a course team building a multimodal meal log, I led product evaluation. A photo can show what’s on the table without telling you what someone ate. I designed a comparison using photos with and without written context, and guided the redesign of item-level confirmation.</p>
      <p>I bring the same habit to multi-agent workflows. Even when two reviewers agree, I check a claim against its source. After a change, I replay the failures that prompted it.</p>
      <p><a class="text-link" href="{{ '/work/#multimodal' | relative_url }}">See a correction example →</a></p>

      <h2>Earlier work</h2>
      <h3>University of Connecticut · Research Assistant</h3>
      <p>I integrated satellite imagery, OpenStreetMap building footprints, and UT-GLOBUS data for urban analysis. The work included spatial statistics, geospatial visualization, and an HPC/Slurm workflow for reprocessing building-level data across 413 major U.S. cities.</p>

      <h3>GBCS — SkyIT Services · Backend Developer Intern</h3>
      <p>I collaborated with frontend and backend engineers to ship a client application, developed and tested REST APIs with Express.js and Django REST, and supported a Firebase-to-MySQL migration through schema refinement and data-consistency checks.</p>

      <h3>Beijing QIANSHIDU Trade Co., Ltd. · Data Analyst</h3>
      <p>I analyzed more than 1 GB of two-year business data and developed a GPT-assisted demand-analysis workflow using SHAP and K-means. The goal was to understand differences in demand across markets.</p>

      <h2>What I value</h2>
      <p><strong>Reproducibility.</strong> A result should come with enough structure to be checked or rerun.</p>
      <p><strong>Human control.</strong> People should be able to see what will change, correct a detail and say no before the software acts.</p>
      <p><strong>Useful failure analysis.</strong> Negative results, blocked actions, stale state, and recovery paths often teach more than a polished demo.</p>

      <h2>Outside the work</h2>
      <p>I enjoy basketball, reading, writing, and spending time with Molly. Her corner of the site is intentionally personal—and stays separate from the professional portfolio.</p>
      <p><a class="text-link" href="{{ '/molly/' | relative_url }}">Meet Molly <span aria-hidden="true">→</span></a></p>
    </div>
  </div>
</section>

<section class="section">
  <div class="shell">
    <div class="cta-band">
      <p class="eyebrow">Get in touch</p>
      <h2>Research, applied AI, or data systems—I’d like to hear about it.</h2>
      <div class="hero-actions">
        <a class="button" href="mailto:azserein1016@outlook.com">Email me</a>
        <a class="button secondary" href="{{ '/resume/' | relative_url }}">View résumé</a>
      </div>
    </div>
  </div>
</section>
