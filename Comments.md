# Comments

Articulate supports Disqus and Giscus comments.

## Disqus

Set the `disqusShortname` property on the Articulate blog root node. When set, Disqus comments render on every post where `enableComments` is true. Leave it empty to disable the comment widget.

## Giscus

Giscus renders comments from GitHub Discussions in a repository you control.

Configure globally in `appsettings.json` under `Articulate:Comments:Giscus` (see [Settings Reference](Settings-Reference)):

- `dataRepo`, `dataRepoId`, `dataCategory`, `dataCategoryId` — the four required values from [giscus.app](https://giscus.app)
- `scriptSrc` — optional override for the giscus script URL
- `dataMapping`, `dataStrict`, `dataReactionsEnabled`, `dataEmitMetadata`, `dataInputPosition`, `dataTheme`, `dataLang`, `dataLoading` — optional giscus options

Per-blog override: fill all four `giscusRepo`, `giscusRepoId`, `giscusCategory` and `giscusCategoryId` properties on the Articulate root node to override the appsettings values for that blog. A partial override is ignored — all four or none — so doc-type and appsettings values are never mixed.

If both Disqus and Giscus are configured, Disqus wins. Themes pick the provider automatically through `IsCommentsEnabled`.

Themes can ship `assets/giscus.css`. Articulate serves it at `/articulate/giscus-theme/{theme}` with the CORS headers the giscus iframe requires. Themes without the file fall back to the giscus built-in palette.

For related appsettings, see [Configuration](Configuration) and [Settings Reference](Settings-Reference).

## Importing comments

When importing via BlogML, the **Export Disqus Xml** option produces a Disqus XML export of the comments for import into Disqus.

## Caveats

Giscus has no import endpoint. If Giscus is configured and a BlogML import contains comments without a Disqus XML export, the importer logs a warning and those comments are not migrated. The Articulate repo includes an example migration script at `build/giscus-migrate.cs` you can run with `dotnet run --file build/giscus-migrate.cs -- <DisqusXmlExport.xml> --repo <owner/name> --repo-id <id> --category-id <id> --title-suffix " - Blog Name" --go`. It creates one discussion per post and one reply per comment.

### Example: migrate Disqus comments to Giscus

The example script supports both Giscus mappings. Choose one and use the same value in the Giscus configuration.

**Title mapping** (default):

```text
dotnet run --file build/giscus-migrate.cs -- <DisqusXmlExport.xml> --repo <owner/name> --repo-id <id> --category-id <id> --mapping title --title-suffix " - Blog Name" --go
```

Use this when the page title is the easiest stable match. `--title-suffix` must make each Discussion title exactly match the page title.

**Pathname mapping:**

```text
dotnet run --file build/giscus-migrate.cs -- <DisqusXmlExport.xml> --repo <owner/name> --repo-id <id> --category-id <id> --site https://example.com --mapping pathname --go
```

Use this when you want to keep Giscus's default `pathname` mapping. `--site` fetches each post's published route and creates the Discussion with that route as its title. Do not use `--title-suffix` with pathname mapping.

For either mode, the Giscus `dataMapping` value must match the command's `--mapping` value. If they differ, Giscus will not find the imported discussions and will create empty ones instead.