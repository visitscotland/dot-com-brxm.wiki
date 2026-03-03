# VisitScotland BloomReach CMS Project

> [!NOTE] This page is under construction

Welcome to the engineering documentation for our BloomReach CMS platform. This site provides a structured reference for
developers working with our headless CMS implementation, associated integrations, development standards, and operational
processes.
It is intended to be the primary knowledge base for onboarding, day‑to‑day development, and long‑term maintenance.
This documentation is organized into the following sections:

- [Java API Implementation & Data Model Specification](#api-data)
- [Development Patterns & How‑To Guides](#how-to)
- [Engineering Processes & Workflows](#processes)
- [Related Systems & Integrations](#integrations)

<a id="api-data"></a>
## Java API Implementation & Data Model Specification

This section provides a detailed overview of how backend components expose content through the headless API. It
includes:

- Core classes and services used for data delivery
- Patterns for API field exposure and data transformation
- Best practices for creating maintainable and predictable JSON responses
- Guidelines introduced during the recent migration from Freemarker templates to a headless architecture
- Common patterns and naming conventions

This is the recommended starting point for understanding how content flows from BloomReach to consuming applications.

> [!NOTE] Work in progress
> 
> - [Injecting data into the payload](api-data/content-components.md)

<a id="how-to"></a>
## Development Patterns & How‑To Guides
   
This section documents standard patterns used in the codebase to ensure consistency and clarity across teams. 

> [!WARNING] This section is under construction 
> 
> This section is meant to include topics such as
> 
> - Defining and managing properties
> - Creating and configuring UI modules
> - Enabling modules in page definitions
> - Establishing new site configurations


These guides serve as a practical reference for common development tasks.

<a id="processes"></a>
## Engineering Processes & Workflows
   
This section describes operational procedures and team workflows. It standardizes how we plan, review, release, and
maintain software. Covered topics include:

- Release process and versioning approach
- Pull request workflow and review expectations
- How to create and manage tickets in Jira
- Branching and repository workflow guidelines

Use this area to ensure alignment across all engineering activities.

<a id="integrations"></a>
## Related Systems & Integrations

   
This section provides high‑level documentation of the systems that interact with our CMS platform. Each entry
explains:

- The purpose of the integration
- Key concepts engineers need to know
- Links to the corresponding repositories or external documentation

Examples include:

- Data management systems
- Front‑end applications
- Shared tooling or services

These pages provide context and help engineers understand how the CMS fits into the broader platform ecosystem.
