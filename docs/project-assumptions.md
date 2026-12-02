
# WordPress ACF MCP — Project Assumptions

**Version:** 0.1.0  
**Status:** Initial baseline — subject to technical research

## 1. Project Objective

The objective is to create a secure, reliable, and extensible Model Context Protocol (MCP) integration that enables ChatGPT and other compatible MCP clients to create and manage WordPress content.

The primary use case is automated content creation based on existing WordPress pages and posts that utilize Advanced Custom Fields (ACF).

The integration should allow users to describe the desired content using natural language while delegating content preparation, media retrieval, and WordPress operations to an AI assistant.

## 2. Current Environment

The initial target environment consists of:

- An existing production WordPress installation.
- The latest stable WordPress version, as reported by the project owner.
- Advanced Custom Fields Free, currently version 6.7.0.
- A planned ACF upgrade to version 6.8.12 or newer.
- PHP 8.1.34 currently installed on the production hosting environment.
- A requested PHP runtime upgrade, with the final version not yet confirmed.
- ChatGPT Business as the primary intended MCP client.

The project must account for the fact that the production environment is not fully controlled by the development team.

## 3. Primary Use Case

The intended workflow is as follows:

1. The user describes the desired page or post in ChatGPT.
2. The AI assistant discovers relevant existing WordPress content.
3. An existing page or post is selected as a structural reference.
4. The integration identifies its content, ACF fields, layout, configuration, and media references.
5. A new draft is created based on the selected source.
6. The AI assistant prepares new content appropriate to the user's request.
7. Relevant images are discovered and retrieved from authorized sources.
8. Images are imported into the WordPress Media Library.
9. Content and media references are updated in the newly created draft.
10. The resulting page or post is validated.
11. The user can preview and review the result.
12. The content can be published following explicit authorization.

The original source page or post must remain unchanged.

## 4. Content Creation and Duplication

Dedicated reusable page templates are not assumed to be available.

The integration must therefore support existing pages and posts as structural references.

Duplicating content should preserve relevant:

- Page templates.
- Layout and section structure.
- ACF field configuration.
- Structural field values.
- WordPress content structure.
- Required metadata.
- Relevant taxonomy assignments.
- Presentation-related settings.

Content-specific values should be replaceable independently of structural information.

The duplication mechanism must distinguish reusable structural data from values that should not be inherited, such as unique identifiers, publication state, temporary metadata, and source-specific content.

The exact duplication strategy must be determined through technical research and inspection of the target WordPress environment.

## 5. WordPress Content Management

The integration should support:

- Discovery and retrieval of existing pages and posts.
- Searching and filtering available content.
- Reading existing content and metadata.
- Creating pages and posts.
- Duplicating existing pages and posts.
- Updating newly created or explicitly selected content.
- Managing titles, slugs, excerpts, and relevant metadata.
- Managing applicable taxonomies.
- Creating and updating drafts.
- Validating content before publication.
- Providing a usable preview or review mechanism.
- Publishing content with explicit authorization.

Support for custom post types should be evaluated during technical research.

## 6. Advanced Custom Fields

ACF Free is the required baseline.

The integration must not require ACF PRO for its primary functionality.

The system should support:

- Dynamic discovery of available field groups.
- Discovery of field definitions and supported field types.
- Identification of fields applicable to a selected page or post.
- Reading existing field values.
- Updating field values.
- Validation against field definitions and constraints.
- Management of image fields and media references.
- Preservation of fields unrelated to the requested modification.

The integration should not depend on hardcoded field names, field identifiers, or a single predefined page structure.

Existing ACF schemas must not be modified implicitly during ordinary content creation.

Support for ACF PRO may be considered as an optional future extension.

## 7. Media Management

The integration should enable AI-assisted image selection and retrieval.

The intended capabilities include:

- Searching existing WordPress media.
- Reusing suitable media already available in WordPress.
- Retrieving images from authorized external sources.
- Importing images into the WordPress Media Library.
- Validating image formats, dimensions, and file sizes.
- Assigning images to appropriate content and ACF fields.
- Managing alternative text, titles, captions, and descriptions.
- Preserving source and attribution information where applicable.
- Preventing unnecessary duplicate media imports.
- Preserving image quality.
- Cleaning up failed or incomplete media operations.

The project owner confirms that permission exists to retrieve and use images from the intended authorized sources.

This permission must not be interpreted as unrestricted authorization to retrieve media from arbitrary sources or bypass access restrictions.

The technical feasibility of image discovery and retrieval through ChatGPT and MCP must be verified.

## 8. Content Quality and SEO

Generated content should:

- Be relevant to the user's request.
- Preserve the intended purpose of the page or post.
- Maintain consistent terminology and formatting.
- Respect the existing website's content structure.
- Avoid unsupported factual claims.
- Avoid unintentionally retaining outdated source content.
- Include appropriate image alternative text.

The integration should evaluate support for managing relevant SEO metadata.

Compatibility with existing SEO plugins must be researched rather than assumed.

## 9. Native-First Integration

The project should prioritize officially supported capabilities provided by:

- WordPress Core.
- WordPress Abilities API.
- WordPress MCP Adapter.
- Advanced Custom Fields.
- The Model Context Protocol specification.

Existing functionality should be reused whenever it satisfies project requirements.

Custom implementations should address verified functional gaps rather than duplicate existing capabilities.

The suitability, limitations, and compatibility of native mechanisms must be established during technical research.

## 10. AI and MCP Client Independence

ChatGPT Business is the primary intended client.

The integration should remain compatible with other MCP clients where technically feasible.

The intended workflow must not require:

- Hosting a dedicated AI model.
- Running a separate autonomous AI agent.
- Purchasing an additional OpenAI API subscription.
- Introducing mandatory paid AI services.

The AI client is expected to handle content generation and reasoning.

The integration is responsible for exposing controlled, reliable, and secure WordPress operations.

Any limitations imposed by the MCP protocol or individual clients must be documented.

## 11. Runtime and Compatibility

PHP is the primary intended programming language.

The provisional runtime assumptions are:

- Development environment: PHP 8.6.
- Technical compatibility target: PHP 8.1–8.6.
- Production runtime: pending hosting administrator confirmation.

The final minimum supported PHP version must be determined through technical research, dependency analysis, and testing.

Development on a newer PHP version must not unintentionally prevent operation on an approved older runtime.

Technical compatibility with unsupported PHP versions does not imply approval for production deployment.

Production deployment requires a supported and appropriately security-patched environment.

Additional programming languages may be considered when justified by verified technical requirements.

## 12. Security Requirements

The integration will expose operations capable of modifying production website content.

Security is therefore a mandatory project requirement.

The system must provide:

- Secure authentication.
- Server-side authorization.
- Least-privilege access.
- Granular operation permissions.
- Validation of external inputs.
- Protection against unauthorized content modifications.
- Protection against SSRF and unsafe media retrieval.
- Protection against unsafe file uploads.
- Secure credential management.
- Appropriate resource consumption limits.
- Protection against unintended publication.
- Operation logging and traceability.
- Safe handling of failures and retries.

AI-generated instructions must never be treated as an authorization mechanism.

Publication and destructive operations must require explicit authorization.

## 13. Reliability and Data Integrity

The system must:

- Preserve original source content during duplication.
- Avoid unintended modifications to existing content.
- Prevent accidental duplicate operations.
- Handle partial failures predictably.
- Avoid leaving inconsistent WordPress or ACF data.
- Account for concurrent modifications.
- Support safe retries where applicable.
- Provide actionable error information.
- Allow users to identify the outcome of write operations.

Newly generated content must default to a non-public draft state.

## 14. Infrastructure and Maintainability

The project should minimize:

- Memory consumption.
- CPU overhead.
- External dependencies.
- Additional infrastructure requirements.
- Operational complexity.
- Maintenance costs.

Additional services, databases, processes, and infrastructure components must be justified by actual requirements.

The solution should be maintainable and adaptable to different WordPress installations without requiring extensive source code modifications.

The project must not modify WordPress Core or third-party dependency source files.

## 15. Initial Scope

The initial implementation should focus on a single WordPress installation and the primary content creation workflow.

The system should be designed with future extensibility in mind.

The following capabilities are not mandatory for the initial implementation:

- Centralized management of multiple WordPress installations.
- Autonomous or scheduled content publication.
- Dedicated administration dashboards.
- AI model hosting.
- Automatic website redesign.
- Automatic modification of ACF field definitions.
- WordPress theme generation.
- Full WordPress administration through MCP.
- ACF PRO-exclusive functionality.

These capabilities may be evaluated separately in future project phases.

## 16. Open Technical Questions

Technical research must establish:

- Which requirements can be fulfilled by official WordPress capabilities.
- Which requirements can be fulfilled by ACF Free.
- Which requirements require custom implementation.
- How existing content structures can be reliably discovered and duplicated.
- How structural information can be distinguished from replaceable content.
- How media discovery, retrieval, and import should operate.
- How authentication and authorization should be implemented.
- Whether ChatGPT can communicate directly with the native WordPress MCP integration.
- Whether additional infrastructure is necessary.
- Which PHP versions and dependency combinations are technically compatible.
- How preview, validation, publication, and recovery should operate.
- Which limitations exist across different WordPress installations.

## 17. Project Success Criteria

The primary project objective is considered achieved when an authorized user can instruct ChatGPT to create a new WordPress page or post based on an existing source.

The resulting content must:

- Preserve the intended source layout and structure.
- Contain newly prepared content.
- Contain appropriate imported or reused images.
- Store valid ACF field values.
- Leave the original source unchanged.
- Be created as a reviewable draft.
- Be publishable following explicit authorization.
- Be produced without manual database manipulation.
- Operate within approved security and permission boundaries.

All critical capabilities must be demonstrated through reproducible integration tests in a controlled environment before production deployment.

## 18. Architectural Decisions

This document defines project objectives, assumptions, requirements, and constraints.

It does not prescribe a final architecture, repository structure, implementation strategy, authentication mechanism, or dependency selection.

These decisions must be established through technical research, supported by evidence, and documented separately.

Significant architectural decisions require project owner approval before implementation.