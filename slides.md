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
  <text x="35" y="220" fill="#a9bbb7" font-size="12">Performance and hardware limits</text>
</svg>
</div>
</div>
<div class="foot"><span>Artificial Intelligence for Scientific Research</span><span>01 / 11</span></div>

<!--
45 seconds. Scientific programs help researchers model phenomena, but they can take a long time to run. My doctoral research studies how measurements can guide changes to software and, eventually, hardware design. Here I ask whether AI agents can help prepare and test those changes on unfamiliar programs. I will focus on both runtime and the quality of the evidence.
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
<div class="foot"><span>Research question</span><span>02 / 11</span></div>

<!--
45 seconds. A scientific application contains many steps, but some take much more time than others. Researchers call an expensive calculation a kernel. Before improving it, we must find it, mark it for measurement, and check that those edits preserve the answer. This setup is difficult in unfamiliar code. Can an AI agent prepare these experiments and test possible improvements?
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
<div class="foot"><span>Based on the cache-aware roofline model · Ilic et al., 2014</span><span>03 / 11</span></div>

<!--
50 seconds. Imagine a kitchen: a cook needs ingredients as well as time to prepare them. A processor similarly needs data and calculation capacity. Either can limit performance. The cache-aware roofline model compares an application's measured performance with hardware limits for calculation and different levels of memory. It suggests where an improvement might matter. The proposed change still needs testing.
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
<div class="foot"><span>AI-assisted optimization</span><span>04 / 11</span></div>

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
<div class="foot"><span>Study design</span><span>05 / 11</span></div>

<!--
50 seconds. The pilot covered nine scientific applications, including weather data processing, wave simulation, image processing, and molecular dynamics. The agent made three optimization attempts per application. Each attempt had a reference timing and a numerical check. Most tests used small CPU workloads on one shared workstation. The results apply to the tested inputs and checks.
-->

---

<div class="eyebrow">Results</div>
<h1>What happened to the changes?</h1>
<p class="sub">Outcomes across 27 attempts</p>
<div class="outcomes">
<div class="outcome"><div class="outcome-count">12</div><h3>Improved</h3></div>
<div class="outcome"><div class="outcome-count">4</div><h3>Slower</h3></div>
<div class="outcome"><div class="outcome-count">9</div><h3>Inconclusive</h3></div>
<div class="outcome"><div class="outcome-count">2</div><h3>Failed a numerical check</h3></div>
</div>
<p class="caption">Numerical checks were off by 3 quadrillionths.</p>
<div class="foot"><span>Report · Results</span><span>06 / 11</span></div>

<!--
55 seconds. The report's detailed inventory classifies 12 attempts as improved, four as slower, and nine as inconclusive. Two more attempts failed a numerical check and were not accepted, even though their timing improved. Checks and timing scopes differ across applications, so these results do not establish a universal success rate.
-->

---

<div class="eyebrow">A closer look</div>
<h1>A faster way to average a grid</h1>
<p class="sub">GridPP · synthetic weather-like data · one thread</p>
<div class="runtime-view">
<div class="runtime-header"><span>Original process time</span><strong>0.83 s</strong></div>
<div class="runtime-bar gridpp-runtime" role="img" aria-label="The accumulation step is approximately 53 percent of the original process time; the remaining work is approximately 47 percent.">
<div class="runtime-update"></div><div class="runtime-rest"></div>
</div>
<div class="runtime-legend"><span><i class="swatch update-swatch"></i>Accumulation · about 53%</span><span><i class="swatch rest-swatch"></i>Other work · about 47%</span></div>
<div class="runtime-results">
<div><div class="pill">Accumulation</div><h3>0.441 → 0.110 s</h3><p>4.01× faster · one profile each</p></div>
<div><div class="pill">Whole process</div><h3>0.83 → 0.41 s</h3><p>2.02× faster · median of three runs</p></div>
</div>
</div>
<div class="foot"><span>Report · Results · cumulative changes</span><span>07 / 11</span></div>

<!--
40 seconds. GridPP averages values in neighborhoods on a weather-like grid. The agent tested three changes in sequence, including reusing running sums instead of repeating work. The bar shows that accumulation was roughly half of the original process time. That share is approximate: the region and process times came from separate runs. Across the cumulative changes, the accumulation profile fell from 0.441 to 0.110 seconds. The median for the full instrumented process fell from 0.83 to 0.41 seconds. All grid cells passed the comparison against a brute-force calculation for this synthetic workload. The result uses one thread and does not establish a production speedup.
-->

---

<div class="eyebrow">A closer look</div>
<h1>A faster update has a small overall effect</h1>
<p class="sub">gprMax · one tested radar simulation</p>
<div class="runtime-view">
<div class="runtime-header"><span>Original process time</span><strong>1.13 s</strong></div>
<div class="runtime-bar" role="img" aria-label="The electric field update is approximately 12 percent of the original process time; the remaining work is approximately 88 percent.">
<div class="runtime-update"></div><div class="runtime-rest"></div>
</div>
<div class="runtime-legend"><span><i class="swatch update-swatch"></i>Field update · about 12%</span><span><i class="swatch rest-swatch"></i>Other work · about 88%</span></div>
<div class="runtime-results">
<div><div class="pill">Field update</div><h3>132 → 98 ms</h3><p>One profile per version</p></div>
<div><div class="pill">Whole process</div><h3>1.13 → 1.11 s</h3><p>Median of three runs · includes startup</p></div>
</div>
</div>
<div class="foot"><span>Report · Results · rounded timings</span><span>08 / 11</span></div>

<!--
65 seconds. This example separates a calculation from the whole process. The bar represents the original process time of 1.13 seconds. The electric field update took about 132 milliseconds, or roughly 12 percent of that time. The update timing comes from a single profile, and the process timing is the median of three separate runs, so the share is approximate. After the change, the update took about 98 milliseconds in one profile, a reduction of 26 percent. The process median moved from 1.13 to 1.11 seconds. The process difference is small, and startup took much of the time on this input.
-->

---

<div class="eyebrow">Learning from experiments</div>
<h1>A knowledge base for future experiments</h1>
<p class="sub">A record for each candidate</p>
<div class="cols">
<div class="card"><div class="pill">What agents save</div><h3>The experiment</h3><p>Code change and its reason<br>Test conditions and checks<br>Timings, outcome, and evidence</p></div>
<div class="card"><div class="pill">How agents find it</div><h3>The next experiment</h3><p>Search by task or technique<br>Read matching records<br>Use lessons to plan tests</p></div>
</div>
<div class="band">Keep improvements, failures, and uncertain results.</div>
<div class="foot"><span>Knowledge base · experiment records and search index</span><span>09 / 11</span></div>

<!--
65 seconds. Each optimization attempt leaves a record in the knowledge base. It describes the code change and the reason for trying it, the input and machine, the correctness checks, timings, and limits of the result. Source changes and measurement evidence are saved alongside the record. Failed and inconclusive attempts remain available as well. A future agent can search an index by computation, data access, or optimization technique. It can read a matching record and its evidence before using the result to plan a new test. Search ranking indicates relevance, not whether a result is correct or broadly applicable. The index was added after the pilot, so its effect on future decisions remains unmeasured.
-->

---

<div class="eyebrow">Research workflow</div>
<h1>What the workflow changed for me</h1>
<div class="cols">
<div class="card"><div class="pill">Preparation</div><h3>Initial setup in seconds</h3><p>Agents analyzed code and prepared measurement edits. I estimate about an hour by hand.</p></div>
<div class="card"><div class="pill">My review</div><h3>All 27 candidates</h3><p>I reviewed each agent report and code change. I also reviewed tests and licenses.</p></div>
</div>
<div class="band">Manual time is my estimate. I did not run a timed comparison.</div>
<div class="foot"><span>Report · Research Productivity and Reproducibility</span><span>10 / 11</span></div>

<!--
70 seconds. The clearest benefit for me was the time saved in analyzing unfamiliar code and preparing initial measurement edits. The agents performed those steps in seconds. From my experience, I estimate that equivalent manual work would take about an hour, or longer for a complex application. I did not run a timed manual comparison, but the difference was apparent in my workflow. This gave me more time to interpret results and consider further experiments. I reviewed the agent reports and code changes for all 27 candidates. I also reviewed the numerical checks and license terms. I independently rechecked only a small number of the reported measurements, so more verification is needed before adopting the changes.
-->

---

<div class="eyebrow">Takeaway</div>
<h1>What the pilot shows</h1>
<div class="quote">Agents can prepare and test optimization ideas.<br><strong>Researchers check the results.</strong></div>
<div class="rule"></div>
<p class="sub">Next: stronger independent checks, longer measurements, and broader inputs.</p>
<div class="foot"><span>Sources: project report · Ilic et al. (2014) · ALLEA (2023)</span><span>11 / 11</span></div>

<!--
50 seconds. The pilot suggests that agents can help prepare experiments and explore optimization ideas for unfamiliar scientific software. The workflow is promising, though its effect on productivity remains unmeasured. The researcher selects the question, checks the evidence, and decides whether a change is trustworthy. Next steps include independent verification of measurements, longer runs on less-contended hardware, and testing more inputs before contributing changes upstream. The report and experiment records contain the detailed methods and results.
-->
