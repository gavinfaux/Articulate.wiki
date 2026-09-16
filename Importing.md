After installation, the BlogML tools are available in the Settings section:

![BlogML dashboard](Images/blogml-importer-dashboard.webp)

## Options

Use regex match and replace expressions to rewrite text in imported blog posts. A common case is importing from BlogEngine.Net and rewriting image paths to valid Umbraco media paths.

Upload the exported media/image files from BlogEngine.Net to your Umbraco site's media library. This example assumes they live under `/media/articulate-import/`.

This example assumes you import from the shazwazza.com blog, where image paths are prefixed with `http://shazwazza.com`. In the regex match expression, use:

> `http://shazwazza\.com/image\.axd\?picture=(.*?)("|')`

In regex replace, use:

> `/media/articulate-import/$1$2`

This rewrites the image paths.

The **Export Disqus Xml** option preserves comments when you want to import BlogML into Disqus. Articulate shows a download link for XML with the correct new blog post IDs.

## External image import safety

The BlogML importer can download the first external image attachment per post when **Import First Image from Post Attachments** is on. To stay safe:

- Set `Articulate:AllowedMediaHosts` to the list of hosts you trust. An empty value disables external image downloads; posts still import.
- `Articulate:MaxImportImageBytes` (default 10 MB) caps each image after the request is received.
- Use the **Verify file** button in the importer to see which external hosts a BlogML file references and whether each is allowed.
- Redirects are limited and revalidated on every hop. Targets must still be allowlisted, pass IP safety checks, and cannot downgrade from HTTPS to HTTP.
- Production environments ignore the local/private-host override (`AllowUnsafeLocalExternalImageHostsInDevelopment`).

![BlogML file verification and external-host analysis](Images/blogml-verify-file-analysis.png)

For related appsettings, see [Configuration](Configuration) and [Settings Reference](Settings-Reference).

## Comment export caveat

Comments are not part of the BlogML post data. To preserve Disqus comments when importing, choose **Export Disqus Xml** and import the resulting XML into Disqus.

The importer does not migrate comments automatically. When Giscus is the configured provider and the BlogML contains comments, the importer logs a warning; Giscus has no import endpoint, so export the Disqus XML and convert it to GitHub Discussions separately. The migration utility in `build/giscus-migrate.cs` helps; see [Comments](Comments#caveats).

![BlogML Disqus export success](Images/blogml-disqus-export-success.webp)

## BlogML export

The BlogML exporter only includes **published** posts. It skips drafts and unpublished content; it cannot export them.

## Upload and request limits

`Articulate:MaxImportImageBytes` limits each image after Articulate receives a request. Large BlogML, Markdown, or MetaWeblog requests can be rejected earlier by the hosting stack.

Keep these limits aligned across the stack:

- `Umbraco:CMS:Runtime:MaxRequestLength` (KB)
- ASP.NET Core `FormOptions.MultipartBodyLengthLimit` (bytes)
- Kestrel `Limits.MaxRequestBodySize` (bytes)
- IIS request limits (bytes), when IIS is used

If any layer has a lower limit than the others, uploads fail with `413 Payload Too Large`. The limit must cover the import file plus multipart overhead.

Example for a 100 MB request limit:

```csharp
using Microsoft.AspNetCore.Http.Features;
using Microsoft.AspNetCore.Server.IIS;
using Microsoft.AspNetCore.Server.Kestrel.Core;

builder.Services.Configure<FormOptions>(options =>
{
    options.MultipartBodyLengthLimit = 104857600;
});

builder.Services.Configure<KestrelServerOptions>(options =>
{
    options.Limits.MaxRequestBodySize = 104857600;
});

builder.Services.Configure<IISServerOptions>(options =>
{
    options.MaxRequestBodySize = 104857600;
});
```

```json
{
  "Umbraco": {
    "CMS": {
      "Runtime": {
        "MaxRequestLength": 102400
      }
    }
  }
}
```

`MaxRequestLength` is in KB. The ASP.NET Core server limits above are in bytes. IIS-hosted deployments may also need the corresponding `web.config` request-filtering limit.

## Sample BlogML files

The following sample BlogML files are available for reference:

* [Sample1](BlogMLSample1.xml)
* [Sample2](BlogMLSample2.xml)
