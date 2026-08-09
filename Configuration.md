# Configuration

Articulate 6 and later reads configuration from the `Articulate` section in `appsettings.json`. For a curated settings reference, see [Settings Reference](Settings-Reference). For specialized setup, see [Markdown Editor Authentication](Markdown-Editor-Authentication), [Comments](Comments), and [Importing](Importing).

This page covers the options most often customised by operators.

## Core options

### `AutoGenerateExcerpt`

Default: `true`. When true, Articulate generates an excerpt from the post body if the excerpt field is empty.

### `GenerateExcerpt`

When `AutoGenerateExcerpt` is true, Articulate strips HTML, decodes markup,
replaces newlines with spaces, and truncates the result at about 200 characters.

### `MaxImportImageBytes`

Default: `10485760` (10 MB). Maximum size of each image after Articulate receives a request. Combine with the matching ASP.NET Core / Kestrel / IIS request limits when running into 413 errors on large uploads.

### `BlogMlImportMaxXmlCharacters`

Default: `10000000` (10 million characters). Maximum characters allowed in a BlogML XML document during import. Maps to `XmlReaderSettings.MaxCharactersInDocument`.

### `AllowedMediaHosts`

Default: empty. Hosts Articulate may use for external image downloads during BlogML import. If empty, posts still import but external images are not downloaded.

### `AllowUnsafeLocalExternalImageHostsInDevelopment`

Default: `false`. Permit explicitly allowed local/private hosts outside Production. Ignored when `Umbraco:CMS:Runtime:Mode` is `Production`.

## Custom RSS output

The `customRssFeedUrl` blog property only changes the URL advertised by the
theme. To replace the generated feed, implement and register an
`IRssFeedGenerator`. See the [developer guide](https://github.com/Shazwazza/Articulate/blob/develop/DEVELOP.md#custom-rss-feeds).

## Reading options

Options are accessed via the standard ASP.NET Core pattern:

```csharp
@inject IOptions<ArticulateOptions> options
var auto = options.Value.AutoGenerateExcerpt;
```

## Themes and comments

Theme partials and the comment provider (Disqus or Giscus) have their own pages — see [Themes](Themes) and [Comments](Comments).
