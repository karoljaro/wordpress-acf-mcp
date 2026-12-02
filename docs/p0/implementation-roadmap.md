# Phased implementation roadmap

All phases after P0 are **proposed and unstarted**. Owner approval of significant decisions and authorization to proceed are required. No dates or effort estimates are invented.

The order follows the largest verified risks: establish authenticated client access and structural suitability first; then safe schema/read operations; then controlled writes/media; finally publication and production qualification.

## P0 — Research and decision package

- **Objective:** establish feasible capabilities, gaps, runtime policy and architecture.
- **Scope/deliverables:** this evidence-linked documentation set, alternatives, threat model and acceptance plan.
- **Dependencies:** governing documents and current primary sources.
- **Acceptance/validation:** every research scope mapped; actual versus unexecuted tests separated; source versions/conflicts and owner decisions recorded.
- **Risks:** external documentation changes, absent target-site inventory, no Business workspace demonstration.
- **Completion:** [completion report](completion-report.md) delivered for review. P0 completion does not close P1 gates.

## P1 — Authentication and installation-profile proof

- **Objective:** retire the two architectural uncertainties before product implementation.
- **Scope:** disposable WordPress/ACF/Adapter environment; narrow test-only ability; candidate OAuth integration; read-only owner-supplied/sanitized installation inventory; one representative source structure and the owner-provided Elementor/plugin duplicator's identity, version and supported callable API.
- **Dependencies:** approval of ADR/runtime direction, authorized Business workspace/admin, working isolated runtime, authorized test endpoint. No production modification.
- **Deliverables:** pinned dependency/license manifest; redacted OAuth/MCP exchanges; exact client profile; structural inventory/copy-profile proposal; final auth component decision or explicit fallback ADR.
- **Acceptance:** Business web links over OAuth, discovers only test tools and performs bounded read plus a synthetic draft write; no additional inference API/model. Revoked/expired/foreign tokens and unapproved publication fail. A raw generic-executor call cannot bypass restrictions. One independent client connects.
- **Validation:** both MCP eras, user identity mapping, refresh/revocation, permissions, routing/WAF behavior; actual field/schema/structure inspection on synthetic and sanitized representative data.
- **Risks:** OAuth library license/exposure gap, host rewrite restrictions, CIMD/callback mismatch, unknown builder or PHP 8.6 support.
- **Completion:** chosen auth layer meets security/license gates and documented structural profile is viable. If either fails, revise that boundary; do not begin P2 implementation under an unresolved core assumption.

## P2 — Authorized discovery and validated field contracts

- **Objective:** expose enough safe information for content preparation with minimal authority.
- **Scope:** fixed direct read tools, post/page search, sanitized context/schema, field capability classification; explicit runtime checks and dependency guards.
- **Dependencies:** successful P1 and owner-approved support profile/minimum runtime.
- **Deliverables:** versioned tool contracts, discovery implementation, field support table and real WP/ACF test fixtures.
- **Acceptance:** preparer without management rights discovers only permitted content/fields; source and target applicability differences are explicit. Unsupported/sensitive types are classified; no schema-write tools. Pagination and payload/nesting bounds work.
- **Validation:** DB/PHP/JSON fields; template/post-ID/taxonomy/status and custom rules; REST opt-in exposure; schema change detection; object permission negative tests.
- **Risks:** custom rule/editor-context dependence, private schema disclosure, overly broad native abilities.
- **Completion:** agreed field subset and contextual discovery pass integration/static/runtime checks with no writes to source definitions.

## P3 — Draft duplication and reliable content mutation

- **Objective:** create reviewable content while preserving approved structure and source integrity.
- **Scope:** inspect/prepare/apply flow, integration with the qualified existing duplicator, copy/exclusion profiles, field validation/patches, operation journal/idempotency and recovery. Update operation-owned drafts first.
- **Dependencies:** P2 contracts; approved representative theme/builder/source profile; chosen durable reservation/coordination primitive.
- **Deliverables:** draft workflow, journal/outcome lookup, explicit conflicts/recovery results, source/target integrity fixtures and native preview/edit links.
- **Acceptance:** new draft/new identity; intended structure retained; requested copy replaced; omitted fields preserved; source/unrelated write-set empty. Two parallel same-key requests create one outcome; changed payload conflicts. No generic status change publishes.
- **Validation:** complete merged-state ACF/custom validation, unknown metadata, shared blocks, relationships/bidirectional hooks, same-second concurrent edit, process crash and lost response after each durable stage. Editor/desktop/mobile preview comparison.
- **Risks:** missing callable duplicator API, source-specific location rules, builder-generated state, non-cooperating concurrent writers, hook side effects and partial rollback limits.
- **Completion:** all supported profiles pass source invariance and failure tests; unsupported profiles fail before unsafe writes. Residual concurrency restrictions are explicit and accepted. No claim of arbitrary existing-post editing.

## P4 — Authorized media discovery and import

- **Objective:** complete the image-selection-to-field-assignment path safely and within host budgets.
- **Scope:** library reuse; one owner-approved provider/resolver; provenance, dedup, resource limits and cleanup. Optional ChatGPT file-input path only after metadata tests.
- **Dependencies:** P2 authorization/schema, P3 draft ownership/journal, approved provider/hosts/rights and measured test environment.
- **Deliverables:** candidate search/resolution contract, hardened importer, metadata/provenance handling, dedup/recovery tests and resource measurements.
- **Acceptance:** authorized image can be found, retrieved as a suitable original/derivative, imported once and assigned by attachment ID. Existing/shared assets are unchanged. Missing original/rights yields a clear fallback; no arbitrary URL fetch.
- **Validation:** source URL versus landing page, redirect/DNS/IPv6/rebinding corpus, bad MIME/oversized/pixel-bomb files, decoder errors, concurrent imports, lost response and orphan cleanup. Record peak memory/time/storage.
- **Risks:** CDN/signed URLs, missing provider credentials, codec limitations, hosting egress controls and attribution changes.
- **Completion:** no internal-network fetch in controlled tests, enforced budgets, safe retry/cleanup and one real authorized source demonstration. If egress cannot be made safe, keep external import disabled and revisit isolation.

## P5 — Review, publication and complete workflow

- **Objective:** make the intended human-controlled workflow reproducible.
- **Scope:** validation report, residual inherited-content checklist, authenticated preview and review. Native WordPress publication is the first acceptable path; MCP publication requires a separately approved server-bound approval design.
- **Dependencies:** P3/P4 and owner-selected publication policy.
- **Deliverables:** full workflow evidence, reviewer/publisher permission model, approval audit and publication/recovery tests.
- **Acceptance:** authorized user creates a page/post from a source through ChatGPT, replaces content/media, reviews draft and explicitly publishes. Changed drafts invalidate approval; missing/replayed/wrong-target/wrong-user authorization fails. Source remains unchanged.
- **Validation:** end-to-end from clean fixtures, prompt injection in source/provider metadata, client confirmation settings, denial/cancellation, audit redaction, role changes and interrupted publication.
- **Risks:** assuming chat confirmation is server approval, unusable preview, hidden source-copy leftovers, external hooks on publish.
- **Completion:** one baseline Free-only workflow and all critical negative cases pass; no unattended publication. Any MCP publication work remains optional until explicitly approved.

## P6 — Production qualification and deployment proposal

- **Objective:** establish readiness for the actual installation; deployment itself remains a separately authorized action.
- **Scope:** staging parity, runtime/dependency updates, host budgets, security/operational review, backup/restore and rollback rehearsal.
- **Dependencies:** P1–P5 evidence, confirmed supported patched production runtime, actual sanitized target profile and host/admin cooperation.
- **Deliverables:** versioned release artifact/dependency inventory, compatibility/test report, runbook, rollback/disable procedure and deployment checklist.
- **Acceptance:** approved PHP 8.3–8.5 matrix (or revised policy) passes; target theme/plugin/hooks preserve structure; OAuth discovery/headers/cache policies work; quotas/log retention/rotation approved; restore rehearsal succeeds.
- **Validation:** actual production-equivalent SAPI/extensions/database/storage/WAF on staging, representative workflow and negative security cases; recheck current releases/advisories. P0 evidence alone cannot satisfy this gate.
- **Risks:** host upgrade outcome, missing licensed assets, upstream changes, unsupported builder and insufficient recovery capability.
- **Completion:** owner receives a concrete readiness verdict and deployment/rollback proposal. No production install, commit, push or release is implied by passing tests.

## Change control

Each phase closes with actual evidence, remaining limits and an explicit completion decision. A gate failure revisits the smallest affected design choice. Adding ACF PRO, paid APIs, a worker service, gateway, new builder support, broad existing-content updates or a lower PHP floor requires a justified scope/decision update.
