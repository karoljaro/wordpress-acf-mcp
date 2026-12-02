# Initial security analysis and threat model

Status: **design model of a proposed system**, not a vulnerability scan or production security assessment. No production system was contacted or tested. There is no project runtime code yet.

## Evidence and scope

Baseline invariants come from AGENTS.md §§7–10, 14 and project-assumptions.md §§12–13. The actual repository contains documentation and IDE configuration only. Upstream control observations are identified below; proposed controls must be implemented and validated later. Source IDs refer to [sources.md](sources.md).

In scope: ChatGPT Business web, other authorized MCP clients, WordPress/ACF operations, OAuth integration, external media, journal/logs and authenticated human review. Out of scope: exploiting production, arbitrary administration, multi-tenant hosting isolation, a compromised operating system, and security certification of every upstream package. Same-process malicious plugins have WordPress's authority and cannot be isolated by this plugin.

## Actors and assets

Trusted actors: project owner, authorized content preparer, separately authorized publisher, host administrator and reviewed dependency maintainers. A client/LLM can be mistaken or influenced and is not an authorization authority.

Potential attackers: unauthenticated internet client; authenticated user with lower privileges; holder of a stolen bearer token; malicious content/media publisher; compromised client/plugin/dependency; concurrent legitimate editor.

Protected assets: source-page integrity; draft and publication state; field structures; shared relationships/media; private content/schema/user data; credentials/signing keys; host network and filesystem; CPU/memory/storage availability; operation and approval records; provenance and audit evidence.

## Trust boundaries and flows

| Boundary | Data/authority crossing | Required invariant |
|---|---|---|
| Human ↔ ChatGPT | Intent, retrieved content, candidate choices | Model text cannot confer WordPress rights or establish a human publication receipt. |
| ChatGPT/other client → HTTP ingress | MCP metadata, arguments, bearer tokens | TLS; limits; exact protocol handling; authenticated identity before private access. |
| OAuth authorization server → resource layer | Codes/tokens, issuer, audience and scopes | Verify token claims/current grant, resource binding and revocation; no foreign-token passthrough. |
| Resource layer → WordPress user | Identity mapping and granted scope | Map to one intended site/user; scopes only restrict effective capabilities, never expand them. |
| Adapter → ability/business operation | Validated args and operation identity | Every entry point enforces object permission, allowed operation and state. |
| Content operation → Core/ACF/hooks | Post/field values, references | Source/shared objects remain unchanged unless separately authorized; unsupported side effects block. |
| Importer → provider/CDN/DNS | Candidate identifiers, HTTP requests/files | Destination and download independently validated; no internal network or credential disclosure. |
| Decoder → temporary/uploads storage | Untrusted compressed bytes | Bounded files/pixels/time, patched decoder and safe names; no executable uploads. |
| Journal/reviewer → mutation/publication | Expected revision and approval record | Durable ownership, replay-safe operation, exact approved state and recovery trace. |
| Application → logs/backups/build | Diagnostic metadata, packages, secrets | Redact credentials/private payloads, restrict access/retention, review build scripts and supply chain. |

Core and ACF APIs are not separate security principals. Calls to public PHP persistence functions still run with full plugin authority; check capabilities before invoking them. WordPress REST, Abilities REST, MCP, local CLI and any recovery path must not provide inconsistent policy.

## Prioritized threat scenarios

Priorities express design urgency, not validated vulnerability severity.

| ID / priority | Attacker, input and reachable path | Potential impact | Required control and validation |
|---|---|---|---|
| S01 Critical | Unauthenticated caller or stolen token → exposed MCP route | Private data access or unauthorized writes | Deny anonymous private tools; validate signature/issuer/audience/expiry, current user/grant and capability; negative HTTP tests. |
| S02 Critical | Low-privilege client → generic executor/schema abilities | Privilege expansion, schema changes, unintended publication | Explicit operation allowlist across all routes/executors; no management role for field discovery; bypass tests against raw HTTP and ability REST. |
| S03 Critical | Malicious source text → LLM → write/publish args | Prompt-induced destructive/public action | Retrieved text treated as data; draft-only preparer; server-owned review bound to final revision; injected instructions cannot satisfy approval. |
| S04 Critical | Media candidate/redirect/DNS response → importer | Internal network access, metadata/credential theft | Approved resolvers, all-hop host/IP checks, TLS and credential stripping, validated connection/egress policy; controlled IPv4/IPv6/rebinding tests. |
| S05 High | Malformed/polyglot/image bomb → decoder/upload | Resource exhaustion, unsafe file execution or decoder exploit | Raster allowlist, actual-byte/decode validation, pixel/byte/time limits, patched libraries and executable upload denial; fixture corpus. |
| S06 High | OAuth malicious client/redirect/CIMD metadata | Consent bypass, code/token theft, SSRF | Trusted publishers or preregistration, exact redirects, PKCE S256, one-use codes/state, metadata fetch policy and per-client consent; negative OAuth tests. |
| S07 High | Stolen bearer/refresh token or repeated code | Unauthorized repeated operations | Short-lived bearer grants, TLS, revocation and refresh rotation/reuse handling; code single use; independent business idempotency. Bearer theft remains residual risk. |
| S08 High | Retried create/import after lost response | Duplicate content/media or inconsistent state | Durable atomic operation reservation, canonical request hash and outcome lookup; parallel requests/crash-after-write tests. |
| S09 High | Concurrent editor/client → read-modify-write | Lost changes or publication of unreviewed content | Fingerprints, ownership/locks and approval invalidation; same-second changes; document non-cooperating-writer limitation. |
| S10 High | Source with bidirectional fields/shared builder references → save hooks | Source or unrelated object changed | Preflight reference graph/profile, preserve-only or reject unsupported side effects; observe complete write set in fixtures. |
| S11 High | Failure between file/post/ACF stages | Orphans, incomplete content, unsafe retries | Stage journal, non-public failure states, owned-resource compensation and restart reconciliation; failure injection per stage. |
| S12 High | Compromised package/build hook or host admin | Code execution, credential theft | Trusted pinned distribution, artifact hashes, license/advisory review, Composer script/plugin review; no third-party source edits. |
| S13 Medium–High | Authenticated high-rate client → queries/media/initialize | Hosting exhaustion | Per-user/site quotas, pagination/response bounds, bounded nesting and media serialization; load tests within host budgets. |
| S14 Medium–High | Retrieved HTML/schema/provenance → tool response/review/log | XSS, private data/secret disclosure | Contextual escaping, WordPress sanitization, field filtering, redacted structured logs and restricted preview; malicious metadata fixtures. |
| S15 High | Client swaps site/target/reference/approval handles | Confused deputy or cross-object writes | Bind operation and candidate/review handles to actor/site/target/revision; opaque signed/unguessable identifiers; cross-user/site tests. |

Residual risk: legitimate users may authorize poor-quality content; a compromised WordPress plugin/host can bypass same-process controls; image decoders can have unknown flaws; client-side confirmations are not server evidence; stale remote source rights/URLs require revalidation.

## Authorization and publication requirements

Use per-object WordPress meta-capability checks, post-type create/edit capabilities, term assignment and `upload_files` where needed. A project operation scope limits access further to approved post types, source sets, target drafts and field types. Avoid using role names or `manage_options` as a content-editing shortcut.

Separate content preparer from publisher. First-release publication may use the ordinary native editor, under its own logged-in human session. For MCP publication, require a server-recorded human action that binds exact target fingerprint and intended status. Reject expired, replayed, wrong-user/site or changed-draft approvals. Recheck all capabilities at execution. Do not expose deletion initially. Neither MCP annotations nor “confirmed” arguments are security controls.

Native ACF field-group listing requires its configured management capability [A10](sources.md). The Adapter supports separate transport and ability permission checks, and released `HttpTransport::check_permission()` returns false on callback errors [M15](sources.md). Preserve these controls; the outdated fallback description in its guide must not become an implementation rule.

## Authentication and credential policy

OAuth discovery/consent/token handling must satisfy the common ChatGPT/MCP profile [C03, M12](sources.md). Do not put credentials in prompts, tool arguments, query URLs or logs. Store keys outside version control using host-supported secret configuration, restrict filesystem access and plan rotation. Revoke grants independently; test role demotion/deletion and site changes. Sessions/opaque operation IDs are not credentials.

An OAuth gateway, if chosen, must not accept a token minted for another resource or forward that token as WordPress authority. Explicit identity/grant mapping and least-privilege downstream credentials are required [M13](sources.md). Access/refresh-token concurrent behavior requires tests; read/check/write sequences and comments do not prove one-use atomicity.

WP Media v2.0 has a broad scope and fixed resource route, so the project needs separate operation authorization even if token authentication succeeds. Its debug-gated logs are insufficient as the application's audit record. License and narrow-exposure gates remain open [O02–O04](sources.md).

## Logging, integrity and retention

Proposed audit fields: operation ID, authenticated actor, site, tool/version, target/source IDs, time, request fingerprint, before/after fingerprints, stage, outcome, approval reference and recovery action. Avoid full content, bearer tokens, raw signed URLs, cookies, passwords and image binaries. Log failures and denied writes without exposing sensitive existence data.

Maintain a restricted durable audit record independent of general debug logging. Define retention and owner access; bound storage and redact exported evidence. Ordinary application logs are not inherently tamper-proof against host administrators. Backups protect availability but do not by themselves prove source integrity or rollback of external effects.

## Security validation and release gate

Use only synthetic/local or explicitly authorized staging systems. P1 validates OAuth and exposure; P2 validates permissions/schema; P3 validates source integrity/idempotency/concurrency; P4 validates importer SSRF/files/resources; P5 validates approvals/recovery; P6 validates full stack, backups and operations.

Release requires no unresolved critical authorization/publication/SSRF paths, no unbounded importer, demonstrated source invariance and failure recovery, a patched supported runtime and reviewed dependency licenses. Findings from future testing must be recorded with actual evidence; this threat model does not assert that proposed controls already exist.
