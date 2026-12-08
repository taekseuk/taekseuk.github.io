---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
  - /cv-json/
  - /resume-json
---

{% include base_path %}

<a href="{{ base_path }}/files/cv.pdf" class="btn btn--primary">Download CV as PDF</a>

**Research interests:** query optimization, join processing, vector search, parallel algorithms.

Education
======
* **University of Washington**, Seattle, WA. Ph.D. in Computer Science, Sep 2026 – present.
  * Advisor: Prof. Dan Suciu.
* **Carnegie Mellon University**, Pittsburgh, PA. M.S. in Computer Science, 2025 – 2026. GPA 3.91/4.0.
  * Advisor: Prof. Guy Blelloch.
* **Carnegie Mellon University**, Pittsburgh, PA. B.S. in Computer Science, minor in Mathematics, 2019 – 2025. GPA 3.70/4.0.
  * University Honors and College Honors. Advisor: Prof. Guy Blelloch.

Publications
======
<ul>{% for post in site.publications reversed %}
  {% include archive-single-cv.html %}
{% endfor %}</ul>

Research experience
======
* **University of Washington**, Researcher, advised by Prof. Dan Suciu. Aug 2026 – present.
  * Built *ptopt*, a C++/Gurobi join-plan optimizer that, for a given join query, finds a plan based on pseudotrees and generic join, following *The Space-Time Complexity of Sum-Product Queries* (PODS 2025). Ran experiments on all 2,354 queries of the HyperBench benchmark within reasonable time bounds.
  * Implemented two approaches for finding pseudotree plans: one based on mixed-integer linear programming (MILP), the other a recursive, separator-based algorithm. Work in progress.
* **Carnegie Mellon University**, Researcher, advised by Prof. Guy Blelloch. Jan 2024 – Aug 2026.
  * Developed a parallel algorithm for tree decompositions (the structure underlying many join-evaluation plans) whose total work is within an O(log n) factor of optimal. Master's thesis: a survey of tree decompositions.
  * Sped up Vamana, a graph-based nearest-neighbor search index, in ParlayANN (C++/ParlayLib), improving throughput by 30% to 60% depending on recall on the BIGANN dataset.
  * Diagnosed where range search breaks down on billion-scale, high-dimensional datasets, informing the range retrieval paper above.
  * Undergraduate thesis: two-round inverted-file (IVF) clustering for approximate nearest-neighbor search, a 30× speedup at the same recall on BIGANN; presented at the CMU thesis competition.
* **Republic of Korea Army**, Bundang, Korea. Researcher, Sergeant. Dec 2021 – Jun 2023.
  * Built a message queuing system on RocketChat, focused on stability, that raised message transaction capacity tenfold.
  * Built security training software in C++ and Rust, used to train 200+ personnel.
* **ZuzLab, Carnegie Mellon University**, Researcher, advised by Prof. Seth Goldstein. 2021, 2023.
  * Built a Python agent-based simulation of a multi-currency local economy, with reinforcement learning for currency choice.

Projects
======
* **Speculative-Parallel Multiple Sequence Alignment** (C++, OpenMPI), Dec 2024.
  * Parallelized the randomized Berger-Munson algorithm across iterations using speculation, reaching a 5× speedup on 8 cores. Derived speedup upper bounds and profiled load balance and bottlenecks.
* **TeraHAC: Parallel Hierarchical Agglomerative Clustering** (C++, ParlayLib), Apr 2024.
  * Implemented TeraHAC ([arXiv:2308.03578](https://arxiv.org/abs/2308.03578)) for large datasets, parallelizing cluster construction.

Teaching
======
<ul>{% for post in site.teaching reversed %}
  {% include archive-single-cv.html %}
{% endfor %}</ul>

Honors and awards
======
* **Putnam Competition 2020:** ranked 114th among 4,000+ U.S. and Canadian participants.
* **Kwanjeong Scholarship:** $60,000 per year, awarded to 10 undergraduates in Korea.

Skills
======
* **Programming:** C++, C, Python, Rust, Haskell, SML
* **Databases:** SQL, PostgreSQL, DuckDB
* **Systems and tools:** ParlayLib, OpenMP, MPI, CUDA, Gurobi (MILP), Git, LaTeX
* **Languages:** English (fluent), Korean (native), Japanese (elementary)
