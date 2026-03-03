# Adding Values to the Payload

For every incoming page request, the system delegates processing to a Request Processor, commonly referred to as a
ContentComponent. These components are responsible for:

- Resolving page context 
- Retrieving content and related data
- Structuring values into a coherent API payload
- Ensuring a consistent contract for the front‑end

There are two Content Component types used throughout this project:

- **NavigationContentComponent**
- **PageContentComponent**

## NavigationContentComponent

NavigationContentComponent is responsible for constructing navigation‑related payload elements that are common across
all pages within a site. This ensures that all pages share a uniform navigation structure.

### Purpose

This component is responsible for:

- Navigation elements, including the header and footer
- Site‑level shared context
- Global site configuration
- Any information that must be available to every page

Global configuration may also be provided by the `PageContentComponent` when it is used alongside page‑specific 
properties.

### Important Constraint

The navigation layer must remain independent of the rendering document. It should not inspect, query, or respond to
page‑specific content unless that information is explicitly shared across all page types.

> ❗ **Exception**
>
> One historical exception exists: breadcrumb generation was originally implemented within the navigation layer because
> breadcrumbs appeared on every page. This structure‑based approach is no longer valid, and introducing data that is not
> common to all pages within a channel is no longer permitted.

## PageContentComponent

`PageContentComponent` serves as the root entry point for all page‑level request processing, ensuring that every page 
type follows a consistent implementation across sites. Sites can extend this class to introduce their own specific 
behaviours while still maintaining a shared foundation. Although a site may define multiple page types, at present 
only *visitscotland.com* implements more than one.

### Purpose

This component is responsible for:

- Processing the resolved document (`Page` document) and mapping its data for UI consumption
- Injecting fixed objects, such as hero image, required by the current page type
- Including static text (*labels*) for consumption
- Adding relevant value lists to the payload
- Injecting dynamic modules and content fields
- Define feature flags that reshape or enrich the payload

### Implementation

> [!NOTE]
> This section is theoretical and not yet fully implemented. The goal is to move toward this practice gradually and
> achieve consistency across the codebase over time, rather than performing a large‑scale rewrite that would introduce
> unnecessary risk.

There are four primary objects included in the resulting payload:

- **pageIntro** — Contains content defined by the page type’s template, establishing the basic structure of the page. 
  These items are typically fixed to the top or bottom of the layout, but any element defined directly by the page 
  content can fall into this category.
- **pageItems** — A well‑defined category that includes the dynamic elements of the page typically referred as modules.
- **pageConfiguration** — Defines characteristics of the current page or provides additional context required by the UI
  to render components correctly.
- **labels** — A collection of static text values needed to construct the page.

You can find more in depth detils about the architecture and implementation [in this section](page-content-component.md)

## Best Practices

- Keep navigation strictly document‑agnostic
- Avoid mixing global navigation logic with page‑specific behaviour
- Ensure payload keys remain stable and predictable
- Keep responsibility boundaries between components clear

