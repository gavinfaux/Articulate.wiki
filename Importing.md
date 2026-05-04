# Importing

Articulate imports BlogML and WordPress WXR from the **Articulate dashboard in the Umbraco Settings section**. BlogML export remains available from the same dashboard.

This page documents the current Articulate 6 workflow.

<img src="Images/blogml-importer-dashboard.png" alt="Articulate BlogML importer dashboard in the Umbraco Settings section" width="800" />

<img src="Images/blogml-verify-file-analysis.png" alt="Verify file analysis showing allowed and blocked external image hosts" width="800" />

<img src="Images/blogml-disqus-export-success.png" alt="Successful BlogML import with Disqus export or download state" width="800" />

## Current import workflow

1. Open the Articulate dashboard in Settings.
2. Select the target blog node.
3. Upload a BlogML or WordPress WXR `.xml` file.
4. Choose **Verify file** before importing.
5. Review the summary and adjust options.
6. Run the import.

The verify step is important in Articulate 6 because it auto-detects the XML format, analyses the file before import, and reports:

- detected format (`BlogML` or `WordPress WXR`)
- post count
- source site title and URL when available
- WordPress page, attachment, category, tag, custom post type, and internal post type counts when importing WXR
- warnings for unsupported WordPress pages, custom post types, and custom meta
- external image count
- unique external hosts found in the import file
- which hosts are currently blocked by Articulate's external image safety rules

The verify step reports the hosts declared in the import file. During the actual import, Articulate also validates any redirect targets before downloading external images, so every fetched host still needs to be explicitly allowlisted in `Articulate:AllowedMediaHosts` and pass Articulate's metadata, local/private address, and wildcard DNS protections.

## WordPress WXR import scope

WordPress WXR import currently imports WordPress `post` items only. This keeps the migration path focused on Articulate's blog content model.

The following WordPress concepts are detected and shown during verification, but are not imported in this first pass:

- pages
- custom post types
- menus and navigation items
- widgets and reusable blocks
- comments
- arbitrary custom meta
- full media-library attachment migration

WXR attachments are counted during verification. If **Import First Image from Post Attachments** is enabled, Articulate can use a WXR featured-image attachment reference or the first image in post content as the candidate post image, but the download still goes through the same trusted-host and SSRF protections as BlogML image import.

## Available import options

The current dashboard supports options including:

- `Overwrite`
- `Publish`
- `RegexMatch`
- `RegexReplace`
- `Export Disqus Xml`
- `Import First Image from Post Attachments`

## External image import and trusted hosts

Articulate treats external BlogML image import as an opt-in convenience feature for trusted hosts.

Current behaviour:

- if `AllowedMediaHosts` is empty, external image downloads are disabled
- BlogML posts can still import successfully without downloading those external images
- host allowlisting is checked during the verify step and again during download
- known cloud metadata hosts and wildcard DNS helper domains are blocked even if they appear in the allowlist
- redirects are limited and revalidated on every hop
- redirect targets must still be explicitly allowlisted
- external image downloads use direct validated connections and do not inherit ambient proxy or authentication headers from application `HttpClient` configuration
- external, embedded base64, MetaWeblog media-object, and Markdown editor images are capped by `Articulate:MaxImportImageBytes`

Configure trusted hosts in:

```json
"Articulate": {
  "AllowedMediaHosts": [
    "images.example.com",
    "cdn.example.com"
  ]
}
```

## Local development imports

If you need to import from localhost or private-network hosts during development:

- add the host to `Articulate:AllowedMediaHosts`
- set `Articulate:AllowUnsafeLocalExternalImageHostsInDevelopment` to `true`
- use a non-production runtime mode such as `BackofficeDevelopment`

That override is ignored in production mode. Cloud metadata endpoints remain blocked even when this development override is enabled.

For BlogML export/import round-trip tests, use an importer-reachable media hostname end-to-end. `localhost` only works when the importer resolves it to the exporting site. If not, rewrite the BlogML media URLs before import or configure the exporting site to emit a reachable hostname instead.

The repository `docker-compose.yml` includes commented example environment variables for the common `host.docker.internal` Docker test setup.

## Regex replacement

The regex options are still useful when migrating from another blogging platform whose image or media URLs must be rewritten.

Typical use cases include:

- mapping external image URLs to local media paths
- rewriting attachment or CDN URLs
- cleaning up older HTML before content lands in Articulate

### Example: BlogEngine.NET migration

If you are importing from BlogEngine.NET, image paths in posts typically need rewriting. Upload your exported media files to a folder in Umbraco, for example:

```
~/media/articulate-import/
```

Then use a regex match expression to find the old image paths:

```
http://example\.com/image\.axd\?picture=(.*?)("|')
```

And the regex replace expression to rewrite them:

```
/media/articulate-import/$1$2
```

This rewrites embedded image references to point at the new local media path.

## Disqus XML export

When **Export Disqus Xml** is enabled and comments exist in the BlogML file, Articulate can generate a Disqus-compatible XML export after the import completes.

Use that file to continue managing comments in Disqus after moving posts into Articulate.

## Importing the first image

When **Import First Image from Post Attachments** is enabled, Articulate can import the first image attachment and use it as the post image when the target setup supports that behaviour.

This is especially helpful when migrating older posts into themes that use `postImage`.

## Migrating from Articulate 5

When moving from Articulate 5 to Articulate 6:

- BlogML export/import is a valid migration path
- media in `media/articulate` is **not** auto-migrated
- `postImage` can often be mapped from base64 or an attachment during import
- inline images outside that workflow still need to be moved separately

Use [Migration from v5 to v6](Migration-from-v5-to-v6) for the broader upgrade checklist.

## Reference sample BlogML files

If you want a quick format reference or a safe file to test the importer with, the wiki still includes sample BlogML files:

- [Sample BlogML file 1](BlogMLSample1.xml)
- [Sample BlogML file 2](BlogMLSample2.xml)
- [Sample BlogML file 3](BlogMLSample3.xml)
