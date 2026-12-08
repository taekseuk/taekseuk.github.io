---
permalink: /
title: "Taekseung (Andy) Kim"
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

Hi, I'm Taekseung (Andy) Kim, a first-year Computer Science PhD student at the University of Washington, advised by Prof. [Dan Suciu](https://homes.cs.washington.edu/~suciu/). I work on databases, mainly query optimization and join processing.

**I am looking for a research internship for summer 2027.** My CV is [here](/cv/) ([PDF](/files/cv.pdf)).

Research interests
======

* **Cardinality estimation and query optimization grounded in information theory.** Statistics such as ℓp-norms of degree sequences give guaranteed upper bounds on the size of a query's result, and width measures such as submodular width bound the cost of evaluating it. I want to use these bounds to build optimizers that run in reasonable time and whose estimates err in only one direction: they never underestimate, which keeps the optimizer away from the badly wrong plans that underestimates cause. I am currently building *ptopt*, a C++/Gurobi optimizer that finds join plans based on pseudotrees, and evaluating it on all 2,354 queries of the HyperBench benchmark.
* **Query processing for AI workloads.** I am interested in carrying these ideas over to AI-powered data systems: estimating the selectivity of semantic and vector-similarity predicates, and screening requests with a smaller model before they reach a larger one, which saves compute and can act as a security guardrail.
* **Version control and concurrency control (side project).** I want to build a logical model that relates Git and multi-version concurrency control (MVCC), making precise where they agree and where they differ, so that techniques can move between the software engineering and database communities.

Background
======

Before UW, I did my bachelor's (2025) and master's (2026) in Computer Science at Carnegie Mellon University, where I did research with Prof. [Guy Blelloch](https://www.cs.cmu.edu/~guyb/index.html). I worked on parallel algorithms for tree decompositions, on graph-based vector search in [ParlayANN](https://github.com/cmuparlay/ParlayANN), and on [range retrieval with graph-based indices](/publications/) (VLDB 2026 VecDB Workshop).

I also write [blog posts](https://medium.com/@taekseuk) about research and ideas I find interesting.

Outside research, I enjoy every sport except soccer, and I live with two cute cats! See [here](https://www.instagram.com/leoandmo_ragdoll/).
