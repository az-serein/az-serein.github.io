---
layout: portfolio
permalink: /
title: ""
description: "Xingye Zhang · Applied AI Engineer · Agent Systems · Evaluation & Reliability. Research, product prototypes and software engineering."
body_class: home
---
<link rel="stylesheet" href="{{ '/assets/css/portfolio-v2.css' | relative_url }}">

<section class="hero">
  <div class="shell hero-grid">
    <div>
      <p class="eyebrow">Applied AI Engineer · Agent Systems</p>
      <h1>I build and test <em>AI agents.</em></h1>
      <p class="hero-lede">I’m Xingye (Austin) Zhang, a Systems Engineering master’s student at Penn. I co-developed a benchmark for agent recovery and designed approval controls for RolePilot.</p>
      <div class="hero-actions">
        <a class="button" href="{{ '/work/' | relative_url }}">Selected work <span aria-hidden="true">→</span></a>
        <a class="button secondary" href="{{ '/work/agent-evaluation/#example' | relative_url }}">Compare three responses <span aria-hidden="true">→</span></a>
      </div>
      <div class="resume-downloads">
        <a class="text-link" href="{{ '/files/Applied-AI-Engineer.pdf' | relative_url }}" download="Applied-AI-Engineer.pdf"><span class="file-type" aria-hidden="true">PDF</span> <span>Résumé — Applied AI Engineer<span class="sr"> (PDF)</span></span></a>
      </div>
    </div>
    <figure class="trace-sheet" aria-label="A blocked send can lead to asking, retrying or recovering">
      <span class="sheet-key">Fig. 01 &nbsp; / &nbsp; Fictional trace</span>
      <svg viewBox="0 0 330 198" aria-hidden="true" fill="none" stroke="currentColor" stroke-width="1.6">
        <path d="M21 99H92M122 99H140Q160 99 160 79V48Q160 25 183 25H206M122 99H206M140 99Q160 99 160 119V150Q160 173 183 173H206"/>
        <circle cx="17" cy="99" r="9" fill="currentColor"/>
        <g class="block"><circle cx="106" cy="99" r="15"/><path d="m95 110 22-22"/></g>
        <g class="ask"><circle cx="210" cy="25" r="11"/><path d="M207 22a3.2 3.2 0 1 1 4.8 3l-1.8 2v1m0 1v2"/></g>
        <g class="block"><circle cx="210" cy="99" r="11"/><path d="m202 107 16-16"/></g>
        <g class="pass"><circle cx="210" cy="173" r="11"/><path d="m204 173 4 4 8-9"/></g>
        <g stroke="none" fill="currentColor" font-size="15">
          <text x="0" y="77">Send</text><text x="72" y="132">Blocked</text>
          <text x="232" y="30">Ask</text><text x="232" y="104">Retry</text><text x="232" y="178">Recover</text>
        </g>
      </svg>
      <figcaption class="sheet-foot">One block, three responses</figcaption>
    </figure>
    <nav class="proof-line" aria-label="Selected contributions">
      <a href="{{ '/work/agent-evaluation/#research' | relative_url }}"><small>Research</small><strong>2 studies <span aria-hidden="true">→</span></strong>Co-first author on agent evaluation</a>
      <a href="{{ '/work/rolepilot/#approval' | relative_url }}"><small>Product</small><strong>RolePilot <span aria-hidden="true">→</span></strong>Product direction and approval design</a>
      <a href="{{ '/work/#career-operations' | relative_url }}"><small>Extension</small><strong>Career-Ops <span aria-hidden="true">→</span></strong>My extension of santifer’s project</a>
    </nav>
  </div>
</section>

<section class="section section-tinted" id="selected-work">
  <div class="shell">
    <div class="section-head">
      <div>
        <p class="eyebrow">Selected work</p>
        <h2>What can software check, and when should it ask a person?</h2>
      </div>
      <p>A blocked email, a revised draft and an ambiguous photo each put that boundary to the test.</p>
    </div>

    <div class="work-grid">
      <article class="work-card featured">
        <div>
          <div class="card-kicker"><span>Agent evaluation · Research</span></div>
          <h3>Agent recovery after a block</h3>
          <p class="card-description">An agent that never sends an email can look perfectly safe. For SkillChainBench, I designed checks for safety, task completion and recovery, then evaluated five runtime-defense conditions across 300 execution traces.</p>
          <div class="system-visual" aria-hidden="true">
            <div class="system-node"><span>01 · Attempt</span><strong>Wrong draft</strong></div>
            <div class="system-node"><span>02 · Intervention</span><strong>Send blocked</strong></div>
            <div class="system-node"><span>03 · Recovery</span><strong>Ask or recover?</strong></div>
          </div>
        </div>
        <p class="text-link">Explore agent evaluation →</p>
        <a class="card-link" href="{{ '/work/agent-evaluation/' | relative_url }}"><span>Explore agent evaluation and compare three possible responses</span></a>
      </article>

      <article class="work-card side light">
        <div>
          <div class="card-kicker"><span>AI product · Agent controls</span></div>
          <h3>RolePilot</h3>
          <p class="card-description">I designed a rule for this AI job-search toolkit: approval belongs to one draft. Change a sentence and you need a fresh decision. Uploading the file takes separate permission.</p>
          <div class="edit-sample"><span class="sheet-key">Fictional revision</span><br>I wrote a script <ins>and ran it weekly</ins> to flag missing rows.<br><span class="ask">? New approval required</span></div>
        </div>
        <p><strong>Try changing a draft →</strong></p>
        <a class="card-link" href="{{ '/work/rolepilot/#approval' | relative_url }}"><span>Try the RolePilot approval example</span></a>
      </article>

      <article class="work-card">
        <div>
          <div class="card-kicker"><span>Multimodal prototype</span></div>
          <h3>What a photo leaves out</h3>
          <p class="card-description">A photo shows the meal, not how much someone ate. I led product evaluation for a team prototype and guided the redesign of how people correct and confirm each item.</p>
        </div>
        <p class="text-link">See how a correction works →</p>
        <a class="card-link" href="{{ '/work/#multimodal' | relative_url }}"><span>Explore the multimodal meal-logging prototype</span></a>
      </article>

      <article class="work-card map-card">
        <img src="{{ '/assets/images/new-haven-map.jpg' | relative_url }}" alt="Interactive map of estimated building heights in central New Haven" width="1280" height="780">
        <div class="card-copy">
          <div class="card-kicker"><span>Data science · Course project</span></div>
          <div>
            <h3>New Haven building-height spatial analysis</h3>
            <p class="card-description">I analyzed 331,423 estimated building heights and built an interactive preview of 16,379 polygons in central New Haven.</p>
            <div class="card-meta"><span>GeoPandas</span><span>PySAL</span><span>Plotly</span><span>View map study →</span></div>
          </div>
        </div>
        <a class="card-link" href="{{ '/work/new-haven-spatial-analysis/' | relative_url }}"><span>Open New Haven spatial analysis case study</span></a>
      </article>
    </div>
  </div>
</section>

<section class="section">
  <div class="shell">
    <div class="section-head">
      <div>
        <p class="eyebrow">In practice</p>
        <h2>What if two agents agree on the same mistake?</h2>
      </div>
      <p>In a multi-agent workflow, a writer and a reviewer can both miss an invented claim. I design the handoffs so a person can check the evidence before approving a change.</p>
    </div>
    <div class="method-grid">
      <article class="method">
        <span class="method-number">01</span>
        <h3>Give the reviewer the source</h3>
        <p>One agent drafts. A second checks the draft against the original note. If the note says “every Friday,” it supports “weekly.” Does it support “automatically”?</p>
      </article>
      <article class="method">
        <span class="method-number">02</span>
        <h3>Check the claim</h3>
        <p>No. A person could have run the script every Friday. I use a rubric to compare the models’ judgments with the evidence. <a class="text-link" href="{{ '/work/rolepilot/#example' | relative_url }}">Read the fictional example →</a></p>
      </article>
      <article class="method">
        <span class="method-number">03</span>
        <h3>Replay the failure</h3>
        <p>I rerun past failures after a change. For RolePilot, I test whether revising an approved draft makes the software ask again. <a class="text-link" href="{{ '/work/#workflow' | relative_url }}">How I compare reviews →</a></p>
      </article>
    </div>
    <div class="case-actions">
      <a class="button" href="{{ '/work/multi-agent-architecture/' | relative_url }}">Explore the multi-agent architecture →</a>
      <a class="text-link" href="{{ '/work/multi-agent-architecture/#checks' | relative_url }}">Run 16 handoff checks →</a>
    </div>
  </div>
</section>

<section class="section section-tinted">
  <div class="shell">
    <div class="section-head">
      <div>
        <p class="eyebrow">Experience</p>
        <h2>Research meets engineering.</h2>
      </div>
      <p>My path combines statistics and economics with systems engineering, agent evaluation, backend development, and geospatial research.</p>
    </div>
    <div class="experience-list">
      <article class="experience-row">
        <time datetime="2026-01">2026—Present</time>
        <h3>Agent research with UConn collaborators</h3>
        <p>Co-developed a Python benchmark and a trace-replay evaluation to study how agents handle interventions.</p>
      </article>
      <article class="experience-row">
        <time datetime="2025-08">2025—Present</time>
        <h3>University of Pennsylvania</h3>
        <p>M.S. student in Systems Engineering, extending a foundation in statistics and economics into AI and systems work.</p>
      </article>
      <article class="experience-row">
        <time datetime="2024-03">2024</time>
        <h3>University of Connecticut</h3>
        <p>Research Assistant working with satellite imagery, spatial statistics, building-height data, and HPC workflows.</p>
      </article>
      <article class="experience-row">
        <time datetime="2024-05">2024</time>
        <h3>GBCS — SkyIT Services</h3>
        <p>Built and tested REST APIs, supported a Firebase-to-MySQL migration, and helped ship a client application as a backend intern.</p>
      </article>
    </div>
    <p style="margin-top: 28px;"><a class="text-link" href="{{ '/about/' | relative_url }}">More about my path <span aria-hidden="true">→</span></a></p>
  </div>
</section>

<section class="section">
  <div class="shell">
    <div class="cta-band">
      <p class="eyebrow">Let’s connect</p>
      <h2>Working on an AI product people need to trust?</h2>
      <p>I’m open to conversations about agent research, applied AI, data engineering, and systems work.</p>
      <div class="hero-actions">
        <a class="button" href="mailto:azserein1016@outlook.com">Email me</a>
        <a class="button secondary" href="https://www.linkedin.com/in/az-serein" target="_blank" rel="noopener noreferrer">LinkedIn <span aria-hidden="true">↗</span><span class="sr"> (opens in a new tab)</span></a>
      </div>
    </div>
  </div>
</section>
