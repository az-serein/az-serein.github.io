---
layout: portfolio
title: "RolePilot"
permalink: /work/rolepilot/
description: "A source-backed draft, a local preview and a human decision in a job-search assistant."
nav: work
body_class: case-page
---
<link rel="stylesheet" href="{{ '/assets/css/portfolio-v2.css' | relative_url }}">

<header class="case-hero">
  <div class="shell">
    <p class="eyebrow">RolePilot · AI product · Agent controls</p>
    <h1>What did you actually approve?</h1>
    <p class="case-intro">I set product direction for RolePilot, a job-search toolkit. I designed its approval controls, guided AI-assisted development and directed reliability testing. My rule: change the draft, and the old approval no longer applies.</p>
    <div class="flow-key">Draft A <span>→</span> Approve <span>→</span> Revise <span>→</span> Decide again</div>
    <div class="case-actions">
      <a class="button" href="#approval">Try the approval check ↓</a>
      <a class="text-link" href="#example">Follow one sentence ↓</a>
    </div>
  </div>
</header>
<div class="shell">
  <section class="case-section" id="approval">
    <div><p class="eyebrow">01 · Interactive example</p><h2>One decision, one draft.</h2></div>
    <div class="case-copy">
      <p>Approve A, then revise it. Upload needs separate approval. Nothing is saved or sent.</p>
      <div class="approval-demo">
        <div class="sim-label">Simulation · Fictional · Page only</div>
        <p class="prior" hidden><del>Approved A: I wrote a script to flag missing rows.</del></p>
        <p class="demo-label" id="draft-label">Draft A</p>
        <blockquote id="draft-sentence">I wrote a script <ins hidden>and ran it weekly </ins>to flag missing rows.</blockquote>
        <div class="demo-state" role="status" aria-atomic="true">
          <span class="decision ask">? Awaiting approval.</span>
          <span class="ask fresh" hidden>? Draft B needs a decision.</span>
          <span class="upload">Upload · Not authorized</span>
        </div>
        <div class="demo-actions" hidden>
          <button type="button" class="button" data-step>Approve draft A</button>
          <button type="button" class="text-link" data-restart>Start over</button>
        </div>
        <noscript>Approving A would cover only A. Revising it to say the check ran weekly would require fresh approval.</noscript>
      </div>
      <dl class="division"><div><dt>Software checks</dt><dd>Has the draft changed?</dd></div><div><dt>A person decides</dt><dd>Is the new wording supported?</dd></div></dl>
      <script>
        (() => {
          const demo = document.querySelector('.approval-demo');
          const next = demo.querySelector('[data-step]');
          const reset = demo.querySelector('[data-restart]');
          const states = [
            ['A', 'Awaiting approval.', 'Approve draft A'],
            ['A', 'Draft A approved for a local edit only.', 'Revise the sentence'],
            ['B', 'Draft changed. Approval for A no longer applies.', 'Approve draft B'],
            ['B', 'Draft B approved for a local edit only.', 'Start over']
          ];
          let step = 0;
          function show(index) {
            step = index;
            const [draft, status, action] = states[step];
            demo.querySelector('#draft-label').textContent = 'Draft ' + draft;
            demo.querySelector('.prior').hidden = draft === 'A';
            demo.querySelector('ins').hidden = draft === 'A';
            const decision = demo.querySelector('.decision');
            decision.className = 'decision ' + ['ask', 'pass', 'block', 'pass'][step];
            decision.textContent = ['? ', '✓ ', '⊘ ', '✓ '][step] + status;
            demo.querySelector('.fresh').hidden = step !== 2;
            next.textContent = action;
            reset.hidden = step === 0 || step === 3;
          }
          next.addEventListener('click', () => show((step + 1) % states.length));
          reset.addEventListener('click', () => { show(0); next.focus(); });
          show(0);
          demo.querySelector('.demo-actions').hidden = false;
        })();
      </script>
    </div>
  </section>
  <section class="case-section" id="example">
    <div><p class="eyebrow">02 · Fictional example</p><h2>Keep the work. Drop the guess.</h2></div>
    <div class="case-copy">
      <p><strong>Source note:</strong> “Every Friday, I ran a script I wrote to flag missing rows in three inventory files.”</p>
      <div class="notice"><strong>Unsupported draft:</strong> “Cut reporting time by 40%.”<br>As the reviewer, I’d remove the number. The note contains no timing measurement. Even “automated weekly checks” might imply the script ran on its own.</div>
      <p><strong>Grounded draft:</strong> “Wrote a script and ran it weekly to flag missing rows in three inventory files.”</p>
      <p>This is a fictional editorial decision, not a claim that the software caught the unsupported number.</p>
    </div>
  </section>
  <section class="case-section" id="current-proof">
    <div><p class="eyebrow">03 · System design</p><h2>Separate writing from acting.</h2></div>
    <div class="case-copy">
      <p>I separated the agent’s judgment from checks that should run the same way every time. In the public pilot (0.3.4, commit 1b382387), the host agent drafts from selected material. A local Node.js component checks the proposal and previews file changes without writing them. A person compares the draft against the source.</p>
      <div class="system-visual">
        <div class="system-node"><span>01 · Agent</span><strong>Propose a draft</strong></div>
        <div class="system-node"><span>02 · Software</span><strong>Check &amp; preview</strong></div>
        <div class="system-node"><span>03 · Person</span><strong>Approve a specific edit</strong></div>
      </div>
      <p>I directed regression testing for expired approvals, repeated actions and interrupted writes. A key question is whether a retry can reuse a decision the person made about a different edit.</p>
      <p>In the pilot, a receipt for a local save confirms only that write. It says nothing about whether an employer received the file.</p>
    </div>
  </section>
  <section class="case-section">
    <div><p class="eyebrow">04 · User control</p><h2>Where the pilot stops.</h2></div>
    <div class="case-copy">
      <p>Browser assistance is optional. The host needs separate permission to fill a visible form or upload a particular file. A site may save or transmit information before the final click.</p>
      <p><a class="text-link" href="https://github.com/az-serein/rolepilot/tree/1b382387179ba5a55523d394c472967bf754d529/rolepilot-pilot" target="_blank" rel="noopener noreferrer">Browse the pilot source on GitHub · 0.3.4 ↗<span class="sr"> (opens in a new tab)</span></a></p>
      <p>In version 0.3.4, the pilot stops for review. It does not make the final submission, send outreach messages, or request referrals.</p>
      <a class="text-link" href="https://github.com/az-serein/rolepilot/blob/1b382387179ba5a55523d394c472967bf754d529/rolepilot-pilot/README.md" target="_blank" rel="noopener noreferrer">Read the 0.3.4 documentation ↗<span class="sr"> (opens in a new tab)</span></a>
      <div class="case-actions">
        <a class="button" href="{{ '/work/agent-evaluation/' | relative_url }}">How I evaluate agents</a>
        <a class="button secondary" href="{{ '/work/' | relative_url }}">All selected work</a>
      </div>
    </div>
  </section>
</div>
