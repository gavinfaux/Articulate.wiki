After installation a new dashboard will be available in the Developer section:

![BlogMl Dashboard](https://raw.githubusercontent.com/Shazwazza/Articulate/master/assets/BlogMlImportDashboard.png)

## Options

Most options are straightforward. The regex match expressions rewrite text in each imported blog post. A common case is importing from BlogEngine.Net and rewriting image paths to valid Umbraco media paths.

To use the regex, upload the exported media/image files from BlogEngine.Net to your Umbraco site's media library. Suppose they live under `/media/articulate-import/`.

This example assumes you import from the shazwazza.com blog, where image paths are prefixed with `http://shazwazza.com`. In the regex match expression, use:

> `http://shazwazza\.com/image\.axd\?picture=(.*?)("|')`

In regex replace, use:

> `/media/articulate-import/$1$2`

This rewrites the image paths.

The **Export Disqus Xml** option preserves comments when you want to import BlogML into Disqus. Articulate shows a download link for XML with the correct new blog post IDs.

## External image import safety

The BlogML importer can download the first external image attachment per post when **Import First Image from Post Attachments** is on. To stay safe:

- Set `Articulate:AllowedMediaHosts` to the list of hosts you trust. Empty = no external image downloads (posts still import).
- `Articulate:MaxImportImageBytes` (default 10 MB) caps each image after the request is received.
- Use the **Verify file** button in the importer to see which external hosts a BlogML file references and whether each is allowed.
- Redirects are limited and revalidated on every hop. Targets must still be allowlisted, pass IP safety checks, and cannot downgrade from HTTPS to HTTP.
- Production environments ignore the local/private-host override (`AllowUnsafeLocalExternalImageHostsInDevelopment`).

For related appsettings, see [Configuration](Configuration) and [Settings Reference](Settings-Reference).

## Giscus caveat

Giscus comments live in GitHub Discussions — there is no Giscus-side export. To preserve them when importing a BlogML file, choose **Export Disqus Xml**. The resulting XML can be re-imported into a Disqus account.

The importer logs a warning when this combination is detected (BlogML has comments, Giscus is configured, Disqus export was not requested).

BlogML import and export are HTML-oriented compatibility paths. For rich-text sources, Articulate normalizes stored raw HTML and JSON with `markup` before excerpts, exports, or XML-RPC reads.

BlogML does not carry Tiptap block structure. Imported content lands as
sanitized HTML in `richText`. The editor may later display the post through
the active rich-text UI. The import itself does not rebuild blocks and does
not preserve the editor JSON envelope.

## BlogML export

The BlogML exporter (Articulate dashboard) only includes **published** posts.
Drafts and unpublished content are skipped. `BlogMlExporter.AddBlogPosts`
filters on `child.Published` with no toggle. There is no "export all" option
today. A flag to include unpublished content is a possible future enhancement.

## Upload and request limits

`Articulate:MaxImportImageBytes` limits each image after Articulate receives a
request. Large BlogML, WXR, Markdown, or MetaWeblog requests can be rejected
earlier by the hosting stack.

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

`MaxRequestLength` is in KB. The ASP.NET Core server limits above are in
bytes. IIS-hosted deployments may also need the corresponding `web.config`
request-filtering limit.

## Sample BlogMl files

Here are two sample BlogML files for reference:

* [Sample1](BlogMLSample1.xml)
* [Sample2](BlogMLSample2.xml)
