# P0 completion report

Date: **2026-12-02**. Repository: `wordpress-acf-mcp`. Baseline HEAD: `6939532ac6fd62af2d5897c2c03be45d717b9c600d1851f927e8bbc7579d9d2e`.

**Verdict: P0 research and planning complete, submitted for project owner review. No implementation phase has started. The proposed system is not production-ready or end-to-end verified.**

## Executive summary

The core workflow is technically credible using existing ChatGPT Business, WordPress and ACF Free capabilities, with custom policy/workflow code and an additional OAuth layer. A new independent AI server, OpenAI inference subscription, PRO dependency or microservice estate is not required by the preferred architecture.

The critical prerequisites are authenticated ChatGPT access, a tested source-structure profile and a supported patched production runtime. None should be assumed from product names, package constraints or the production version reported in the assumptions.

## Key verified findings

1. Current observed stable versions are WordPress **7.1.5** (2026-11-18), ACF Free **6.8.12** (2026-11-19), MCP Adapter **0.7.2** (2026-11-19) and MCP specification **2026-07-28**. [W01, A01–A03, M01, M10](sources.md)
2. Abilities API is native since WP 6.9; inspected 7.1.5 Core registration does not provide generic post/page CRUD abilities. Core REST/PHP APIs do supply content/media primitives. ACF Free includes native Abilities support but its management discovery and eligible ACF-CPT CRUD do not directly satisfy the full least-privilege page workflow.
3. ChatGPT Business web supports custom MCP read/write. The unmodified self-hosted Adapter does not supply the OAuth server needed for the documented authenticated ChatGPT path. The current upstream OAuth proposal is not implemented evidence.
4. Current MCP and the Adapter support both modern and earlier profiles. Legacy handshake examples must not be used as if they were the modern stateless protocol.
5. The owner clarified that an Elementor/plugin duplicator will be available; reuse it through a supported callable API. Safe duplication still requires a profile for structural data, excluded metadata, shared references and save hooks. Copying all metadata is neither safe nor a universal fidelity guarantee.
6. Media library operations are native. Authorized original resolution, SSRF/file/resource policy, provenance, dedup and recovery require integration logic. ChatGPT source links are not guaranteed original URLs; supported file parameters are an optional tested route.
7. PHP 8.1.34 is upstream EOL. PHP 8.6.0 is stable, but full WP/ACF/Adapter-stack support was not established. The existing runtime documents conflict and remain unchanged.

## Recommended architecture and stack

Approve [P0-ADR-001](architecture-decision.md) as a direction: small WordPress plugin, Core Abilities API, official Adapter, narrow direct tools, a wrapper around the qualified existing duplicator, public Core/ACF APIs, durable operation journal and bounded media resolver/importer. Qualify a colocated OAuth layer first; use an existing provider or gateway only if necessary.

Proposed stack: patched WordPress 7.1 line, ACF Free 6.8.12 or newer validated patch, Adapter 0.7.2 or newer validated patch, PHP **8.5** primary development/reference runtime, proposed PHP **8.3** product minimum, Composer, Docker-based local WordPress environment and development-only quality/protocol tooling. PHP 8.6 remains exploratory. No production dependency was installed.

WP Media OAuth v2.0 is only a candidate: Claude-default client trust, broad executor exposure/scope, fixed audience and conflicting GPL declarations must be resolved. No particular OAuth package is approved by this report.

## Native versus custom

Native: content search/CRUD, taxonomy/media references, attachment metadata/processing, ACF definitions/raw values/validation primitives, Abilities contracts and Adapter transport.

Custom: low-privilege contextual schema view, copy profiles, structural/content classification, safe patch workflow, authorization/approval binding, media provider/SSRF policy, idempotency/concurrency, recovery and audit. See the [coverage matrix](requirement-coverage.md) for individual requirements.

## PHP and ChatGPT feasibility

The [six-version matrix](runtime-and-dependencies.md) separates constraints, upstream compatibility, security lifetime and production eligibility. PHP 8.1 is blocked; 8.2 has insufficient new-deployment runway; 8.3–8.5 require real stack tests; 8.6 support is not claimed.

The [client assessment](mcp-chatgpt.md) identifies a feasible authenticated route using the existing Business client, without server-side AI inference. Actual workspace OAuth/tool/write/refresh behavior remains a P1 demonstration, not a P0 test result. Current Secure MCP Tunnel exists but has additional Platform/key/process prerequisites and is not the default.

## Security considerations

The [initial threat model](security-threat-model.md) covers trust boundaries and 15 prioritized scenarios, including unauthorized modification/publication, prompt injection, generic-executor bypass, SSRF, unsafe images, credential/replay risks, resource exhaustion, shared side effects, concurrency and partial failures. Proposed controls are not claims of implemented defenses. No production security testing occurred.

## Files created

All changes are new English documentation in `docs/p0/`:

| File | Deliverable |
|---|---|
| README.md | Study index, evidence vocabulary and preserved baseline |
| sources.md | Primary-source/version register and conflicts |
| research-findings.md | WordPress/ACF capabilities and limits |
| requirement-coverage.md | Functional coverage and custom gaps |
| mcp-chatgpt.md | MCP/client/authentication evaluation |
| duplication-and-integrity.md | Structural copy policy and recovery |
| media-workflow.md | Discovery-to-import design and safety |
| runtime-and-dependencies.md | PHP matrix, stack and dependency strategy |
| security-threat-model.md | Initial security requirements/model |
| architecture-decision.md | Alternatives and justified recommendation |
| development-and-validation.md | Tooling, reproducibility and testing |
| implementation-roadmap.md | Proposed gated P1–P6 phases |
| decisions-and-risks.md | Owner decisions, unknowns and blockers |
| evidence-and-experiments.md | Actual execution and limits |
| completion-report.md | P0 verdict and acceptance mapping |

AGENTS.md, README.md, docs/project-assumptions.md, IDE configuration and all tracked source files were preserved. No application scaffolding, dependency manifest, commit, push or release was created.

## Feasibility experiments and actual results

**E1 passed:** eight strict assertions against released Adapter version-negotiation logic, executed locally on PHP 8.5.13, exit 0. This verifies only static version selection.

Source review established the specific native gaps and documentation conflicts. Local tooling inspection found Composer 2.11.2, no Docker command and a Podman initialization restriction. No WP/ACF container stack, actual ChatGPT/OAuth connection, media import, full PHP matrix or production test ran. Reproduction and output are in [evidence](evidence-and-experiments.md).

## Documentation and scope verification

- Validated all **15** Markdown documents: local file links, referenced source IDs, table widths, titles and balanced code fences; no structural errors. The source register contains **72** entries.
- PhpStorm inspections cover all 15 documents. Citation-link warnings found during review were corrected and the affected files rechecked.
- PhpStorm's build tool reported success but explicitly stated that build diagnostics are limited and cannot be collected. This is a documentation-only repository; no application build or runtime test pass is inferred.
- Baseline SHA-256 values match for AGENTS.md, README.md and docs/project-assumptions.md. HEAD remains unchanged; no tracked-file diff. Git reports only the new docs/p0 directory.
- The owner's duplicator clarification is incorporated in the findings, copy policy, architecture, coverage, dependency strategy, roadmap and required decisions.

These checks validate the research package and scope, not the proposed application behavior.

## P0 acceptance checklist

| Acceptance criterion | Result / evidence |
|---|---|
| Current official capabilities evaluated | Complete: research + source register, tagged source review |
| Native functionality/custom gaps identified | Complete: requirement coverage |
| Intended ChatGPT integration evaluated | Complete assessment; actual connection is explicitly P1-dependent |
| PHP compatibility researched | Complete evidence matrix; runtime test claims restricted |
| Content duplication/media feasibility evaluated | Complete: dedicated policy/limitations documents |
| Significant alternatives compared | Complete: ADR alternatives table |
| Recommendation supported by evidence | Complete proposal, pending owner approval |
| Initial security requirements/risks documented | Complete design threat model, not an audit verdict |
| Measurable phased roadmap exists | Complete: P1–P6 gates/deliverables/risks/validation |
| Unresolved/production-dependent questions explicit | Complete: decisions and risk register |
| Research available in repository | Complete: this docs/p0 package |
| Restrictions respected; stop after P0 | Complete: documentation only; P1 remains unstarted |

## Open questions, blockers and approvals

Before P1: owner architecture/runtime direction and isolated test authorization, Business admin access, auth component/license decision and target-representative structure.

Before production: confirmed patched supported runtime, actual theme/field/hook profile, approved providers/CDNs, proven source integrity/concurrency/recovery and staging/backup/restore evidence. Optional SEO/builders require named/versioned support.

Approve or revise D01–D08 in [decisions](decisions-and-risks.md). These are concrete review items; this report does not authorize or perform them.

## Recommended next phase

**P1 — Authentication and installation-profile proof**, only after owner review and authorization. Demonstrate a protected ChatGPT read/draft-write on a disposable site and establish one viable structural profile before building production operations. Stop here for owner review.
