# WordPress ACF MCP

A Model Context Protocol (MCP) integration for WordPress and Advanced Custom Fields (ACF), designed to enable AI-driven content creation and management through ChatGPT and other compatible MCP clients.

## Project Overview

WordPress ACF MCP aims to provide a secure and extensible interface for managing WordPress content using AI assistants.

Instead of generating page layouts from scratch, the integration uses existing pages and posts as structural references, preserving their layout, configuration, and ACF field structure while replacing content and media.

The project follows a native-first approach, prioritizing official WordPress, ACF, and MCP capabilities over custom implementations.

## Planned Features

- WordPress page and post discovery.
- Existing page and post duplication.
- Dynamic ACF field schema discovery.
- Structured content and field management.
- Preservation of existing page layouts and configurations.
- Image discovery, retrieval, validation, and import.
- WordPress Media Library integration.
- Image metadata and alternative text management.
- SEO metadata management.
- Draft creation, validation, and preview.
- Controlled content publication.
- Authentication and granular permission management.
- Operation logging and traceability.
- Support for ChatGPT and other compatible MCP clients.

## Technology Stack

| Component | Technology |
|---|---|
| Primary language | PHP |
| Development runtime | PHP 8.5.13 |
| Target compatibility | PHP 8.1–8.5, subject to validation |
| CMS | WordPress |
| Custom fields | Advanced Custom Fields (Free) |
| Protocol | Model Context Protocol (MCP) |
| Native integration | WordPress Abilities API |
| MCP integration | WordPress MCP Adapter |
| Dependency management | Composer |
| Development environment | Docker |

The final architecture and minimum supported runtime will be determined during the technical research phase.

## Architecture Principles

- Native-first integration.
- Minimal infrastructure requirements.
- Modular and extensible design.
- Security and privacy by design.
- Least-privilege access control.
- Dynamic schema discovery.
- Backward compatibility where practical.
- No unnecessary external dependencies.
- No direct WordPress database manipulation.
- No modifications to WordPress or ACF core files.
- No mandatory ACF PRO subscription.
- No additional OpenAI API subscription required for the intended ChatGPT workflow.

## Security

The integration is intended to operate against production WordPress installations and must enforce strict security boundaries.

Security requirements include:

- Authentication and authorization.
- Input and schema validation.
- Protection against server-side request forgery (SSRF).
- External media source validation.
- Secure credential management.
- Protection against unintended content modifications.
- Explicit authorization for publication.
- Auditable write operations.

Technical compatibility with unsupported PHP versions does not imply approval for production deployment.

## Development Approach

Development follows an evidence-driven process based on official documentation, technical research, architectural decisions, automated testing, and explicit acceptance criteria.

Implementation decisions must be justified by verified technical requirements rather than assumptions.

Project documentation will be maintained in the `docs/` directory.

## Project Status

**Pre-alpha — Planning and technical research.**

The project is currently in the initial specification phase. Features described in this document represent planned capabilities and are not yet implemented.
