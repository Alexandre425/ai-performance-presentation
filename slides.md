---
theme: default
title: AI, performance, and scientific software
info: A ten-minute presentation based on the project report.
aspectRatio: 16/9
transition: fade
---

<div class="title-grid">
<div>
<div class="eyebrow">AI for scientific research · 2026/27</div>
<h1>Can AI help scientific software run faster?</h1>
<div class="rule"></div>
<p class="sub">A pilot study in measurement, optimization, and human judgment.</p>
</div>
<div class="title-art">
<svg viewBox="0 0 340 240" role="img" aria-label="A measured point below a performance ceiling">
  <path d="M35 190H310M35 190V25" stroke="#708f8b" stroke-width="2" fill="none"/>
  <path d="M48 174L178 60H296" stroke="#a7e4c4" stroke-width="5" fill="none" stroke-linecap="round" stroke-linejoin="round"/>
  <path d="M145 145L145 90" stroke="#f3cb7c" stroke-width="2" stroke-dasharray="5 5"/>
  <circle cx="145" cy="145" r="9" fill="#f3cb7c"/>
  <text x="184" y="46" fill="#a7e4c4" font-size="14">hardware limit</text>
  <text x="160" y="151" fill="#e9eee9" font-size="14">software today</text>
  <text x="35" y="220" fill="#a9bbb7" font-size="12">A map, not a promise</text>
</svg>
</div>
</div>
<div class="foot"><span>Artificial Intelligence for Scientific Research</span><span>01 / 10</span></div>

<!--
45 seconds. Scientific programs help researchers model phenomena, but they can take a long time to run. My doctoral research studies how measurements can guide changes to software and, eventually, hardware design. Here I ask whether AI agents can help prepare and test those changes on unfamiliar programs. The important question is not just whether a program gets faster. It is whether the evidence is reliable enough for a researcher to use.
-->

---

<div class="eyebrow">The problem</div>
<h1>Finding the slow part takes work</h1>
<p class="sub">A program is a sequence of many different tasks.</p>
<div class="cols">
<div class="card"><div class="pill">The researcher</div><h3>Find and measure</h3><p>Identify the expensive work.<br>Choose what to measure.<br>Check that results stay correct.</p></div>
<div class="card"><div class="pill">The challenge</div><h3>Unfamiliar software</h3><p>Large codebases hide the important work. Measurements need careful setup.</p></div>
</div>
<div class="band">Can an AI agent prepare these experiments and test possible improvements?</div>
<div class="foot"><span>Research question</span><span>02 / 10</span></div>

<!--
55 seconds. A scientific application contains many steps, but some take much more time than others. Researchers call an expensive calculation a kernel. Before improving it, we must find it, mark it for measurement, and make sure those edits do not change the answer. That setup is particularly demanding in unfamiliar code. The research question is whether an AI agent can automate this preparation and test changes while keeping evidence that can support later decisions.
-->

---

<div class="eyebrow">A simple model</div>
<h1>Is the limit calculation or data?</h1>
<p class="sub">A processor must fetch data before it can calculate.</p>
<div class="cols">
<div class="card"><div class="big">01</div><h3>Data delivery</h3><p>Moving numbers from memory can limit the speed of a calculation.</p></div>
<div class="card"><div class="big">02</div><h3>Calculation</h3><p>The processor can also reach the limit of how fast it performs arithmetic.</p></div>
</div>
<div class="band">A roofline model compares measured work with these hardware limits.</div>
<div class="foot"><span>Based on the cache-aware roofline model · Ilic et al., 2014</span><span>03 / 10</span></div>

<!--
60 seconds. Imagine a kitchen: a cook needs ingredients as well as time to prepare them. A processor similarly needs data and calculation capacity. Sometimes data arrives too slowly; sometimes arithmetic itself is the limit. The cache-aware roofline model compares an application's measured performance with hardware limits for calculation and different levels of memory. It helps suggest where an improvement might matter. The model is a guide, not proof that a particular change will work.
-->

---

<div class="eyebrow">The workflow</div>
<h1>The agent works in a measured loop</h1>
<p class="sub">An AI agent is a language model that can use tools.</p>
<div class="flow">
<div class="step"><div class="num">01 / BASELINE</div><h3>Measure</h3><p>Time the original program and check its answer.</p></div><div class="arrow">→</div>
<div class="step"><div class="num">02 / PROFILE</div><h3>Locate</h3><p>Mark expensive work and compare it with hardware limits.</p></div><div class="arrow">→</div>
<div class="step"><div class="num">03 / CHANGE</div><h3>Propose</h3><p>Explain a possible improvement before editing code.</p></div><div class="arrow">→</div>
<div class="step"><div class="num">04 / TEST</div><h3>Compare</h3><p>Repeat the timing and correctness checks.</p></div>
</div>
<p class="caption">A written procedure sets the rules. A researcher reviews the evidence.</p>
<div class="foot"><span>AI-assisted optimization</span><span>04 / 10</span></div>

<!--
65 seconds. An AI agent combines a language model with tools that read and change code and run commands. It follows a written experimental procedure. First it establishes the original timing and a correctness check. It marks important calculations and compares their measurements with a compatible hardware benchmark. It proposes a change with a reason before editing. Finally it checks the answer and repeats the timing under matched conditions. If a valid roofline comparison is unavailable, the procedure says to stop rather than invent a diagnosis. The researcher remains responsible for review.
-->

---

<div class="eyebrow">The pilot</div>
<h1>Nine applications. Twenty-seven attempts.</h1>
<p class="sub">Three proposed changes per application.</p>
<div class="cols">
<div class="card"><div class="big">9</div><h3>Scientific applications</h3><p>Weather grids, wave simulations, fluid flow, images, and molecular motion.</p></div>
<div class="card"><div class="big">27</div><h3>Measured attempts</h3><p>Compare execution time and numerical checks with a reference.</p></div>
</div>
<p class="caption">Mostly small CPU workloads on one shared workstation. Results apply to the tested inputs and checks.</p>
<div class="foot"><span>Study design</span><span>05 / 10</span></div>

<!--
60 seconds. The pilot covered nine existing scientific applications. They include weather data processing, wave and fluid simulation, image processing, and molecular dynamics. The agent made three optimization attempts per application. Each attempt had a reference timing and a numerical check, although checks differed in how much of the answer they covered. Most tests used small CPU workloads on one shared workstation. These are exploratory results for the tested conditions, not universal claims about the applications.
-->

---

<div class="eyebrow">Results</div>
<h1>Faster is possible. Not every change works.</h1>
<p class="sub">The pilot kept different kinds of outcomes.</p>
<div class="cols">
<div class="card"><div class="pill">Performance</div><h3>Some changes ran faster</h3><p>Others ran slower or produced an inconclusive result.</p></div>
<div class="card"><div class="big">2</div><h3>Failed a numerical check</h3><p>A faster timing alone cannot establish a valid improvement.</p></div>
</div>
<div class="band">A failed check prevents acceptance, even when a timing improves.</div>
<p class="caption">Timings and checks vary by application and measurement scope.</p>
<div class="foot"><span>Report · Results</span><span>06 / 10</span></div>

<!--
65 seconds. Some attempts ran faster, while others ran slower or produced inconclusive results. Two attempts failed a numerical check. A faster timing alone is not enough: a candidate that fails a check is not accepted as an improvement. The test scope differs across applications, so these results do not measure a universal success rate. There is also a reporting issue: the detailed inventory and the results summary give different counts for the performance outcomes. I therefore avoid presenting those counts until they are reconciled.
-->

---

<div class="eyebrow">A closer look</div>
<h1>A fast part is not the whole program</h1>
<p class="sub">gprMax · one tested radar simulation</p>
<div class="split">
<div>
<div class="bar-label"><span>Field update</span><span>132 → 98 ms</span></div>
<div class="bar-track"><div class="bar" style="width: 100%"></div></div>
<div class="bar-track"><div class="bar after" style="width: 74%"></div></div>
<div class="bar-label"><span>Whole process</span><span>1.13 → 1.11 s</span></div>
<div class="bar-track"><div class="bar" style="width: 100%"></div></div>
<div class="bar-track"><div class="bar after" style="width: 98%"></div></div>
<div class="tiny">Each pair uses its own scale. Mint: before · yellow: after.</div>
</div>
<div class="card"><div class="big">−26%</div><h3>Inside the update</h3><p>The total runtime changed much less because other work, including startup, still took time.</p></div>
</div>
<div class="foot"><span>Report · Results · rounded timings</span><span>07 / 10</span></div>

<!--
65 seconds. This example separates a calculation from the whole process. In gprMax, the measured electric field update fell from 132 to 98 milliseconds, about a 26 percent reduction. But the median time for the full process moved from 1.13 to 1.11 seconds. Startup and other work still took time. The two pairs of bars use separate scales, so they show the proportional change within each scope, not the share of total runtime. This is why the measurement scope matters as much as the speedup.
-->

---

<div class="eyebrow">What the model missed</div>
<h1>Closer to the roof ≠ faster</h1>
<p class="sub">Pi2 · one tested image filter</p>
<div class="cols">
<div class="card"><div class="pill">Less total work</div><div class="big">336 → 133 <span style="font-size:20px">ms</span></div><h3>Faster filter</h3><p>Its position relative to the roof stayed approximately the same.</p></div>
<div class="card"><div class="pill">Closer to the roof</div><div class="big">336 → 390 <span style="font-size:20px">ms</span></div><h3>Slower filter</h3><p>Better use of the hardware limit did not reduce runtime.</p></div>
</div>
<p class="caption">The model helps form hypotheses. Timings and correctness checks decide the outcome.</p>
<div class="foot"><span>Report · Results · instrumented filter medians</span><span>08 / 10</span></div>

<!--
65 seconds. The roofline is useful but incomplete. In the Pi2 image filter, copying each line into a padded buffer reduced the measured filter time from about 336 to 133 milliseconds. Its roofline point remained roughly in the same position. Another change moved closer to the roof but increased filter time to about 390 milliseconds. Better utilization is not the same as less total work. The model helps identify questions, while repeated timings and numerical checks determine whether a candidate actually helps.
-->

---

<div class="eyebrow">Trust and limitations</div>
<h1>Evidence needs a human owner</h1>
<div class="split">
<div class="list">
<div class="list-item"><span class="dot"></span><span>Keep failed and inconclusive results.</span></div>
<div class="list-item"><span class="dot"></span><span>Save source changes, settings, and measurements.</span></div>
<div class="list-item"><span class="dot"></span><span>Review code, checks, and license terms.</span></div>
<div class="list-item"><span class="dot"></span><span>Disclose AI use and retain human responsibility.</span></div>
</div>
<div class="card"><div class="pill">Limits of this pilot</div><h3>Speed is not yet a measured productivity gain</h3><p>The manual comparison is an estimate. Short runs and a shared machine add timing noise. Not every reported measurement was independently rechecked.</p></div>
</div>
<div class="foot"><span>Report · Limitations, Reproducibility, Responsible Use</span><span>09 / 10</span></div>

<!--
70 seconds. The project keeps successful, failed, and inconclusive attempts in a searchable knowledge base. Records include changes, build settings, timings, and checks, so researchers can review and reuse the evidence. The researcher reviewed the candidate code and reports, and checked licenses. AI use is disclosed. Important limits remain: the claimed saving in preparation time is a personal estimate, not a timed comparison. Short runs on a shared machine add noise. The report says only a small number of agent-reported measurements were directly rechecked, so independent verification must improve. The knowledge-base index was added after the pilot, so its effect on later decisions was not measured.
-->

---

<div class="eyebrow">Takeaway</div>
<h1>Let AI explore. Let evidence decide.</h1>
<div class="quote">Agents can prepare and test more ideas.<br><strong>Researchers remain accountable for the result.</strong></div>
<div class="rule"></div>
<p class="sub">Next: stronger independent checks, longer measurements, and broader inputs.</p>
<div class="foot"><span>Sources: project report · Ilic et al. (2014) · ALLEA (2023)</span><span>10 / 10</span></div>

<!--
50 seconds. The pilot suggests that agents can help prepare experiments and explore optimization ideas for unfamiliar scientific software. The strongest conclusion is about a promising workflow, not an already proven productivity gain. The researcher still owns the question, checks the evidence, and decides whether a change is trustworthy. Next steps include independent verification of measurements, longer runs on less-contended hardware, and testing more inputs before contributing changes upstream. The report and experiment records contain the detailed methods and results.
-->
