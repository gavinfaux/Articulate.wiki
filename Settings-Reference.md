# Settings Reference

Articulate settings live in two places:

- `appsettings.json` for settings that affect the whole site
- properties on the Articulate blog root node in Umbraco

This page lists the settings most sites change.

## Appsettings keys

Common keys:

### `Articulate`

- `AutoGenerateExcerpt` — generate excerpt when post excerpt is empty (default `true`)
- `MaxImportImageBytes` — max image size after request received (default `10485760` = 10 MB)
- `BlogMlImportMaxXmlCharacters` — max BlogML XML document characters (default `10000000` = 10 million)
- `AllowedMediaHosts` — hosts allowed for external image downloads (default empty = disabled)
- `AllowUnsafeLocalExternalImageHostsInDevelopment` — allow local/private hosts outside Production (default `false`)
- `EnableMetaWeblog` — enable the supported, opt-in MetaWeblog and Open Live Writer desktop routes (default `false`; restart after changing it)

See [Open Live Writer and MetaWeblog](Open-Live-Writer-and-MetaWeblog) for setup and authentication details.

### `Articulate:ManagementApi:OpenIddict:Client`

Required for the standalone Markdown editor. See [Markdown Editor Authentication](Markdown-Editor-Authentication).

### Related Umbraco keys

- `Umbraco:CMS:WebRouting:UmbracoApplicationUrl`
- `Umbraco:CMS:Runtime:Mode`

## Blog root node settings

These live as properties on the Articulate content node in the backoffice. Defaults come from the bundled starter content and backoffice property-value presets.

### Common defaults

- `theme` = `VAPOR` in the bundled starter content
- `pageSize` = `10`
- `categoriesUrlName` = `categories`
- `tagsUrlName` = `tags`
- `searchUrlName` = `search`

### Other important settings

- `categoriesUrlName`, `tagsUrlName`, `searchUrlName` — URL segments; clear to disable that route surface
- `redirectArchive` — controls archive/list duplicate page redirect (not the authors directory)
- `extractFirstImage` — auto-extract first image as post image
- `blogTitle`, `blogDescription` — blog title and description (header and meta tags)
- `blogLogo`, `blogBanner` — blog logo and banner images
- `customRssFeedUrl` — override URL for the blog RSS feed
- `googleAnalyticsId` — Google Analytics tracking ID
- `disqusShortname` — Disqus short name for comment integration
  - giscusRepo / giscusRepoId / giscusCategory / giscusCategoryId — Giscus per-blog override; all four or none (see [Comments](Comments))

## Where should I configure a setting?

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
- blog title, description, logo, and banner
- custom RSS feed URL
- Google Analytics tracking ID
- Disqus short name

## Related pages

- [Configuration](Configuration)
- [Multi-blog and Routing](Multi-blog-and-routing)
- [Markdown Editor Authentication](Markdown-Editor-Authentication)
- [Creating a blog post](Creating-a-blog-post)
- [Comments](Comments)
