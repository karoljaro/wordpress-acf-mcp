# Functional coverage and gaps

These are capability assessments, not implemented features. N = native public primitive; C = custom policy/orchestration; E = installation/client-dependent validation. Source IDs resolve in [sources](sources.md). Phases refer to the [roadmap](implementation-roadmap.md).

| Requirement | Native coverage | Required gap handling | Evidence / validation gate |
|---|---|---|---|
| Search/list posts and pages | N: Core REST queries, pagination | C: authorized bounded results, MCP ability bridge | W10–W11; P2 role and pagination cases |
| Read content/configuration | N: raw edit-context fields and supported PHP APIs | C: secret filtering, structural manifest | W10–W11; P2/P3 source fixture |
| Custom post types | N: registration/REST controllers | E: capabilities, supports, ownership | A11; P2 inventory; unsupported types reported |
| New draft | N: insert/create APIs | C: force draft, scoped author, journal, replay protection | W14; P3 |
| Duplicate existing source | N: insert, metadata/taxonomy/ACF APIs; CLI --from-post | C: wrapper around owner-provided duplicator, safe profile/exclusions; custom copy only for verified gaps | W14–W16, D01–D02; P3 visual + integrity gate |
| Preserve source/layout | N: structured content and template primitives | C/E: side-effect detection, structure classification, shared-reference policy | A19, D02; P3 hashes and render comparison |
| Dynamic field/group discovery | N: ACF APIs and abilities | C: low-privilege filtered contextual schema | A10–A15; P2 no management capability |
| Context-dependent applicability | N: ACF location evaluation | C/E: source/target comparison and custom-rule handling | A15; P2/P3 ID/template/taxonomy/status cases |
| Read/write ACF values | N: ACF API, REST opt-in | C: explicit patch semantics, field-key binding and normalization | A14, A16; P2/P3 |
| Field validation | N: schema and ACF validation hooks | C/E: merged-state validation, hook parity and error mapping | A17; P2 malformed, required and custom-hook cases |
| Preserve omitted/unknown fields | N: partial value primitives | C: capability classification, exact preservation or block | A16; P3 round-trip |
| Media library search/reuse | N: REST media | C: ranking/filtering and authorization | W12; P4 reference tests |
| External image discovery | ChatGPT search can supply source leads; optional provider API | C/E: approved provider search/resolver | C06, F01; P4 real authorized source |
| Retrieve original files | N: safe HTTP helpers and sideload primitives | C: resolve provider ID, SSRF policy, bounded original download | F02–F04; P4 redirect/DNS/file cases |
| ChatGPT-supplied files | Client-specific file-parameter capability exists | C/E: metadata forwarding and download authorization; optional path | C05; P1/P4 adapter compatibility |
| Alt/title/caption/description | N: attachment fields | C: review and distinguish global asset metadata from page-specific alt | W12, A18; P4 |
| Attribution/dedup/optimization | N: image editor/subsizes | C: provenance, content hashes, safe reuse and quotas | F01, F05; P4 |
| Slug/title/excerpt | N: Core CRUD | C: validate scope/uniqueness and patch intent | W10–W11; P3 |
| SEO plugin data | Native only where installed plugin provides a supported contract | C/E: named/versioned adapter; no generic write guarantee | D03; separate supported-profile gate |
| Taxonomies/relationships | N: reference/assignment primitives | C: existing allowed objects only, no schema creation, side-effect policy | A19, W10; P3 |
| Validation/preview | N: field validators, native editor/preview | C/E: validation report and authenticated reviewer | W17; P3/P5 |
| Publication | N: status transition with capability controls | C: separate reviewed operation; approval bound to final revision | W10; P5 |
| Authentication | N: WP cookies/Application Passwords | C or dependency: MCP OAuth for ChatGPT | W13, M17, C03; P1 blocker |
| Authorization | N: object capabilities and ability callbacks | C: narrower scopes and operation restrictions | W05, M15; P1/P2 |
| MCP discovery/call | N: official Adapter + Abilities API | C: explicit tool list and read/write classification | M14–M16; P1 |
| Logging, retries, partial failure | Adapter observability hooks exist | C: durable operation journal, idempotency, concurrency and recovery | M16; P3/P5 |
| Other MCP clients | Adapter stdio and HTTP | E: protocol/auth profile per named client | M11, M14; P1 |
| No PRO or AI API subscription | Free ACF and existing ChatGPT client suffice conceptually | Avoid mandatory model/API service and unapproved paid providers | A03, C01–C04; P1 workspace demonstration |
| Portability/resources | PHP on existing WP process | E: supported profiles, host limits, patched stack | runtime matrix; P1/P6 |

## Scope boundaries

Initial support is one installation, posts/pages and a demonstrated subset of ACF Free fields. It is not unrestricted WordPress administration. Schema writes, theme generation, redesign, autonomous publication and multi-site management remain outside the approved initial scope.

A native primitive remains a custom integration gap when it lacks the required authorization, integrity or client contract. Conversely, a small wrapper should not duplicate Core's entire content/media API.

P0 evaluates all baseline requirements. P1 must validate authentication and target structural assumptions before costly implementation. A missing provider allowlist or unknown builder blocks its dependent feature, not unrelated read-only work.
