# Comments

Articulate supports two comment providers:

* **[Disqus](https://disqus.com)** — third-party hosted comments.
* **[Giscus](https://giscus.app)** — comments backed by GitHub Discussions.

A blog uses one provider at a time. Articulate picks the provider from the
blog root values and appsettings (see [Provider resolution](#provider-resolution)).

## Disqus

Set the `disqusShortname` property on the Articulate blog root node. Once set, Disqus comments render on every post where `enableComments` is true.

## Giscus

Giscus has two configuration surfaces:

1. **App-wide defaults** in `appsettings.json` under `Articulate:Comments:Giscus` — all 14 fields (4 required, 10 optional).
2. **Per-blog overrides** on the Articulate doc type — the four required fields on the `blog` tab alongside `disqusShortname`. Added by the `AddGiscusPerBlogProperties` migration on first boot.

### Required fields

| Field | Purpose |
|---|---|
| `DataRepo` | GitHub repo (`owner/repository`) |
| `DataRepoId` | Repo ID from giscus.app |
| `DataCategory` | Discussion category name |
| `DataCategoryId` | Category ID from giscus.app |

Get these values from <https://giscus.app>.

### Optional fields

`ScriptSrc` (self-hosted giscus URL), `DataMapping`, `DataStrict`, `DataReactionsEnabled`, `DataEmitMetadata`, `DataInputPosition`, `DataTheme`, `DataLang`, `DataLoading`, `AllowedCorsOrigins`. Appsettings-only — no per-blog override.

`AllowedCorsOrigins` lists origins that can fetch the proxied `giscus.css` cross-origin (defaults to `["https://giscus.app"]`). Add a self-hosted giscus origin here.

### Matching Giscus to your theme

Leave `DataTheme` empty for the normal setup. Articulate then points Giscus at the active theme's `assets/giscus.css` through `/articulate/giscus-theme/{theme}`. Built-in themes include this file, and copied or package themes can add their own `assets/giscus.css` to use the same flow.

That endpoint is served by `GiscusThemeController`. It reads the theme asset from disk and returns it with the CORS headers Giscus needs.

Themes without an `assets/giscus.css` fall back to Giscus's built-in palette.

Set `DataTheme` only when you need to force a built-in Giscus theme (`light`, `dark`, `preferred_color_scheme`) or an absolute CSS URL you host.

## Provider resolution

1. If `disqusShortname` is set and valid, **Disqus wins** regardless of any Giscus config. A shortname is valid when it uses only letters, digits, and hyphens.
2. Otherwise, the per-blog Giscus fields are checked: if **all four** are populated, those override appsettings for that blog. Any empty value discards the override.
3. Otherwise, the appsettings are used.
4. Otherwise, comments are off.

## Caveats

- **Switching from Disqus to Giscus orphans historical Disqus thread identifiers**. Giscus has no import path for Disqus thread IDs.
- **Giscus comments live in GitHub Discussions**, not the Articulate database. There is no Giscus-side exporter.

## Theme implementation

Built-in themes render comments via `CommentsDisqus.cshtml` (the partial name is kept for backward compatibility). The partial dispatches Disqus or Giscus based on `Model.CommentsProvider`. Custom themes that override this partial can branch on the same enum and can add `assets/giscus.css` to control Giscus colours.

For related appsettings, see [Configuration](Configuration) and [Settings Reference](Settings-Reference).

## Importing comments

When importing via BlogML, the **Export Disqus Xml** option produces a Disqus XML export of the comments. Giscus has no equivalent. If the BlogML file has comments and Giscus is on, Articulate imports the posts and logs a warning when Disqus export was skipped.
