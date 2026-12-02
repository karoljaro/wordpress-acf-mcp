# MCP and ChatGPT integration feasibility

## Decision

**Feasible with an additional authenticated MCP layer; not a verified direct connection to an unmodified self-hosted WordPress Adapter.** No separately hosted model or additional OpenAI inference API subscription is required by the proposed remote HTTPS workflow. A real ChatGPT Business workspace demonstration remains a P1 gate. [C01–C03, M17](sources.md)

## Protocol and discovery

The latest official specification resolves to **2026-07-28**. Standard transports are stdio and Streamable HTTP. SSE can be a response encoding within Streamable HTTP; the older HTTP+SSE transport is a different mechanism. The modern revision replaces connection initialization/session state with request metadata and `server/discover`. Optional tasks/apps/extensions require mutual support, so they are not baseline dependencies. [M10–M11](sources.md)

Adapter 0.7.2's released version negotiator supports exact 2026-07-28 and 2025-11-25 schemas. It projects legacy 2025-06-18 and 2024-11-05 identifiers through the latter. It deliberately omits 2025-03-26 because of its batching requirement. Legacy `initialize` counterproposes 2025-11-25 to a modern-version request; modern clients instead use the per-request path. The router implements discovery separately. The isolated experiment confirmed only these negotiation functions, not HTTP conformance. [M14](sources.md)

Tools are discovered with `tools/list` and invoked with `tools/call`, using input schemas and structured results/errors. The Adapter default endpoint exposes three general meta-tools; public abilities are discovered and executed behind them. A custom Adapter server can expose an explicit set of abilities as distinct tools, giving clients visible operation-specific schemas and annotations. Slash-separated WordPress ability names are sanitized for MCP tool names. [M11, M16](sources.md)

Recommend a small fixed set of direct project tools, with dynamic ACF field schemas returned as data. This supports stable workspace tool review and server-side per-field validation without generating a tool per field. Proposed operations are discovery, source inspection, draft preparation/update, media candidate/import, validation/review and a separate publication action. These are responsibilities, **not approved API names or parameter contracts**.

## Current ChatGPT Business surface

Official documentation permits Business custom MCP read/write on **ChatGPT web**, managed by workspace admins/owners. Current UI describes adding a custom MCP server under Plugins without first enabling Developer Mode; older workspace app controls remain documented as legacy. Account/workspace restrictions can still block creation or use. Deep research remains read/fetch-only, and mobile is not the write-workflow target. Search/fetch tools are no longer mandatory for ordinary custom MCP conversations; company knowledge is a different read-oriented surface. [C01](sources.md)

The developer guide lists streaming HTTP and SSE with OAuth, no authentication, or mixed OAuth/no-auth. A Basic Application Password/custom-header configuration is not documented for this ChatGPT workflow. Static OAuth client credentials mean OAuth client ID/secret, **not** a WordPress username/Application Password. No-auth is unsuitable for private content or writes; mixed mode, if used, must expose no private schema or content through anonymous discovery. [C02–C03](sources.md)

Confirmations depend on action context and app permissions. They are not a guaranteed per-call publication receipt. Tool snapshots/dynamic discovery and admin refresh affect tool changes; version contracts and retain compatibility through reviewed updates. Do not rely on every newer MCP feature being implemented merely because the client accepts Streamable HTTP.

## Authentication gap and options

Core provides cookies/nonces for logged-in browser use and revocable Application Passwords over HTTPS for remote API clients. These are not an OAuth 2.1 authorization server. The Adapter site-owner guide confirms it does not add one; upstream issue #436 remains a proposal. WordPress.com OAuth/MCP is a distinct hosted service, not proof that arbitrary self-hosted WordPress has those features. [W13, M17](sources.md)

An authenticated ChatGPT integration needs:

1. Resource metadata and a useful bearer challenge.
2. Authorization server discovery, authorization-code flow with PKCE S256, exact callback validation, user login/consent and appropriate client registration.
3. Issuer/audience/expiry/scope validation and mapping to the intended current WordPress user on **every request**.
4. Renewal/revocation and tests for role changes, account deletion and concurrent refresh.

CIMD is preferred by the current MCP specification; DCR is deprecated but retained for compatibility. ChatGPT also documents preconfigured OAuth clients and DCR. Select the simplest supported profile after testing the actual workspace. OAuth 2.1 is referenced as an IETF draft by MCP; do not call it a finalized RFC. [M12, C03](sources.md)

| Approach | Assessment |
|---|---|
| Adapter + Application Password directly | Suitable for clients accepting Basic/custom headers; insufficient for the documented authenticated ChatGPT web setup. |
| Same-site OAuth library/component + Adapter | Lowest infrastructure footprint; preferred P1 candidate, subject to security, license and exposure gates. |
| Existing organization authorization server + same-site resource validation | Good when already available; requires explicit user mapping and resource/audience integration. |
| External OAuth gateway | Feasible fallback if host/library constraints prevent a safe same-site layer; adds service ownership, secrets and another availability boundary. |
| Unauthenticated endpoint or credential inside tool arguments/URL | Reject for protected workflow. |
| Secure MCP Tunnel | Official private-network option, but needs a running client, Platform organization/key and permissions. Do not assume it satisfies the no-additional-API-account requirement or is a cost-free default. |

[C04](sources.md) establishes the tunnel prerequisites; no tunnel or public endpoint was created.

## Candidate authentication component

WP Media `mcp-oauth` **v2.0**, released 2026-10-07, is a reusable WordPress OAuth component designed around Adapter >=0.7. Released source includes PKCE, CIMD publisher restrictions, discovery, bearer-to-user mapping, refresh/revocation and audience checking. It is evidence that a same-process design is practical, not a validated dependency for this project. [O01–O04](sources.md)

Adoption gates:

- Its default trusted publishers cover Claude; explicitly support the exact documented ChatGPT client metadata/callback profile. Do not open arbitrary CIMD URLs.
- It registers the general discover/info/execute meta-tools at a fixed OAuth resource route, with a broad `mcp` scope. Prove a supported narrow tool/execution allowlist; hiding tools in ChatGPT is insufficient if generic execution remains reachable.
- Audit concurrency, issuer/resource binding, refresh replay, consent and revocation behavior. Comments asserting atomicity are not test results.
- Resolve LICENSE GPL v3 versus manifest/README GPL-2.0+ declarations before distribution.
- Supply project audit logging independently of its debug-gated diagnostics.
- Test against pinned Adapter 0.7.2 and actual hosting rewrites/WAF behavior.

Do not modify its source or silently accept those risks. If its public extension surface cannot meet the controls, select another maintained component/provider or an approved gateway. League OAuth server 9.5.0 is a maintained general library, but using it still requires WordPress consent, storage, metadata and identity integration; it is not a ready-made MCP OAuth replacement. [O05](sources.md)

## Sensitive actions and other clients

Prefer ordinary authenticated WordPress publication after reviewing the prepared draft for the first release. An MCP publication action can follow only with a server-recorded approval bound to user, site, target revision and reviewed payload, expiring and consumed once. It must recheck capabilities and reject changed content. A model-supplied `confirmed: true` cannot establish human approval.

Other clients can use direct HTTP with Application Passwords or local WP-CLI stdio; stdio inherits the selected local user's authority and is not a secure public gateway. A Node-based stdio proxy can help a desktop client but is not run by ChatGPT web. Validate at least one named independent client and both protocol eras. No MCP sampling or server-side model calls are needed.

## P1 connection proof

Use a synthetic WordPress site and authorized Business workspace: connect with OAuth, discover only intended tools, perform a bounded read and draft-only write, then demonstrate token expiry/refresh/revocation and denied publication. Record exact client surface, protocol revision, dependency versions and redacted exchanges. Prove the default/general executor cannot bypass restrictions. Until then, authentication implementation selection and end-to-end compatibility remain open.
