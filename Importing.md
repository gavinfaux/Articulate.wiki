# Importing

Articulate imports BlogML from the **Articulate dashboard in the Umbraco Settings section**. BlogML export remains available from the same dashboard.

This workflow applies to Articulate 6.1 and 7.

![Articulate BlogML importer dashboard in the Umbraco Settings section](Images/blogml-importer-dashboard.png)

![Verify file analysis showing allowed and blocked external image hosts](Images/blogml-verify-file-analysis.png)

![Successful BlogML import with Disqus export or download state](Images/blogml-disqus-export-success.png)

## Current import workflow

1. Open the Articulate dashboard in Settings.
2. Select the target blog node.
3. Upload a BlogML `.xml` file.
4. Choose **Verify file** before importing.
5. Review the summary and adjust options.
6. Run the import.

The verify step analyses the file before import and reports:

- detected format
- post count
- source site title and URL when available
- external image count
- unique external hosts found in the import file
- which hosts are currently blocked by Articulate's external image safety rules

The verify step reports the hosts declared in the import file. At import time, redirect targets are re-validated. Every fetched host must be in `Articulate:AllowedMediaHosts` and pass metadata, local/private address, and wildcard DNS blocks.

## Available import options

The current dashboard supports options including:

- `Overwrite`
- `Publish`
- `RegexMatch`
- `RegexReplace`
- `Export Disqus Xml`
- `Import First Image from Post Attachments`

## External image import and trusted hosts

Articulate treats external BlogML image import as an opt-in convenience feature for trusted hosts. You must explicitly allowlist any hosts you want to download images from.

Current behaviour:

- if `AllowedMediaHosts` is empty, external image downloads are disabled
- BlogML posts can still import successfully without downloading those external images
- host allowlisting is checked during the verify step and again during download
- known cloud metadata hosts and wildcard DNS helper domains are blocked even if they appear in the allowlist
- redirects are limited and revalidated on every hop
- redirects cannot downgrade from HTTPS to HTTP
- redirect targets must also be explicitly allowlisted
- images are validated against Umbraco upload rules and image file types
- downloads are pinned to the validated IP address for the actual connection
- external image downloads use direct validated connections and do not inherit ambient proxy or authentication headers from application `HttpClient` configuration
- external, embedded base64, MetaWeblog media-object, and Markdown editor images are capped by `Articulate:MaxImportImageBytes`

### CDN redirects

Common CDN-style redirects (e.g. `images.example.com` → `cdn.example.com`) work **as long as both hosts are explicitly allowlisted**.

### Importing without external images

BlogML posts import successfully even if external images cannot be downloaded. The import proceeds; only the external image attachment download is skipped when the host is not allowlisted.

### Proxy and authenticated image hosts

External image import uses its own connection — no ambient proxy or auth headers from app `HttpClient` config. If your environment needs a corporate proxy or the source host requires auth headers, download images separately or expose a temporary trusted migration endpoint instead.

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

```bash
~/media/articulate-import/
```

Then use a regex match expression to find the old image paths:

```regex
http://example\.com/image\.axd\?picture=(.*?)("|')
```

And the regex replace expression to rewrite them:

```regex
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

When moving from Articulate 5 to a current Articulate release:

- BlogML export/import is a valid migration path
- media in `media/articulate` is **not** auto-migrated
- `postImage` can often be mapped from base64 or an attachment during import
- inline images outside that workflow still need to be moved separately

Use [Migration from v5 to v6](Migration-from-v5-to-v6) for the broader upgrade checklist.

## Reference sample BlogML files

If you want a quick format reference or a safe file to test the importer with, the wiki still includes sample BlogML files:

- [Sample BlogML file 1](BlogMLSample1.xml)
- [Sample BlogML file 2](BlogMLSample2.xml)
