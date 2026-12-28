<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/copper-fox-mobile-dark.svg">
  <source media="(max-width: 600px)" srcset="assets/copper-fox-mobile-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/copper-fox-dark.svg">
  <img alt="Mariia Lagutina — AI Engineer, Applied Mechanics MSc, Trustworthy Machine Learning. Engineer by education, researcher by nature." src="assets/copper-fox-light.svg" width="100%">
</picture>

<p align="left">
  <a href="https://www.linkedin.com/in/mariia-lagutina/"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/profile/badge-linkedin-dark.svg"><img src="assets/profile/badge-linkedin-light.svg" alt="LinkedIn" width="89" height="28"></picture></a>
  <a href="https://hub.xerj.org/contributors/MariiaLagutina"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/profile/badge-xerj-dark.svg"><img src="assets/profile/badge-xerj-light.svg" alt="XERJ Corpus Hub contributor" width="206" height="28"></picture></a>
</p>

I build AI systems and investigate not only whether they work, but why they work, where they fail, and under which conditions their results can be trusted.

My background in applied mechanics, mathematical modeling and numerical simulation shapes my approach to AI engineering: reproducible experiments, measurable behavior, explicit assumptions and rigorous validation.

## <picture><source media="(prefers-color-scheme: dark)" srcset="assets/profile/research-dark.svg"><img src="assets/profile/research-light.svg" alt="" width="26"></picture> Research Interests

- Trustworthy machine learning and evaluation reliability
- LLM-as-a-judge and human–model agreement
- Retrieval robustness and grounded generation
- Representation learning and identifiability
- Inverse problems and computational modeling under uncertainty

## <picture><source media="(prefers-color-scheme: dark)" srcset="assets/profile/featured-dark.svg"><img src="assets/profile/featured-light.svg" alt="" width="26"></picture> Featured Projects

### <a href="https://github.com/MariiaLagutina/FREDL"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/profile/title-fredl-dark.svg"><img src="assets/profile/title-fredl-light.svg" alt="FREDL" width="103" height="34"></picture></a>

An open-source research prototype for evidence-based retrieval and learning memory in technical PDFs. Designed to preserve the exact source of each passage together with the question that made it matter.

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/profile/fredl-dark.svg"><img src="assets/profile/fredl-light.svg" alt="Technical PDFs feed lexical, semantic and hybrid retrieval, preserving evidence and memory with exact source provenance." width="560"></picture>

Trustworthy ML · RAG · Evaluation · Python · TypeScript

- Experimental comparison of lexical, semantic and hybrid retrieval.
- Investigation of LLM-based evaluation reliability through my own blinded human review and statistical agreement metrics.
- Analysis of embedding truncation, retrieval failure modes and grounded generation.
- PDF ingestion, structure-aware chunking and exact source provenance.
- Interactive frontend prototype using React, TypeScript and Vite.
- Documented research methodology, experimental results, limitations and product decisions.

### <a href="https://github.com/MariiaLagutina/Agent-2.0"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/profile/title-agent-dark.svg"><img src="assets/profile/title-agent-light.svg" alt="Agent 2.0" width="123" height="34"></picture></a>

An autonomous coding agent under collaborative development, targeting MBPP and SWE-bench.

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/profile/agent-dark.svg"><img src="assets/profile/agent-light.svg" alt="Conceptual architecture under development: task enters an agent loop that exchanges requests and results with the LLM provider and planned sandbox and MCP integrations; agent output is evaluated against benchmarks." width="560"></picture>

Dashed connection: planned integration.

Agent systems · Python · Testing · Software architecture

- Framework-independent agent architecture with explicit component interfaces.
- LLM provider abstraction, HTTP adapters and configuration management.
- Architecture for isolated code execution, Docker sandboxes and MCP integration.
- Benchmark-oriented design, deterministic test doubles and failure recovery planning.
- Collaborative engineering with Jira, architectural decision records, pull requests, code reviews and automated CI.

## <picture><source media="(prefers-color-scheme: dark)" srcset="assets/profile/additional-dark.svg"><img src="assets/profile/additional-light.svg" alt="" width="26"></picture> Additional Projects

- <a href="https://github.com/MariiaLagutina/RAG"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/profile/title-rag-dark.svg"><img src="assets/profile/title-rag-light.svg" alt="Local RAG Pipeline" width="165" height="25"></picture></a> — A deterministic, evaluation-first RAG system for the vLLM codebase.

  Custom BM25 implementation, semantic embeddings and weighted reciprocal rank fusion. Local Qwen inference, source-exact retrieval and citation validation. Documented retrieval experiments: 88% Docs Recall@5 and 78.8% Code Recall@5. Comprehensive automated test suite with 622 passing tests at the documented evaluation point.

- <a href="https://github.com/MariiaLagutina/42_Fly-in"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/profile/title-airlanes-dark.svg"><img src="assets/profile/title-airlanes-light.svg" alt="Mariia&#x27;s Airlanes" width="146" height="25"></picture></a> — A transport simulation with cooperative space-time planning.

  Capacity-aware routing, scheduling and deadlock avoidance. Event-driven architecture and interactive Pygame visualization. Immutable simulation results and automated testing. A commit adding a reproducible performance benchmark was selected for the [XERJ Corpus Hub](https://hub.xerj.org/contributors/MariiaLagutina), an open reference corpus for AI coding agents.

- <a href="https://github.com/MariiaLagutina/42_Codexion"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/profile/title-codexion-dark.svg"><img src="assets/profile/title-codexion-light.svg" alt="Codexion" width="99" height="25"></picture></a> — A concurrent systems simulation in C.

  POSIX threads, mutexes and condition variables. FIFO and Earliest Deadline First scheduling. Shared resource management and concurrency validation.

## <picture><source media="(prefers-color-scheme: dark)" srcset="assets/profile/skills-dark.svg"><img src="assets/profile/skills-light.svg" alt="" width="26"></picture> Technical Skills

- **Research & AI**
  - **Research & Evaluation:** Experimental design, retrieval metrics, statistical agreement, failure analysis, reproducibility
  - **AI Engineering:** LLMs, RAG, BM25, embeddings, RRF, Hugging Face Transformers, Sentence Transformers, constrained decoding, function calling

- **Application engineering**
  - **Languages:** Python, C, JavaScript, TypeScript
  - **Backend:** FastAPI, Pydantic, REST APIs, HTTPX
  - **Frontend:** React, Vite, Pygame

- **Systems & architecture**
  - **Systems:** Linux, concurrency, POSIX threads, resource management
  - **Software Architecture:** Modular design, dependency boundaries, interface contracts, ADRs, event-driven architecture

- **Engineering workflow**
  - Git, GitHub Actions, Jira, pytest, mypy, Ruff, Flake8, uv, Make, CI/CD

- **Currently developing**
  - Docker-based isolation, MCP integration, autonomous agent systems

## <picture><source media="(prefers-color-scheme: dark)" srcset="assets/profile/academic-dark.svg"><img src="assets/profile/academic-light.svg" alt="" width="26"></picture> Academic & Teaching Background

- MSc in Applied Mechanics, Peter the Great St. Petersburg Polytechnic University.
- Master's research on nonlinear finite element modeling and numerical validation for ITER diagnostic components.
- Background in computational mechanics, control theory and digital twins.
- Three years of teaching experience.

## <picture><source media="(prefers-color-scheme: dark)" srcset="assets/profile/philosophy-dark.svg"><img src="assets/profile/philosophy-light.svg" alt="" width="26"></picture> Engineering & Research Philosophy

- Define assumptions before drawing conclusions.
- Measure behavior rather than relying on successful demonstrations.
- Investigate negative results and unexpected failures.
- Make architectural decisions explicit and experiments reproducible.
- Question the reliability of the evaluation itself.
