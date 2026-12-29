---
layout: portfolio
title: "Résumé"
permalink: /resume/
description: "Résumé of Xingye Zhang, Systems Engineering M.S. student working on reliable AI agents and applied data systems."
nav: resume
body_class: resume-page
---
<link rel="stylesheet" href="{{ '/assets/css/portfolio-v2.css' | relative_url }}">

<header class="page-hero">
  <div class="shell">
    <h1>Résumé</h1>
    <p class="page-intro">I design agent workflows, build evaluation pipelines and test what happens when a tool call fails or a person changes their mind.</p>
    <div class="resume-downloads">
      <a class="text-link" href="{{ '/files/Applied-AI-Engineer.pdf' | relative_url }}" download="Applied-AI-Engineer.pdf"><span class="file-type" aria-hidden="true">PDF</span> <span>Applied AI Engineer<span class="sr"> résumé (PDF)</span><small>Agent systems and product engineering</small></span></a>
      <a class="text-link" href="{{ '/files/AI-Evaluation-and-Reliability-Engineer.pdf' | relative_url }}" download="AI-Evaluation-and-Reliability-Engineer.pdf"><span class="file-type" aria-hidden="true">PDF</span> <span>AI Evaluation &amp; Reliability Engineer<span class="sr"> résumé (PDF)</span><small>Benchmarks, traces and failure analysis</small></span></a>
    </div>
    <div class="resume-actions">
      <a class="button secondary" href="#research">Research &amp; experience <span aria-hidden="true">↓</span></a>
      <a class="button secondary" href="mailto:azserein1016@outlook.com">Email me</a>
    </div>
  </div>
</header>

<section class="section compact">
  <div class="shell resume-layout">
    <aside class="resume-sidebar">
      <h2>AI &amp; evaluation</h2>
      <div class="skill-cloud">
        <span class="tag">Python</span><span class="tag">LLM APIs</span><span class="tag">Agent evaluation</span><span class="tag">Benchmark design</span><span class="tag">Trace analysis</span><span class="tag">Tool calling</span><span class="tag">LLM-as-a-judge</span><span class="tag">Human evaluation</span><span class="tag">RAG</span><span class="tag">Embeddings</span><span class="tag">PyTorch</span>
      </div>
      <h2>Software &amp; data</h2>
      <div class="skill-cloud">
        <span class="tag">JavaScript</span><span class="tag">REST APIs</span><span class="tag">Express.js</span><span class="tag">Django REST</span><span class="tag">Postman</span><span class="tag">SQL</span><span class="tag">MySQL</span><span class="tag">PySpark</span><span class="tag">R</span><span class="tag">GeoPandas</span><span class="tag">HPC / Slurm</span><span class="tag">Git</span>
      </div>
      <h2>Product &amp; systems</h2>
      <div class="skill-cloud">
        <span class="tag">Prototyping</span><span class="tag">Multi-agent workflows</span><span class="tag">Workflow automation</span><span class="tag">Human-in-the-loop design</span><span class="tag">Regression testing</span><span class="tag">Failure analysis</span><span class="tag">Playwright</span>
      </div>
    </aside>

    <div>
      <section class="resume-entry">
        <h2>Profile</h2>
        <p>Systems Engineering M.S. student at the University of Pennsylvania with a background in Statistics and Economics. Co-first author on two agent studies. My engineering work spans AI-assisted product development, backend APIs and data pipelines.</p>
      </section>

      <section class="resume-entry">
        <h2>Education</h2>
        <h3>University of Pennsylvania</h3>
        <p class="meta">M.S. in Systems Engineering · 2025—Present · Philadelphia, PA</p>
        <p>Coursework includes applied machine learning, optimization, big data analytics, simulation, feedback control, statistics for data science, and time-series machine learning.</p>
        <h3>University of Connecticut</h3>
        <p class="meta">B.A. in Statistics and Economics · 2020—2024 · GPA 3.88 / 4.00</p>
      </section>

      <section class="resume-entry">
        <h2 id="research">Research &amp; Experience</h2>
        <h3>AI Agent Systems Research Collaboration with UConn Researchers</h3>
        <p class="meta">Research and Engineering Contributor · January 2026—Present</p>
        <ul>
          <li>Co-first author of <em>SkillChainBench</em> and <em>Continuation-Consistent Replay for Closed-Loop Agent Control</em>. <a class="text-link" href="{{ '/work/agent-evaluation/#research' | relative_url }}">Research and contributions →</a></li>
          <li><strong>SkillChainBench.</strong> Co-developed a Python evaluation pipeline and a benchmark for tool-using agents spanning 60 episodes in five task families. Designed checks for safety, task completion, feedback after a block and recovery.</li>
          <li>Integrated LLM APIs and runtime tool-call interception. Evaluated five runtime-defense conditions and analyzed 300 execution traces. Performed a clean-seed leakage audit and contributed to automated trace auditing.</li>
          <li><strong>Continuation-Consistent Replay.</strong> Compared decisions across 10,933 shared states by changing the evaluation target while holding each starting point fixed. Co-developed a separate closed-loop replay evaluation on 114 matched telecom tasks.</li>
        </ul>

        <h3>University of Connecticut, Department of Statistics</h3>
        <p class="meta">Research Assistant · March—December 2024</p>
        <ul>
          <li>Integrated satellite imagery, OpenStreetMap footprints, and UT-GLOBUS data for city- and building-scale analysis.</li>
          <li>Applied spatial statistics and geospatial visualization; built an HPC/Slurm workflow for 413 major U.S. cities.</li>
        </ul>

        <h3>GBCS — SkyIT Services</h3>
        <p class="meta">Backend Developer Intern · May—August 2024</p>
        <ul>
          <li>Collaborated with frontend and backend engineers to deliver and release a client application.</li>
          <li>Developed, tested, optimized, and maintained REST APIs with Express.js and Django REST, using Postman for endpoint validation.</li>
          <li>Supported a Firebase-to-MySQL migration through schema refinement and consistency checks.</li>
        </ul>

        <h3>Beijing QIANSHIDU Trade Co., Ltd.</h3>
        <p class="meta">Data Analyst and Market Research Associate · January—May 2024</p>
        <ul>
          <li>Analyzed more than 1 GB of two-year business data and developed a GPT-based demand-forecasting workflow using SHAP and K-means.</li>
          <li>Compared demand across markets to inform product allocation.</li>
          <li>Represented the company at Vision Expo 2024 in New York City.</li>
        </ul>
      </section>

      <section class="resume-entry">
        <h2>Selected Projects</h2>
        <h3><a class="text-link" href="{{ '/work/rolepilot/' | relative_url }}">RolePilot →</a></h3>
        <p>Set product direction and guided AI-assisted development. Designed separate approvals for local edits and uploads. An agent proposes an edit, a local Node.js component previews it, and each revision needs fresh approval. Directed regression testing for expired approvals, duplicate actions and interrupted writes.</p>
        <h3><a class="text-link" href="{{ '/work/#workflow' | relative_url }}">Agent workflow evaluation →</a></h3>
        <p>Designed multi-agent workflows with structured checks, human review and failure recovery. Directed a controlled comparison of review strategies on synthetic tasks, using a model judge, a rubric and token usage to assess tradeoffs.</p>
        <h3><a class="text-link" href="{{ '/work/#career-operations' | relative_url }}">Career-Ops extension →</a></h3>
        <p>Extended santifer’s open-source Career-Ops project with explicit workflow state, evidence-linked résumé selection and browser form checks.</p>
        <h3><a class="text-link" href="{{ '/work/#multimodal' | relative_url }}">Multimodal meal logging →</a></h3>
        <p>Led product evaluation for a course team prototype. Designed a comparison of photos alone versus photos with written context and guided development of item-level corrections and confirmation before saving.</p>
        <h3><a class="text-link" href="{{ '/work/#ml-systems' | relative_url }}">Machine learning and data systems →</a></h3>
        <p>Coursework included an end-to-end RAG pipeline, Hugging Face question answering, PyTorch transfer learning and Spark SQL.</p>
        <h3><a class="text-link" href="{{ '/work/new-haven-spatial-analysis/' | relative_url }}">New Haven Spatial Analysis →</a></h3>
        <p>STAT 4845 course project. Analyzed and visualized 331,423 estimated UT-GLOBUS building heights using GeoPandas, PySAL, Plotly, and Quarto.</p>
        <h3>NYC Rodent Inspection Analysis</h3>
        <p>Built geospatial visualizations in a course project using public data and statistical modeling. The visualizations were presented to the NYC Open Data team.</p>
        <h3>NBA Salary Prediction</h3>
        <p>Feature engineering, cross-validation, Bayesian optimization, and ensembling across four machine-learning models.</p>
      </section>
    </div>
  </div>
</section>
