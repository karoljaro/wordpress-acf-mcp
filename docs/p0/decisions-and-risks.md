# Required decisions, environment questions and risks

P0 does not require these to be answered to deliver the research. They gate implementation or production. No assumption document has been silently changed.

## Owner decisions

| ID | Decision requested | Recommendation | Needed by |
|---|---|---|---|
| D01 | Approve P0-ADR-001 architecture direction | Narrow WordPress plugin + official Adapter + qualified colocated OAuth; gateway only for a proved limitation | Before P1 |
| D02 | Resolve runtime conflict | Primary dev 8.5.13/current patched 8.5; project minimum 8.3; 8.6 exploratory, 8.1/8.2 diagnostic only | Before implementation/tool lock |
| D03 | Authorize P1 and test-workspace access | Disposable site and Business web test; no production writes | P1 |
| D04 | Choose publication approval channel | Native authenticated WordPress editor first; later independent server-bound MCP approval if required | P3/P5 |
| D05 | Approve initial supported structure/field profile and duplicator integration | Reuse the provided Elementor/plugin duplicator after API/fidelity tests; custom copying only for a demonstrated gap | P2/P3 |
| D06 | Approve external media providers/hosts and reuse policy | Existing library first; one explicit provider resolver, no arbitrary web importer | P4 |
| D07 | Approve OAuth component/distribution license | Resolve candidate license and narrow-tool integration; do not adopt v2.0 unchanged | P1 |
| D08 | Approve operations policy | Quotas, audit retention, recovery ownership, source-integrity response and concurrency restrictions | P3/P6 |

D02 conflict: AGENTS.md and project assumptions specify intended PHP 8.6 and provisional 8.1–8.6; README specifies 8.5.13 and 8.1–8.5; the task repeats 8.6/8.1–8.6. Local CLI is 8.5.13. Research recommendations are pending approval; the governing files remain unchanged.

## Information needed from the environment

| ID | Unknown / why it matters | Required evidence |
|---|---|---|
| E01 | Exact WordPress, ACF distribution and installed versions | Authorized inventory/export. Owner's “latest stable” and ACF 6.7.0 are supplied facts, not live verification. |
| E02 | PHP upgrade result, vendor patches, web/CLI differences | Host confirmation of branch/patch/SAPI/extensions and maintenance responsibility. PHP 8.1.34 alone is blocked. |
| E03 | Exact Elementor/plugin duplicator, theme, SEO, localization, forms and custom storage | Owner plans a duplicator; confirm its name/version, host restrictions and supported callable API with sanitized inventory/source. Do not infer it from an admin button. |
| E04 | ACF definitions/local JSON/PHP, location/custom hooks | Sanitized exported definitions and relevant extension behavior; identifies bidirectional/source-ID/custom-rule conflicts. |
| E05 | Hosting/WAF/CDN/routing | Test origin/.well-known/REST reachability, Authorization forwarding, caching, egress/DNS and file quotas. |
| E06 | Business workspace rights/client surface | Admin/owner creation permission, allowed custom MCP/write actions and exact OAuth client behavior. |
| E07 | Actual media sources/rights/credentials | Approved provider/CDN allowlist and attribution/download rules. General permission is insufficient. |
| E08 | Editorial roles, draft review and concurrent writers | Who prepares/publishes; other integrations/active editors; native preview usability. |
| E09 | Workload and retention | Expected page/media sizes, request frequency, acceptable latency, disk/memory budget and recovery window. |
| E10 | Optional SEO/CPT support | Exact plugin/version/post-type APIs and required fields; no universal SEO write promise. |

Obtain these via owner/host-provided information or a separately authorized read-only inventory. P0 did not inspect the production installation.

## Risk register

| ID | Risk / likelihood on current evidence | Impact | Mitigation / gate |
|---|---|---|---|
| R01 | Unmodified Adapter cannot authenticate ChatGPT as required / verified gap | Primary workflow blocked | P1 OAuth proof; no no-auth workaround |
| R02 | Third-party OAuth component cannot meet narrow exposure/license requirements / open | Security/distribution blocker | Qualify or select alternative; fallback ADR |
| R03 | Target builder/meta/ACF context unknown / high uncertainty | Broken layout or incorrect fields | P1 inventory + P3 versioned profile |
| R04 | PHP 8.1 stays in production / owner-reported current state | Unsupported deployment | Confirm upgrade and latest security patch |
| R05 | PHP 8.6 support assumed from package constraints / verified evidence gap | Runtime failures | Exploratory lane; promote only after evidence |
| R06 | Hooks/shared references modify source or other objects / known mechanism | Integrity violation | Preflight reject, write-set tests and explicit profile |
| R07 | Plugin-only lock fails to coordinate external writers / known limitation | Lost edits/unreviewed publication | Operation-owned drafts, conflict checks, prove coordination; restrict support |
| R08 | Provider URLs/redirect/DNS insufficiently validated / design threat | SSRF or credential theft | Bounded resolver and egress tests; disable importer if boundary cannot be enforced |
| R09 | Image decoding exhausts shared hosting / environment-dependent | Site availability | Measure limits; serialize work; isolate only if justified |
| R10 | Client confirmations treated as publication authority / design threat | Unintended publication | Native review or one-use revision-bound server approval |
| R11 | Default ability exposure expands after plugin update / plausible | New private/write surface | Explicit allowlist and raw bypass tests on updates |
| R12 | Upstream versions/client docs drift / expected | Stale contracts or advisories | Revalidate at phase entry and deployment |

## Blocking versus non-blocking

**Implementation gates:** owner architecture/runtime approval, functioning isolated environment and P1 auth/profile proof. The candidate OAuth component is not approved by this research.

**Production blockers:** unsupported/unpatched runtime, unresolved authentication/license or generic execution bypass, unsupported required source structure, missing authorized media source, failed concurrency/source/recovery/security gates, or no staging/restore evidence.

**Deferred optional scope:** PRO-only editing, multi-installation management, broad SEO integrations, arbitrary builder support, paid sources, hosted AI/model services, asynchronous workers and public app-directory distribution. None is needed just to complete P0.

No open question is treated as permission to install software, change production, alter AGENTS.md, commit/push or start the next phase.
