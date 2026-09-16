# Configuration

Articulate reads its site-wide settings from the `Articulate` section in `appsettings.json`. For a full list of settings and where to change them, see [Settings Reference](Settings-Reference). For specific tasks, see [Markdown Editor Authentication](Markdown-Editor-Authentication), [Comments](Comments), and [Importing](Importing).

This page lists the options most sites change.

## Desktop publishing

### `EnableMetaWeblog`

Default: `false`. Enables the MetaWeblog XML-RPC endpoint and Open Live Writer discovery routes for desktop publishing. The integration remains supported for this workflow, but it uses direct username/password validation rather than the current Back Office OAuth/2FA flow. Set it to `true` when a desktop publishing workflow needs it, then restart the application.

Keep this option disabled when desktop publishing is not required. See [Open Live Writer and MetaWeblog](Open-Live-Writer-and-MetaWeblog) for client status, setup, and authentication details.

## Comments (Giscus)

The `Articulate:Comments:Giscus` section configures the Giscus comment provider. The four required values (`dataRepo`, `dataRepoId`, `dataCategory`, `dataCategoryId`) come from [giscus.app](https://giscus.app). See [Comments](Comments) for the full option list, the per-blog override, and theme stylesheet behaviour.

## Core options

### `AutoGenerateExcerpt`

Default: `true`. When set to `true`, Articulate generates an excerpt from the post body if the excerpt field is empty.

### `GenerateExcerpt`

When `AutoGenerateExcerpt` is true, Articulate strips HTML, decodes markup, replaces newlines with spaces, and truncates the result at about 200 characters.

`GenerateExcerpt` is also a code-level extension point. A site composer can replace the default generator:

```csharp
using Articulate;
using Articulate.Options;
using Umbraco.Cms.Core.Composing;
using Umbraco.Cms.Core.DependencyInjection;

public sealed class ArticulateComposer : IComposer
{
    public void Compose(IUmbracoBuilder builder)
    {
        builder.Services.PostConfigure<ArticulateOptions>(options =>
            options.GenerateExcerpt = html =>
                html.StripHtml().DecodeHtml().TruncateAtWord(160, string.Empty));
    }
}
```

The function receives the post body as HTML. It runs when the excerpt is blank and `AutoGenerateExcerpt` is enabled.

### `MaxImportImageBytes`

Default: `10485760` (10 MB). Maximum size of each image after Articulate receives a request. Combine with the matching ASP.NET Core / Kestrel / IIS request limits when running into 413 errors on large uploads.

### `BlogMlImportMaxXmlCharacters`

Default: `10000000` (10 million characters). Maximum characters allowed in a BlogML XML document during import. Maps to `XmlReaderSettings.MaxCharactersInDocument`.

### `AllowedMediaHosts`

Default: empty. Hosts Articulate may use for external image downloads during BlogML import. An empty value allows posts to import while skipping external image downloads.

### `AllowUnsafeLocalExternalImageHostsInDevelopment`

Default: `false`. Permit explicitly allowed local/private hosts outside Production. Ignored when `Umbraco:CMS:Runtime:Mode` is `Production`.

## Custom RSS output

The `customRssFeedUrl` blog property only changes the URL advertised by the theme. Most sites can leave it unchanged. To replace the generated feed, implement and register an `IRssFeedGenerator`. See the [`IRssFeedGenerator` interface](../blob/develop/src/Articulate/Syndication/IRssFeedGenerator.cs).

## Reading options

Options are accessed via the standard ASP.NET Core pattern:

```csharp
@inject IOptions<ArticulateOptions> options
var auto = options.Value.AutoGenerateExcerpt;
```

## Themes and comments

Theme partials and the Disqus comment provider have their own pages — see [Themes](Themes) and [Comments](Comments).
