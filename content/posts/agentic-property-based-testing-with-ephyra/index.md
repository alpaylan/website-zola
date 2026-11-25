+++
title = "Ephyra: A new agentic property-based testing library to find the bugs you missed"
date = "2026-11-24"

[taxonomies]
tags = ["software engineering", "ai", "testing", "datadog"]
language = ["en"]

[extra]
mirror_url = "https://www.datadoghq.com/blog/ai/agentic-property-based-testing-with-ephyra/"
mirror_publisher = "Datadog AI"
mirror_redirect = true
mirror_redirect_delay = 5
mirror_stay_param = "stay"
canonical_url = "https://www.datadoghq.com/blog/ai/agentic-property-based-testing-with-ephyra/"
+++

This is a mirror entry of an article I wrote published in [Datadog AI Blog](https://www.datadoghq.com/blog/ai/agentic-property-based-testing-with-ephyra/).

> A 24-year-old memory-safety bug in OCaml, a 21-year-old exponential parsing bug in PostgreSQL, and a 13-year-old database corruption in SQLite had all survived years of extensive testing. Coding agents helped us find them by writing and improving test case generators with [**Ephyra**](https://github.com/datadog-labs/ephyra), our open source testing library. Across 26 well-tested popular open source systems, our experiments uncovered 535 unique and previously unknown bugs, including 313 that maintainers have already fixed.

> Coding agents are increasingly better at writing software. Verifying that the software behaves correctly is still difficult: Code review can miss subtle interactions, and traditional testing methods are overwhelmed with the volume of AI-written code. We have been studying how agents can help write **property-based tests**, an established software testing technique. Engineers define rules the code must conform to, such as sorting a list without changing any elements, and a testing framework generates random inputs that try to break those rules. Traditionally, building effective input generators takes significant time and expertise. Ephyra, the open source framework for agentic property-based testing we built, uses coding agents for this task. Agents write and improve generators using feedback from test executions.

> The bugs we found span databases such as DataFusion and FoundationDB; language implementations such as OCaml and Lean; developer tools and infrastructure; AI tooling; and formally verified systems. We validated each bug with a minimal reproducer and reported 535 bugs upstream. Maintainers have confirmed 373 so far, including 313 that are already fixed. Our accompanying [research paper](https://arxiv.org/abs/2611.23282), which will appear in the [Future of Property-Based Testing](https://popl27.sigplan.org/home/fpbt-2027) workshop at [POPL 27](https://popl27.sigplan.org/) in January, describes Ephyra’s design in detail. In this post, we show how the approach works in practice and how readers can try it on their own systems.
