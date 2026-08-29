# Multi-blog and Routing

Articulate supports multiple `Articulate` root nodes in the same installation.

This page summarizes the routing rules that matter when you run more than one blog.

## Root separation

Multiple Articulate roots can coexist when they are separated by:

- different URL paths
- different domain assignments

If two Articulate roots resolve to the same path, Articulate expects domain-based disambiguation. In practice that means the roots should use non-overlapping domains.

If two roots would resolve to the same routed path without a safe domain split, publish-time validation blocks the change.

## Optional route surfaces

These root-node settings control optional route surfaces:

- `categoriesUrlName`
- `tagsUrlName`
- `searchUrlName`

If any of these values are empty, Articulate does not create the corresponding route:

- empty `categoriesUrlName` disables category index and category RSS routes
- empty `tagsUrlName` disables tag index and tag RSS routes
- empty `searchUrlName` disables search and OpenSearch routes

This also affects built-in helpers and current themes. Current themes check whether those routes exist before rendering related links or forms.

## Reserved route segments

Articulate reserves these route segments for built-in endpoints:

- `a-new`
- `author`
- `metaweblog`
- `opensearch`
- `rss`
- `rsd`
- `wlwmanifest`

Reserved segments prevent custom route names from shadowing Articulate's built-in endpoints. The `categoriesUrlName`, `tagsUrlName`, and `searchUrlName` settings need different values.

## Validation on publish

Before an Articulate root is published, Articulate validates:

- configured route segments are single URL segments
- configured route segments do not collide with reserved segments
- configured route segments do not duplicate each other
- configured route segments do not collide with required child content route segments
- roots that share the same routed path are safely separated by domain assignments

If validation fails, Articulate cancels the publish operation and shows the error in the backoffice.

## Required child nodes

Each Articulate root expects these child nodes:

- at least one `ArticulateArchive` node
- one `ArticulateAuthors` node

Articulate ensures those nodes exist when a root is created, and publishes them with the root when needed.

## Related pages

- [Configuration](Configuration)
- [Settings Reference](Settings-Reference)
- [Creating a blog post](Creating-a-blog-post)
