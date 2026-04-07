# Settings Reference

This page separates the main Articulate settings into two groups:

- settings stored in `appsettings.json`
- settings stored on the Articulate blog root node in Umbraco content

## Appsettings keys

Current appsettings keys documented in the checked-in Articulate 6 codebase:

### `Articulate`

- `AutoGenerateExcerpt`
- `AutoPublishOnStartup`
- `MaxExternalImageBytes`
- `AllowedMediaHosts`
- `AllowUnsafeLocalExternalImageHostsInDevelopment`
- `MigrateRichTextDataTypeToTiptapOnUpgrade`

### `Articulate:ManagementApi:OpenIddict:Client`

- `Enabled`
- `ClientId`
- `DisplayName`
- `ClientType`
- `ClientSecret`
- `RedirectUris`
- `PostLogoutRedirectUris`
- `AuthorizeUrl`
- `TokenUrl`
- `EndSessionUrl`
- `RevocationUrl`
- `CurrentUserUrl`
- `LoginLogoUrl`

### Related Umbraco keys

- `Umbraco:CMS:WebRouting:UmbracoApplicationUrl`
- `Umbraco:CMS:Runtime:Mode`

## Blog root defaults and important content settings

When an Articulate root node is saved, Articulate applies defaults for several content settings.

### Defaults applied by current code

- `theme` = `VAPOR`
- `pageSize` = `10`
- `categoriesUrlName` = `categories`
- `tagsUrlName` = `tags`
- `searchUrlName` = `search`
- `categoriesPageName` = `Categories`
- `tagsPageName` = `Tags`
- `searchPageName` = `Search results`

### Important root-node settings to know

- `theme`
- `pageSize`
- `categoriesUrlName`
- `tagsUrlName`
- `searchUrlName`
- `categoriesPageName`
- `tagsPageName`
- `searchPageName`
- `redirectArchive`
- `extractFirstImage`
- `DisqusShortName`

## What belongs where

### Configure in `appsettings.json`

Use appsettings for:

- excerpt generation behaviour
- import size limits
- external image safety overrides
- rich text upgrade behaviour for existing Articulate data types
- markdown editor authentication settings
- absolute application URL and trusted media hosts

### `Articulate:MigrateRichTextDataTypeToTiptapOnUpgrade`

- Type: `bool`
- Default: `true`
- Purpose: controls whether the built-in `Articulate Rich Text` data type is migrated to `TipTap` during package upgrade

Set this to `false` before upgrading if you want to preserve an existing TinyMCE-compatible setup.

### Configure on the blog root node

Use content settings on the Articulate root node for:

- selected theme
- paging and URL naming
- archive redirect behaviour (`redirectArchive` affects archive/list duplicate pages, not the optional authors directory)
- first-image extraction behaviour
- Disqus short name

## Related pages

- [Configuration](Configuration)
- [Markdown Editor Authentication](Markdown-Editor-Authentication)
- [Creating a blog post](Creating-a-blog-post)
- [Comments](Comments)
