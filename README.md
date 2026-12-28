<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/copper-fox-mobile-dark.svg">
  <source media="(max-width: 600px)" srcset="assets/copper-fox-mobile-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/copper-fox-dark.svg">
  <img alt="Mariia Lagutina — AI Engineer, Applied Mechanics MSc, Trustworthy Machine Learning. Engineer by education, researcher by nature." src="assets/copper-fox-light.svg" width="100%">
</picture>

<p align="center">
  <a href="https://www.linkedin.com/in/mariia-lagutina/"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/profile/badge-linkedin-dark.svg"><img src="assets/profile/badge-linkedin-light.svg" alt="LinkedIn" width="89" height="28"></picture></a>
  <a href="https://hub.xerj.org/contributors/MariiaLagutina"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/profile/badge-xerj-dark.svg"><img src="assets/profile/badge-xerj-light.svg" alt="XERJ Corpus Hub contributor" width="206" height="28"></picture></a>
</p>

I combine applied mechanics and AI engineering to investigate when computational models and their evaluations can be trusted, emphasizing explicit assumptions, reproducible experiments, measurable behavior and failure analysis.

## <picture><source media="(prefers-color-scheme: dark)" srcset="assets/profile/research-dark.svg"><img src="assets/profile/research-light.svg" alt="" width="26"></picture> Research Interests

- Trustworthy machine learning and evaluation reliability
- LLM-as-a-judge and human–model agreement
- Retrieval robustness and grounded generation
- Representation learning and identifiability
- Inverse problems and computational modeling under uncertainty

## <picture><source media="(prefers-color-scheme: dark)" srcset="assets/profile/featured-dark.svg"><img src="assets/profile/featured-light.svg" alt="" width="26"></picture> Featured Projects

### <a href="https://github.com/MariiaLagutina/FREDL"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/profile/title-fredl-dark.svg"><img src="assets/profile/title-fredl-light.svg" alt="FREDL" width="103" height="34"></picture></a>

An open-source research prototype for evidence-based retrieval and learning memory in technical PDFs, designed to preserve sources together with the questions behind them.

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/profile/fredl-dark.svg"><img src="assets/profile/fredl-light.svg" alt="Technical PDFs feed lexical, semantic and hybrid retrieval, preserving evidence and memory with exact source provenance." width="560"></picture>

- Exploratory [human–model agreement study](https://github.com/MariiaLagutina/FREDL/blob/main/docs/pdf-retrieval-experiments.md#interim-agreement-with-a-human-reviewer): compared a local LLM judge with my own blinded review of 89 pairs. Limited agreement (weighted Cohen’s κ: 0.29 linear, 0.42 quadratic) indicates that model judgments cannot replace human assessment in this experiment.
- Investigated lexical, semantic and hybrid retrieval behavior; documented methodology and limitations.
- Analyzed embedding truncation, retrieval failures and grounded generation.
- Structure-aware PDF ingestion and chunking with exact source provenance; interactive React/TypeScript prototype.

### <a href="https://github.com/MariiaLagutina/Agent-2.0"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/profile/title-agent-dark.svg"><img src="assets/profile/title-agent-light.svg" alt="Agent 2.0" width="123" height="34"></picture></a>

An autonomous coding agent under collaborative development, targeting MBPP and SWE-bench.

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/profile/agent-dark.svg"><img src="assets/profile/agent-light.svg" alt="Conceptual architecture under development: task enters an agent loop that exchanges requests and results with the LLM provider and planned sandbox and MCP integrations; agent output is evaluated against benchmarks." width="560"></picture>

Target architecture. The LLM client is implemented; the agent loop, sandbox and MCP integration are planned.

- Framework-independent architecture: explicit interfaces, LLM provider abstraction, HTTP adapters and configuration.
- Benchmark-oriented design: deterministic test doubles and planned failure recovery.
- Collaborative engineering: ADRs, Jira, pull requests, code review, automated CI.

## <picture><source media="(prefers-color-scheme: dark)" srcset="assets/profile/additional-dark.svg"><img src="assets/profile/additional-light.svg" alt="" width="26"></picture> Additional Projects

- <a href="https://github.com/MariiaLagutina/RAG"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/profile/title-rag-dark.svg"><img src="assets/profile/title-rag-light.svg" alt="Local RAG Pipeline" width="165" height="25"></picture></a> — Deterministic RAG for the vLLM codebase (local Qwen, citation validation). Public-dataset retrieval evaluation: **88% Docs Recall@5** (hybrid), **78.8% Code Recall@5** (BM25); **622 tests passed** at that evaluation point.

- <a href="https://github.com/MariiaLagutina/42_Fly-in"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/profile/title-airlanes-dark.svg"><img src="assets/profile/title-airlanes-light.svg" alt="Mariia&#x27;s Airlanes" width="146" height="25"></picture></a> — Event-driven transport simulation with cooperative space-time routing, capacity-aware scheduling and deadlock avoidance; reproducible performance benchmark commit selected for the [XERJ Corpus Hub](https://hub.xerj.org/contributors/MariiaLagutina).

- <a href="https://github.com/MariiaLagutina/42_Codexion"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/profile/title-codexion-dark.svg"><img src="assets/profile/title-codexion-light.svg" alt="Codexion" width="99" height="25"></picture></a> — Concurrent C/POSIX simulation with mutexes, condition variables, shared-resource management, FIFO/EDF scheduling and concurrency validation.

## <picture><source media="(prefers-color-scheme: dark)" srcset="assets/profile/skills-dark.svg"><img src="assets/profile/skills-light.svg" alt="" width="26"></picture> Technical Skills

- **Research & evaluation:** Experimental design, retrieval metrics, statistical agreement, failure analysis, reproducibility.
- **AI engineering:** LLMs, RAG, BM25, embeddings, RRF, Hugging Face Transformers, Sentence Transformers, constrained decoding, function calling.
- **Software:** Python, C, JavaScript, TypeScript; FastAPI, Pydantic, REST APIs, HTTPX; React, Vite, Pygame.
- **Systems & architecture:** Linux, POSIX threads, modular design, dependency boundaries, interface contracts, ADRs, event-driven architecture.
- **Tools & testing:** Git, GitHub Actions, Jira, pytest, mypy, Ruff, Flake8, uv, Make, CI/CD.
- **Currently developing:** Docker-based isolation, MCP integration, autonomous agent systems.

## <picture><source media="(prefers-color-scheme: dark)" srcset="assets/profile/academic-dark.svg"><img src="assets/profile/academic-light.svg" alt="" width="26"></picture> Academic & Teaching Background

- MSc in Applied Mechanics, Peter the Great St. Petersburg Polytechnic University.
- Master's thesis: nonlinear finite element modeling and numerical validation for ITER diagnostic components; background in computational mechanics, control theory and digital twins.
- Three years of teaching experience.
