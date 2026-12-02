# P0 — Technical Research and Feasibility Study

Research date: **2026-12-02**, Europe/Warsaw. Status: **research complete; architecture proposed for owner review; implementation not started**.

## Reading order

1. [Completion report](completion-report.md): decision, evidence, limitations and acceptance checklist.
2. [Research findings](research-findings.md): released WordPress and ACF capabilities.
3. [Requirement coverage](requirement-coverage.md): native support, gaps and verification gates.
4. [MCP and ChatGPT](mcp-chatgpt.md): protocol profiles, authentication and client restrictions.
5. [Duplication and integrity](duplication-and-integrity.md): preservation policy and recovery.
6. [Media workflow](media-workflow.md): discovery, source resolution, import and safety.
7. [Runtime and dependencies](runtime-and-dependencies.md): PHP 8.1–8.6 matrix and proposed stack.
8. [Security and threat model](security-threat-model.md): assets, boundaries and required controls.
9. [Architecture decision](architecture-decision.md): alternatives and recommendation.
10. [Development and validation](development-and-validation.md): reproducible environments and test gates.
11. [Implementation roadmap](implementation-roadmap.md): phases, dependencies and measurable completion.
12. [Decisions and risks](decisions-and-risks.md): approval requests and environment questions.
13. [Evidence and experiments](evidence-and-experiments.md): actual inspections, experiment and limitations.
14. [Source register](sources.md): primary URLs, versions, dates and conflicts.

## Interpretation

- **Verified** means observed in current official documentation or inspected released source, unless a runtime observation is expressly identified.
- **Environment-dependent** means the actual installation or ChatGPT workspace must be checked.
- **Proposed** means a recommendation or future contract; it is neither approved nor implemented.
- **Unverified** means evidence is insufficient. A dependency constraint is not proof of runtime behavior; a declared upstream CI matrix is not a successful local or hosted test run.
- Source IDs link to the [source register](sources.md). Source code references use release tags and symbols; mutable documentation was consulted on the research date.
- P0 completion does not mean production readiness or end-to-end feasibility demonstration.

## Owner clarification during P0

The owner clarified that an Elementor or duplication-plugin mechanism will be available. Prefer integrating that mechanism through a supported callable API, with project authorization, draft policy and result validation. A custom copying engine is a fallback requiring a demonstrated gap. Exact plugin, version, host and API availability remain unverified. See [duplication](duplication-and-integrity.md).

## Preserved baseline

The governing files are [AGENTS.md](../../AGENTS.md), [README.md](../../README.md), and [project assumptions](../project-assumptions.md). None was changed. The README runtime table differs from the assumptions and this task; [D02](decisions-and-risks.md) records the conflict. Recommendations here do not silently replace the baseline.

The verified repository is `/home/karoljaron/Projekty/wordpress-acf-mcp`, clean at the initial inspection on `main`, HEAD `6939532ac6fd62af2d5897c2c03be45d717b9c600d1851f927e8bbc7579d9d2e`. The chat's initial directory is a different, non-Git folder. All project inspection and document delivery target the verified PhpStorm project. CLion and its unrelated project were not accessed.
