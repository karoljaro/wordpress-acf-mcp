# Architecture decision proposal

Decision ID: **P0-ADR-001**. Status: **proposed; owner approval required before implementation**.

## Recommended architecture

A **small WordPress integration plugin** owns the content workflow and policies, uses the **Core Abilities API** for bounded operations, and exposes them through the **official MCP Adapter's HTTP transport**. Add an OAuth resource/authentication layer colocated with WordPress where a maintained component passes P1. Use an existing organizational authorization server if suitable. A separate gateway is a fallback, not an assumed requirement.

This is a same-process application with clear responsibilities, not a new independent AI service. ChatGPT Business performs language generation/reasoning. WordPress remains the authority for identity, capabilities, content and media. No additional inference API, model hosting, broker, container service in production, or separate database is required by the baseline proposal.

```mermaid
flowchart LR
    U["Owner / editor"] --> C["ChatGPT Business web"]
    U --> R["WordPress authenticated review"]
    C -->|"HTTPS MCP + bearer"| A["OAuth resource validation"]
    AS["Authorization server and consent"] --> A
    A --> M["Official MCP Adapter: explicit tools"]
    M --> B["Project Abilities and workflow policies"]
    B --> W["WordPress + ACF public APIs"]
    W --> DB["Existing database and media storage"]
    B --> J["Durable operation journal"]
    B -->|"Approved candidates only"| F["Bounded media retrieval"]
    F --> P["Authorized provider / CDN"]
    R --> W
```

The content workflow should call the owner-provided Elementor/plugin duplicator through a supported API, then validate/apply permitted replacements. Its exact identity and callable contract are P1 inventory gates. A custom copy engine is a gap-driven fallback, not the starting implementation.

The OAuth component may run in the same WordPress process. Diagram boxes identify responsibilities, not mandatory services or source directories. The journal lives in the existing WordPress storage boundary; its durable locking/idempotency mechanism must be selected and proved at P1/P3. All same-process PHP code shares host authority; a plugin/module boundary is not process isolation.

## Why this follows the evidence

- The Adapter already supplies HTTP/stdio protocol mapping and both current and older revision profiles; a replacement wire implementation would duplicate maintained work. [M14](sources.md)
- Existing duplication integration is preferred per the owner's clarification; a wrapper supplies the project's additional safety contract [D01, D04–D05](sources.md).
- ACF and Core public APIs are best accessed in-process for dynamic definitions, hooks and structural data not exposed through REST. An external REST-only server still needs site-side support for private builder/field context. [A15–A17, D02](sources.md)
- Native ACF discovery/CRUD does not fully cover least-privilege built-in page workflows or safe duplication; small project abilities fill verified gaps. [A10–A13, W04](sources.md)
- ChatGPT needs additional OAuth functionality for an authenticated remote connection; Core + Adapter alone is insufficient. A third-party component demonstrates colocated feasibility, with unresolved adoption gates. [C03, M17, O01–O04](sources.md)
- External downloading can begin as bounded synchronous requests. A worker/queue service is justified only by measured host limits or unresolved egress/decoder isolation, not by the presence of AI.

## Alternatives evaluated

| Alternative | Strengths | Material costs/limitations | Verdict |
|---|---|---|---|
| Unmodified Core + ACF + Adapter | Most native, minimal project code | OAuth gap; broad management schemas; incomplete built-in content abilities; no preservation/recovery policy | Insufficient alone. |
| Preferred plugin + Adapter + same-site OAuth | Direct API/hook access; one deployment boundary; low idle overhead; portable public primitives | WP compromise has broad authority; host CPU/memory shared; OAuth component must qualify | Simplest credible fit, conditional on P1 gates. |
| External standalone PHP MCP server over REST | Official SDK available; separate process and deployment lifecycle | Extra service/secrets/network; custom site-side endpoints still likely for context/builders; duplicate contracts | Use if installation forbids plugin transport or separation solves a demonstrated constraint. |
| Thin external OAuth gateway + plugin operations | Can reuse existing identity/edge infrastructure | Another trust/availability boundary; user mapping and resource binding; credential custody | Fallback for host/auth limitations. |
| Plugin with entirely custom MCP implementation | Full wire control | Protocol/security maintenance duplicates Adapter; compatibility burden | Reject without a concrete Adapter limitation. |
| Modular monolith framework | Familiar layering, optional queue facilities | Framework/container/DI burden not justified by current scope | Keep responsibilities distinct inside small plugin; no framework mandate. |
| Microservices/media workers | Separate download/decoder resources; independent scaling | More languages/processes, queues and failure modes; costs/operations | Defer until measured workload or security constraints justify isolation. |
| Existing broad WordPress AI/MCP suite | Many ready operations, sometimes OAuth/undo | Much larger exposed surface; advertised ACF/builder support not proof of this workflow; licensing and recovery differences | Possible future comparison, not baseline; native-first narrow design is easier to validate. |
| Existing Elementor/plugin duplicator + narrow wrapper | Reuses the mechanism the owner plans to provide; preserves builder-specific logic | Must verify callable API, draft behavior, ACF/meta exclusions and side effects; Elementor Host restrictions matter | Preferred duplication backend after P1 qualification; custom copy only for a demonstrated gap. |
| WordPress.com hosted MCP / platform migration | Hosted auth/integration | Different hosting/account and possibly paid plan; arbitrary self-hosted ACF data not guaranteed | Not assumed or required. |

## Internal responsibilities

Keep five boundaries explicit without prescribing a directory tree:

1. **Authentication/authorization:** bearer identity, capability checks, operation scope and human review.
2. **Discovery/normalization:** bounded WordPress/ACF context and editable versus preserve-only schema.
3. **Content workflow:** inspect/plan/apply/validate/recover, copy profile and revision checks.
4. **Media:** provider resolution, SSRF/file policy, provenance/dedup and import journal.
5. **Transport/observability:** Adapter mapping, stable output contracts and redacted audit events.

Separate operation policy from MCP serialization so the same logic can be tested locally and used by another compatible client. Do not create speculative interfaces for every field/builder; add a profile only for a demonstrated installation need.

## Exposure and publication policy

Use explicit distinct tools for read, draft write, media import and publication. Disable the default/general executor or enforce the same allowlist at every reachable executor, ability REST route and alternate transport. Public REST/schema visibility is a separate exposure decision. Narrow capabilities must remain valid even if someone bypasses ChatGPT and calls HTTP directly.

Default permission is content preparation, not publication or schema administration. Prefer a native WordPress editor review/publish step first. Later MCP publication must be independently authorized and bound to the reviewed revision. No general SQL/HTTP/command/filesystem tool is exposed.

## Storage, recovery and operational cost

Use existing WordPress content/media APIs. Durable operation records must hold ownership, request hash, stage, target IDs, revision fingerprints and recovery information; design their retention and atomic reservation before implementation. A custom table is not automatically needed; neither are post-meta/transient get/set sequences automatically sufficient for concurrency. Select the smallest supported mechanism that passes multiworker/crash tests, document any justified schema migration and avoid direct SQL manipulation of content tables.

The baseline adds application requests, modest journal storage and media processing to existing hosting. Costs remain ChatGPT Business, existing hosting/storage/bandwidth and optional approved source APIs. No estimate is made without traffic/host data. Source/decoder isolation or long jobs can justify a separate worker later.

## Licensing and dependency gate

Core, ACF Free and Adapter are compatible open-source building blocks for an appropriately licensed plugin. Final distribution licensing must follow actual chosen components and notices; WP Media's conflicting declarations block adopting it as-is. Do not introduce any paid OAuth feature or image provider without approval. Use pinned stable release evidence and dependency review rather than default-branch promises. [M02, A03, O02](sources.md)

## Decision consequences

The recommendation minimizes infrastructure while retaining custom work that protects the core use case. It does **not** promise automatic support for every theme/builder or a ready OAuth implementation. P1 must prove the authenticated ChatGPT path and one target-representative structure. If either fails, revisit the smallest affected boundary; do not proceed with a generic all-metadata copy or unauthenticated endpoint.
