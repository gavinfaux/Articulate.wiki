# Comments

Articulate supports two comment providers:

* **[Disqus](https://disqus.com)** — third-party hosted comments.
* **[Giscus](https://giscus.app)** — comments backed by GitHub Discussions.

A blog uses one provider at a time. The provider is chosen automatically based on configuration (see [Provider resolution](#provider-resolution)).

## Disqus

Set the `disqusShortname` property on the Articulate blog root node. Once set, Disqus comments render on every post where `enableComments` is true.

## Giscus

Giscus has two configuration surfaces:

1. **App-wide defaults** in `appsettings.json` under `Articulate:Comments:Giscus` — all 12 fields (4 required, 8 optional).
2. **Per-blog overrides** on the Articulate doc type — only the four required fields (`giscusRepo`, `giscusRepoId`, `giscusCategory`, `giscusCategoryId`), live on the existing `blog` tab alongside `disqusShortname`. Added by the `AddGiscusPerBlogProperties` migration on first boot after upgrade.

### Required fields

| Field | Purpose |
|---|---|
| `DataRepo` | GitHub repo (`owner/repository`) |
| `DataRepoId` | Repo ID from giscus.app |
| `DataCategory` | Discussion category name |
| `DataCategoryId` | Category ID from giscus.app |

Get these values from <https://giscus.app>.

### Optional fields

`ScriptSrc` (self-hosted giscus URL), `DataMapping`, `DataStrict`, `DataReactionsEnabled`, `DataEmitMetadata`, `DataInputPosition`, `DataTheme`, `DataLang`, `DataLoading`. Appsettings-only — no per-blog override.

## Provider resolution

1. If `disqusShortname` is set on the blog, **Disqus wins** (regardless of any Giscus config).
2. Otherwise, the per-blog Giscus fields are checked: if **all four** are populated, those override appsettings for that blog. **All-or-nothing**: any empty value discards the override and the blog uses pure appsettings.
3. Otherwise, the appsettings are used.
4. Otherwise, comments are off.

## Caveats

- **Switching from Disqus to Giscus orphans historical Disqus thread identifiers**. Giscus has no import path for Disqus thread IDs.
- **Giscus comments live in GitHub Discussions**, not the Articulate database. There is no Giscus-side exporter.

## Theme implementation

Built-in themes render comments via `CommentsDisqus.cshtml` (the partial name is kept for backward compatibility). The partial dispatches Disqus or Giscus based on `Model.CommentsProvider`. Custom themes that override this partial can branch on the same enum.

For full setup details, see [Configuration: Comment providers](https://github.com/Shazwazza/Articulate/blob/develop/docs/configuration.md#comment-providers).

## Importing comments

When importing via BlogML, the **Export Disqus Xml** option provides a Disqus XML export of comments in the BlogML file, which can then be imported into your Disqus account. Giscus has no equivalent export — comments in BlogML files are silently dropped if Giscus is the active provider.
