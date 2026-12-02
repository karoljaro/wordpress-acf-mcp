# Media discovery, retrieval and import

## Capability split

ChatGPT can reason about image suitability and, when search is available, supply source leads/citations. Search results are not a guarantee of downloadable original files, permissions or stable image URLs. MCP carries tool arguments/results; it is not an image search provider or a transferable ChatGPT filesystem. WordPress supplies the library, attachment APIs and image-processing primitives. Provider resolution, authorized retrieval, deduplication and recovery belong to the integration. [C06, W12, F02–F05](sources.md)

Current ChatGPT documentation also supports **file inputs** through `_meta["openai/fileParams"]`: a declared file object has `download_url` and `file_id`, with optional `mime_type` and `file_name` properties declared in its schema. This is a useful client-specific upload route, not a guarantee that every search result or generated image becomes an authorized file input. Test Adapter preservation of this metadata and the actual Business surface. Never accept a `sandbox:` path, preview link or citation identifier as a server-local file. [C05](sources.md)

## Proposed selection flow

1. Search the existing WordPress library first using its native queries and metadata. Return bounded candidate IDs, dimensions, format, caption/alt and provenance when available.
2. If unsuitable, search an owner-approved provider/catalog through a narrow tool, or let ChatGPT provide a source landing page/provider identifier.
3. Resolve the candidate **server-side** using that provider's documented API/download flow. Return an opaque candidate handle bound to provider, source record, permitted original/derivative and attribution.
4. Ask the user to select when suitability or source rights are uncertain. Import only the validated handle; a textual model assertion cannot authorize a new domain.
5. Bind the resulting attachment ID to the intended draft/field after validation; provide a reviewable result and outcome ID.

Openverse is a documented optional discovery source: its image records include a file URL, source landing page, creator/license and attribution fields. It is an index, not proof that a file remains downloadable or is approved for the particular site. Respect rate/pagination limits and verify the underlying source. Do not add a mandatory JavaScript SDK; PHP's HTTP API can call a provider directly. No provider is approved by this P0. [F01](sources.md)

| Input available from ChatGPT | Integration behavior |
|---|---|
| Existing attachment ID | Verify accessible image and reuse. |
| Approved provider ID + asset ID | Resolve via provider contract, validate original candidate, import. |
| Approved landing-page URL | Use a specific resolver or ask for an asset/upload; no generic authenticated scraping. |
| Direct URL | Accept only under explicit configured host/path policy; revalidate actual transfer. |
| Properly authorized ChatGPT file input | Optional temporary download flow after client/metadata tests. |
| Thumbnail, citation, inaccessible URL or generated-image reference only | Explain the missing original; use authorized provider/library or user upload. Do not fabricate a URL. |

A provider's thumbnail may be adequate for selection but not for final import. Prefer original or a provider-approved sized derivative meeting layout constraints; record which was used. Respect signed URL expiry and provider download-attribution requirements. Source authentication stays server-side and must not be inherited across redirects.

## Authorized-source policy

The owner states permission exists for intended sources, but no concrete domains/providers were supplied. Before external import, approve exact providers, download/CDN hosts, schemes/ports, path restrictions, credentials, reuse terms and attribution requirements. Search-provider permission does not automatically approve every indexed image host. A source may be public but unauthorized under project policy.

Record provider asset ID, original landing page, resolved/final download host, retrieval time, creator/license/permission reference, attribution text, byte hash and transformation history. Store provenance in dedicated integration-owned metadata through WordPress APIs. Signed download URLs/secrets are not durable public provenance or log fields.

## SSRF and redirect boundary

Use `wp_safe_remote_get()` as a primitive; it and `wp_http_validate_url()` do not implement the complete project policy. Native rules permit more protocols/ports than the proposed HTTPS-only importer, and WordPress filters can relax restrictions. [F02](sources.md)

Proposed importer controls:

- HTTPS on approved ports, no URL credentials, no arbitrary IP literals, no unsupported schemes.
- Canonical host matching, approved provider and CDN hosts separately; reject deceptive userinfo, encoding and trailing-dot variants unless canonicalized safely.
- Resolve and validate all relevant A/AAAA answers; deny loopback, private, link-local, metadata-service, multicast, reserved and IPv4-mapped IPv6 destinations.
- Disable automatic redirects; follow a small bounded count only after validating each destination. Strip credentials when origin changes and never send WordPress bearer/cookies to media hosts.
- Address DNS rebinding between validation and connection through a transport/network egress policy proven against the actual host. A prior DNS lookup alone is insufficient.
- Recheck temporary ChatGPT file URLs against the supported download policy; do not globally allow arbitrary signed URLs.
- Set download deadlines/byte limits while streaming to controlled temporary storage; a Content-Length or HEAD response is advisory, not enforcement.

If the hosting environment cannot enforce the destination boundary, external imports remain disabled or require an approved egress component. This is a conditional need for infrastructure, not an automatic reason to add a gateway.

## Validation, optimization and metadata

Validate actual bytes independently of file extension and claimed MIME. Combine a small raster-format allowlist, native file checks, decoder recognition, dimensions/pixel bounds and safe generated filenames. SVG, executable/polyglot payloads, archives and unsupported/animated formats should be rejected initially. Decoder libraries and image delegates must be patched; recognition is not proof of harmlessness. [F04](sources.md)

Start with JPEG/PNG/WebP where the installed GD/Imagick stack supports them. AVIF or other formats require host-specific encode/decode testing. Use Core sideload/attachment creation and image subsizes after validation. Core offers resize/quality primitives and responsive derivatives, not a general external deduplication or optimization service. Retain the approved source original when required; do not repeatedly recompress existing assets. [F03, F05](sources.md)

Proposed initial limits for measurement, not verified hosting capacities: 10 MiB downloaded bytes, 20 megapixels, 10,000 pixels per edge, 3 redirects, 15-second network budget and one image-processing task per operation at a time. P4 must lower these to fit PHP memory, web-request deadlines and generated image sizes. Do not infer decoder memory from compressed file size. Record peak memory, processing time, derivative count and disk growth.

Alt text is contextual accessibility content; attribution belongs in an appropriate caption/credit mechanism, not automatically in alt text. An attachment's metadata is shared by other pages. Reusing an asset should not silently change its global caption/alt; prefer page-local alt when the renderer supports it, or request explicit asset-metadata authorization. Do not reparent reused attachments to imply exclusive ownership.

## Deduplication and recovery

Use a normalized provider/asset identifier before download and a SHA-256 byte hash after download. URL equality alone fails for signed/CDN links; filename equality is not content equality. Cross-provider identical bytes can have different rights/provenance and must not silently merge those records. Perceptual similarity is optional later, with no automatic destructive merge.

Reserve import idempotency before work. Concurrent imports of the same candidate must resolve to one eligible asset or a documented conflict. Never trust a client-supplied hash without hashing received bytes. Dedup reuse also requires permission and no unresolved provenance mismatch.

Import stages are candidate resolved, downloaded, validated, attachment created, derivatives generated, provenance saved and reference assigned. Journal attachment IDs as soon as created. On error, remove owned temporary files and quarantine/report an incomplete owned attachment; delete only when ownership and lack of references are established. Never delete existing shared media because a later draft update failed. A lost response is resolved by operation lookup, not a second upload.
