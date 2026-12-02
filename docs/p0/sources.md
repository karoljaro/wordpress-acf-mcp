# P0 source register

All sources were retrieved or inspected on **2026-12-02**. Dates below are publication/release dates when verified, not dates inferred from search ranking. Undated API references are live documentation. No secondary article is used to establish a capability.

## Releases and authority

| ID | Primary source | Version/date and use |
|---|---|---|
| W01 | [WordPress release archive](https://wordpress.org/download/releases/) and [7.1.5 announcement](https://wordpress.org/news/2026/11/wordpress-7-1-5-release/) | Latest stable observed: 7.1.5, 2026-11-18; security release. 7.2 is forthcoming, not the stable baseline. |
| W02 | [WordPress PHP compatibility table](https://make.wordpress.org/core/handbook/references/php-compatibility-and-wordpress-versions/) | 7.1 lists PHP through 8.5; 8.6 absent. |
| W03 | [7.1 hosting compatibility](https://make.wordpress.org/hosting/handbook/compatibility/version/7-1/) | Release 2026-08-19; PHP minimum 7.4. Old database minima are compatibility floors, not deployment recommendations. |
| W04 | [Core abilities source](https://github.com/WordPress/wordpress-develop/blob/7.1.5/src/wp-includes/abilities.php) | Tag 7.1.5, tree 984163c92ef66b6186538ecf01bacb97fc097541. Registration inspected. |
| W05 | [WP_Ability](https://github.com/WordPress/wordpress-develop/blob/7.1.5/src/wp-includes/abilities-api/class-wp-ability.php) | Input normalization/validation, permission check, execution and output validation. |
| W06 | [Abilities introduction](https://developer.wordpress.org/news/2025/11/introducing-the-wordpress-abilities-api/) | Core inclusion in 6.9; early examples must be checked against current code. |
| W07 | [Core expansion merge proposal](https://make.wordpress.org/core/2026/07/02/merge-proposal-expanding-wordpress-core-abilities/) | 2026-07-02 proposal, not proof of shipped CRUD abilities. |
| A01 | [ACF changelog](https://www.advancedcustomfields.com/changelog/) | 6.8.12, 2026-11-19: schema and security changes. |
| A02 | [ACF 6.8.12 announcement](https://www.advancedcustomfields.com/blog/acf-6-8-12-released/) | 2026-11-19: default exposure and renamed settings. |
| A03 | [ACF Free release readme](https://github.com/AdvancedCustomFields/acf/blob/6.8.12/readme.txt) | WP >=6.2, PHP >=7.4, tested WP 7.1.5; GPLv2 or later; Free/PRO separation. Tag tree 80cf0c9f0c4dfeeb2a1bd6f3ac5643c2073f6e82. |
| A04 | [ACF requirements](https://www.advancedcustomfields.com/resources/requirements/) | Updated 2024-07-01; older WP minimum and PHP coverage conflict with current release metadata. |
| A05 | [ACF Abilities guide](https://www.advancedcustomfields.com/resources/abilities-api/) | Updated 2026-03-30; older enablement and names need release-source verification. |
| M01 | [Adapter release](https://github.com/WordPress/mcp-adapter/releases/tag/v0.7.2) | 0.7.2, 2026-11-19; non-prerelease. Commit 6f10591a6415cc2d29a13f488348ce12b635a685. |
| M02 | [Adapter manifest](https://github.com/WordPress/mcp-adapter/blob/v0.7.2/composer.json), [lock](https://github.com/WordPress/mcp-adapter/blob/v0.7.2/composer.lock), [plugin readme](https://github.com/WordPress/mcp-adapter/blob/v0.7.2/readme.txt) | Runtime WP >=6.9, PHP ^7.4 or ^8.0; production lock inspected. |
| P01 | [PHP support](https://www.php.net/supported-versions.php), [EOL](https://www.php.net/eol.php) | PHP 8.1 EOL 2025-12-31; dates in compatibility matrix. |
| P02 | [PHP downloads](https://www.php.net/downloads.php?source=Y), [2026 release archive](https://www.php.net/archive/2026.php), [changelog](https://www.php.net/ChangeLog-8.php/) | 8.6.0 and 8.5.13/8.4.28/8.3.37/8.2.36 observed, 2026-11-19. |

## WordPress and ACF contracts

| ID | Primary source | Establishes |
|---|---|---|
| W10 | [Posts REST reference](https://developer.wordpress.org/rest-api/reference/posts/) | Discovery and CRUD, status, content, taxonomies and registered metadata. |
| W11 | [Pages REST reference](https://developer.wordpress.org/rest-api/reference/pages/) | Parent, template, menu order and page CRUD. |
| W12 | [Media REST reference](https://developer.wordpress.org/rest-api/reference/media/) | Library queries, upload, attachment metadata and alt text. |
| W13 | [REST authentication](https://developer.wordpress.org/rest-api/using-the-rest-api/authentication/) | Updated 2026-10-14; cookies/nonces and Application Passwords over HTTPS. |
| W14 | [wp_insert_post](https://developer.wordpress.org/reference/functions/wp_insert_post/) | Insert versus update semantics and draft default. |
| W15 | [parse_blocks](https://developer.wordpress.org/reference/functions/parse_blocks/), [serialize_blocks](https://developer.wordpress.org/reference/functions/serialize_blocks/) | Block-tree processing, not visual-equivalence assurance. |
| W16 | [WP-CLI post create](https://developer.wordpress.org/cli/commands/post/create/) | --from-post exists; does not establish a universal duplication contract. |
| W18 | [WordPress requirements](https://wordpress.org/about/requirements/) | Current recommended PHP/database/HTTPS baseline. |
| W17 | [Preview URL](https://developer.wordpress.org/reference/functions/get_preview_post_link/) | URL generation; not a public draft-access grant. |
| A10 | [FieldGroup source](https://github.com/AdvancedCustomFields/acf/blob/6.8.12/src/AI/Abilities/FieldGroup.php) | acf/field-groups, nested field loading and management permission. |
| A11 | [PostType source](https://github.com/AdvancedCustomFields/acf/blob/6.8.12/src/AI/Abilities/PostType.php) | CRUD generation restricted to eligible ACF-registered post types. |
| A12 | [AbstractAbilityGroup](https://github.com/AdvancedCustomFields/acf/blob/6.8.12/src/AI/Abilities/AbstractAbilityGroup.php) | MCP exposure, schema preparation and REST dispatch. |
| A13 | [ACF_REST_Ability](https://github.com/AdvancedCustomFields/acf/blob/6.8.12/src/AI/Abilities/ACF_REST_Ability.php) | Output validation bypass for REST-backed abilities. |
| A14 | [ACF REST integration](https://www.advancedcustomfields.com/resources/wp-rest-api-integration/) | Opt-in group REST visibility, OPTIONS schema, read/update support. |
| A15 | [Field groups](https://www.advancedcustomfields.com/resources/acf_get_field_groups/), [fields](https://www.advancedcustomfields.com/resources/acf_get_fields/) | Group discovery and location filtering using post context. |
| A16 | [update_field](https://www.advancedcustomfields.com/resources/update_field/), [released API source](https://github.com/AdvancedCustomFields/acf/blob/6.8.12/includes/api/api-template.php) | Field-key references; no-change false result; explicit validation needed. |
| A17 | [Validation hook](https://www.advancedcustomfields.com/resources/acf-validate_value/), [validation source](https://github.com/AdvancedCustomFields/acf/blob/6.8.12/includes/validation.php), [value source](https://github.com/AdvancedCustomFields/acf/blob/6.8.12/includes/acf-value-functions.php) | Validation pipeline differs from programmatic update pipeline. |
| A18 | [Image field](https://www.advancedcustomfields.com/resources/image/) | Return formats and image constraints. |
| A19 | [Bidirectional relationships](https://www.advancedcustomfields.com/resources/bidirectional-relationships/) | Saving a relationship can change other objects. |
| D01 | [Yoast Duplicate Post](https://wordpress.org/plugins/duplicate-post/), [documented functions](https://developer.yoast.com/duplicate-post/functions-template-tags/) | Observed version 4.7, WP >=7.0, PHP >=7.4, tested to 7.1.5; page says updated two months ago. Explicit draft status needed; exact release date not independently resolved. |
| D02 | [Elementor data structure](https://developers.elementor.com/docs/data-structure/index.html) | Builder layout lives in structured private post metadata. |
| D04 | [Elementor dashboard duplication](https://elementor.com/help/how-can-i-duplicate-an-elementor-page-using-the-wordpress-dashboard/) | Updated 2026-10-01; documented direct page duplication is limited to Elementor Host. UI documentation does not establish a callable API. |
| D05 | [Elementor page-to-template workflow](https://elementor.com/help/how-to-duplicate-an-elementor-page/) | Updated 2026-09-15; existing page can become a template; no pre-existing reusable templates assumed and full ACF/meta copy not established. |
| D03 | [Yoast SEO REST API](https://developer.yoast.com/customization/apis/rest-api/) | SEO output retrieval is read-only; no generic write promise. |

## MCP, clients, authentication and media

| ID | Primary source | Establishes |
|---|---|---|
| M10 | [Latest MCP specification](https://modelcontextprotocol.io/specification/latest), [changes](https://modelcontextprotocol.io/specification/2026-07-28/changelog) | Resolves to stable revision 2026-07-28; stateless request model and optional extensions. |
| M11 | [Transports](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports), [tools](https://modelcontextprotocol.io/specification/2026-07-28/server/tools) | stdio, Streamable HTTP, tools/list and tools/call. |
| M12 | [Authorization](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization) | OAuth resource/authorization server roles, metadata; CIMD preferred, DCR deprecated but retained. |
| M13 | [Security guidance](https://modelcontextprotocol.io/docs/2026-07-28/tutorials/security/security_best_practices) | Token passthrough, SSRF, trust and state-handle risks. |
| M14 | [Adapter version negotiator](https://github.com/WordPress/mcp-adapter/blob/v0.7.2/includes/Core/McpVersionNegotiator.php), [router](https://github.com/WordPress/mcp-adapter/blob/v0.7.2/includes/Transport/Infrastructure/RequestRouter.php) | Both exact revisions; legacy projection; server/discover dispatch. |
| M15 | [HttpTransport](https://github.com/WordPress/mcp-adapter/blob/v0.7.2/includes/Transport/HttpTransport.php), [permission guide](https://github.com/WordPress/mcp-adapter/blob/v0.7.2/docs/guides/transport-permissions.md) | Source is fail-closed; guide has outdated exception fallback text. |
| M16 | [Default/custom servers](https://github.com/WordPress/mcp-adapter/blob/v0.7.2/docs/guides/default-server.md) | Meta-tools versus explicit tools; disabling default endpoint. Legacy session examples are not modern revision instructions. |
| M17 | [Adapter site-owner guide](https://github.com/WordPress/mcp-adapter/blob/v0.7.2/docs/getting-started/site-owners.md), [OAuth proposal #436](https://github.com/WordPress/mcp-adapter/issues/436) | No bundled OAuth server; proposal still open when checked. |
| C01 | [ChatGPT custom MCP](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt) | Business web read/write, workspace administration, confirmations and restricted surfaces. |
| C02 | [Add custom MCP](https://developers.openai.com/api/docs/guides/custom-mcp-server.md) | Streaming HTTP/SSE; OAuth, no-auth and mixed options; current Plugins UI. |
| C03 | [OpenAI authentication](https://developers.openai.com/plugins/build/auth.md) | OAuth/PKCE, CIMD/DCR/pre-registration and per-request token verification. |
| C04 | [Secure MCP Tunnel](https://developers.openai.com/api/docs/guides/secure-mcp-tunnels.md) | Private-network option; Platform organization, runtime API key and a running tunnel process required. |
| C05 | [ChatGPT plugin reference](https://developers.openai.com/plugins/reference.md) | File inputs via openai/fileParams and temporary download URLs; optional file UI helpers. |
| C06 | [ChatGPT search](https://help.openai.com/en/articles/9237897-searching-the-web-with-chatgpt) | Images/source links may be shown; citations need verification. |
| O01 | [MCP OAuth v2.0](https://github.com/wp-media/mcp-oauth/tree/v2.0), [release](https://github.com/wp-media/mcp-oauth/releases/tag/v2.0) | 2026-10-07, not archived; Composer >=7.4, separate Adapter >=0.7; candidate only. |
| O02 | [OAuth manifest](https://github.com/wp-media/mcp-oauth/blob/v2.0/composer.json), [LICENSE](https://github.com/wp-media/mcp-oauth/blob/v2.0/LICENSE), [README](https://github.com/wp-media/mcp-oauth/blob/v2.0/README.md) | Conflicting GPL declarations; Claude-default trust; debug-gated logs. |
| O03 | [OAuth server](https://github.com/wp-media/mcp-oauth/blob/v2.0/inc/Transport/Server.php), [bearer transport](https://github.com/wp-media/mcp-oauth/blob/v2.0/inc/Transport/OAuthHttpTransport.php), [token endpoint](https://github.com/wp-media/mcp-oauth/blob/v2.0/inc/Auth/TokenEndpoint.php) | General executor exposure, fixed resource audience, user mapping and refresh handling; not audited. |
| O04 | [OAuth CIMD resolver](https://github.com/wp-media/mcp-oauth/blob/v2.0/inc/Auth/CimdResolver.php), [discovery](https://github.com/wp-media/mcp-oauth/blob/v2.0/inc/Auth/Discovery/Endpoints.php), [client verifier](https://github.com/wp-media/mcp-oauth/blob/v2.0/inc/Auth/ClaudeClientVerifier.php) | Publisher filter and one broad mcp scope. |
| O05 | [League OAuth server 9.5.0](https://github.com/thephpleague/oauth2-server/tree/9.5.0) | Released 2026-11-20; PHP 8.2–8.6 constraints, MIT; library rather than complete WordPress MCP OAuth integration. |
| O06 | [WP OAuth Server](https://wordpress.org/plugins/oauth2-provider/), [miniOrange server](https://wordpress.org/plugins/miniorange-oauth-20-server/) | Free/paid capability distinctions require care; not approved dependencies. |
| M18 | [Official PHP SDK v0.10.0](https://github.com/modelcontextprotocol/php-sdk/tree/v0.10.0) | 2026-11-10; PHP ^8.2, Apache-2.0; optional standalone-server alternative. |
| F01 | [Openverse API](https://api.openverse.org/v1/) | Search/detail records, original candidate URL, landing page, creator/license/attribution, rate limits; provider approval still required. |
| F02 | [Safe remote GET](https://developer.wordpress.org/reference/functions/wp_safe_remote_get/), [URL validation](https://developer.wordpress.org/reference/functions/wp_http_validate_url/) | Native safety helpers; filters/default allowances are broader than project policy. |
| F03 | [Sideload](https://developer.wordpress.org/reference/functions/media_handle_sideload/), [URL sideload](https://developer.wordpress.org/reference/functions/media_sideload_image/) | Attachment import primitives; not a complete authorized-import workflow. |
| F04 | [File validation](https://developer.wordpress.org/reference/functions/wp_check_filetype_and_ext/) | MIME/extension helper limitations. |
| F05 | [Image editor](https://developer.wordpress.org/reference/functions/wp_get_image_editor/), [metadata/subsizes](https://developer.wordpress.org/reference/functions/wp_generate_attachment_metadata/) | Core processing primitives and generated derivatives. |
| T01 | [wp-env](https://developer.wordpress.org/block-editor/reference-guides/packages/packages-env/) | Docker-based reproducible WordPress environment; other runtimes explicitly experimental. |
| T02 | [MCP Inspector](https://modelcontextprotocol.io/docs/2026-07-28/tools/inspector) | Reference interactive/CLI protocol testing. |
| T04 | [Composer configuration](https://getcomposer.org/doc/06-config.md#platform) | Platform emulation, plugin/script controls and dependency policy. |
| T05 | [PHPStan](https://phpstan.org/user-guide/getting-started), [WordPress Coding Standards](https://github.com/WordPress/WordPress-Coding-Standards) | Proposed static analysis and WordPress coding checks; exact dev-tool lock deferred. |
| T06 | [PHPCompatibilityWP](https://github.com/PHPCompatibility/PHPCompatibilityWP) | Runtime compatibility rules; real runtime testing still required. |
| T03 | [Adapter CI definition](https://github.com/WordPress/mcp-adapter/blob/v0.7.2/.github/workflows/test.yml), [OAuth CI definition](https://github.com/wp-media/mcp-oauth/blob/v2.0/.github/workflows/phpunit.yml) | Declared PHP matrices stop at 8.5. This research did not inspect passing run receipts. |

## Conflicts and freshness

Use released source over older examples when they disagree. ACF's March guide describes the old enablement flag; 6.8.12 changed it. Its 2024 requirements page says WP 6.0 and compatibility through PHP 8.3; 6.8.12 metadata requires WP 6.2. The Adapter permission guide describes exception fallback, while released code returns false. Its default-server guide describes legacy initialization; the version negotiator/router also implement the modern profile. OpenAI still links an older authorization revision in one guide while the latest MCP spec is 2026-07-28; prove the common client/server profile rather than assuming every latest feature is supported.

WP Media's default `develop` manifest differs from v2.0: it still declares an older Adapter requirement. Only v2.0 is used for the recommendation. LICENSE contains GPL v3 text; manifest/README say GPL-2.0+ / GPL-2.0-or-later. Resolve before redistribution.

No target-site versions, credentials, theme, field inventory or host policy were independently verified. Refresh releases, advisories and client documentation at P1 entry and before deployment.
