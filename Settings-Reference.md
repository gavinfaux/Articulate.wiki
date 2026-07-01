# Settings Reference

Settings for Articulate split between two locations:

- `appsettings.json` for package-wide behaviour
- properties on the Articulate blog root node in Umbraco content

This page lists the settings most operators need when configuring a site.

## Appsettings keys (curated)

The most common:

### `Articulate`

- `AutoGenerateExcerpt` — generate excerpt when post excerpt is empty (default `true`)
- `MaxImportImageBytes` — max image size after request received (default `10485760` = 10 MB)
- `BlogMlImportMaxXmlCharacters` — max BlogML XML document characters (default `10000000`)
- `AllowedMediaHosts` — hosts allowed for external image downloads (default empty = disabled)
- `AllowUnsafeLocalExternalImageHostsInDevelopment` — allow local/private hosts outside Production (default `false`)

### `Articulate:ManagementApi:OpenIddict:Client`

Required for the standalone Markdown editor. See [Markdown Editor Authentication](Markdown-Editor-Authentication).

### `Articulate:Comments:Giscus`

App-wide defaults for Giscus comments. Required fields are `DataRepo`, `DataRepoId`, `DataCategory`, and `DataCategoryId`; optional fields control script source, mapping, reactions, language, loading, and theme. See [Comments](Comments).

### Related Umbraco keys

- `Umbraco:CMS:WebRouting:UmbracoApplicationUrl`
- `Umbraco:CMS:Runtime:Mode`

## Blog root node settings

These live as properties on the Articulate content node in the backoffice. Defaults come from the bundled starter content and backoffice property-value presets.

### Common defaults

- `theme` = `Material`
- `pageSize` = `10`
- `categoriesUrlName` = `categories`
- `tagsUrlName` = `tags`
- `searchUrlName` = `search`
- `categoriesPageName` = `Categories`
- `tagsPageName` = `Tags`
- `searchPageName` = `Search results`

### Other important settings

- `theme`, `pageSize` — selected theme and per-page post count
- `categoriesUrlName`, `tagsUrlName`, `searchUrlName` — URL segments; clear to disable that route surface
- `categoriesPageName`, `tagsPageName`, `searchPageName` — page titles for the route surfaces
- `redirectArchive` — controls archive/list duplicate page redirect (not the authors directory)
- `extractFirstImage` — auto-extract first image as post image
- `disqusShortname` — Disqus short name for comment integration

## What belongs where

### Configure in `appsettings.json`

- excerpt generation behaviour
- import size limits
- external image safety overrides
- markdown editor authentication
- absolute application URL and trusted media hosts

### Configure on the blog root node

- selected theme
- paging and URL naming
- archive redirect behaviour
- first-image extraction behaviour
- Disqus short name
- optional per-blog Giscus repo/category override fields

## Related pages

- [Configuration](Configuration)
- [Multi-blog and Routing](Multi-blog-and-routing)
- [Markdown Editor Authentication](Markdown-Editor-Authentication)
- [Creating a blog post](Creating-a-blog-post)
- [Comments](Comments)
