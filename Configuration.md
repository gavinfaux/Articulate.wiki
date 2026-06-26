# Configuration

Articulate 6+ reads configuration from the `Articulate` section in `appsettings.json`. For the full settings reference (core settings, external image allowlisting, BlogML safety, Markdown editor auth, comment providers, upload limits), see [`docs/configuration.md`](https://github.com/Shazwazza/Articulate/blob/develop/docs/configuration.md) in the repository.

This page covers the options most often customised by operators.

## Core options

### `AutoGenerateExcerpt`

Default: `true`. When true, Articulate generates an excerpt from the post body if the excerpt field is empty.

### `GenerateExcerpt`

A function used when `AutoGenerateExcerpt` is true to build the excerpt. Default: strip HTML, decode markup, remove blank lines, truncate at ~200 chars. Override in an `ArticulateOptions` subclass if you need different behavior.

### `RssFeedGenerator`

Customizes RSS feed output. Create a class that inherits `Articulate.Syndication.RssFeedGenerator` (or implement `Articulate.Syndication.IRssFeedGenerator`), then subclass `ArticulateOptions` and override `GetRssFeedGenerator()` to return your implementation.

### `MaxImportImageBytes`

Default: `10485760` (10 MB). Maximum size of each image after Articulate receives a request. Combine with the matching ASP.NET Core / Kestrel / IIS request limits when running into 413 errors on large uploads.

### `BlogMlImportMaxXmlCharacters`

Default: `10000000` (10 MB). Maximum characters allowed in a BlogML XML document during import. Maps to `XmlReaderSettings.MaxCharactersInDocument`.

### `AllowedMediaHosts`

Default: empty. Hosts Articulate may use for external image downloads during BlogML import. If empty, posts still import but external images are not downloaded.

### `AllowUnsafeLocalExternalImageHostsInDevelopment`

Default: `false`. Permit explicitly allowed local/private hosts outside Production. Ignored when `Umbraco:CMS:Runtime:Mode` is `Production`.

## Reading options

Options are accessed via the standard ASP.NET Core pattern:

```csharp
@inject IOptions<ArticulateOptions> options
var auto = options.Value.AutoGenerateExcerpt;
```

## Themes and comments

Theme partials and the comment provider (Disqus or Giscus) have their own pages — see [Themes](Themes) and [Comments](Comments).