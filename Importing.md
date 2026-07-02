After installation a new dashboard will be available in the Developer section:

![BlogMl Dashboard](https://raw.githubusercontent.com/Shazwazza/Articulate/master/assets/BlogMlImportDashboard.png)

## Options

Most of the options are straightforward. The regex match expressions are used to replace certain text in each imported blog post. A common case is importing from BlogEngine.Net and rewriting image paths to valid Umbraco media paths.

In this example, you'd want to upload your exported media/image files from BlogEngine.Net and add them to your Umbraco site's media library. Suppose the uploaded files are available under:

> /media/articulate-import/

This example will assume we are importing from the shazwazza.com blog which have images/media paths prefixed with http://shazwazza.com. Then in the regex match expression we would use the expression:

> http://shazwazza\.com/image\.axd\?picture=(.*?)("|')

In the regex replace you'd use:

> /media/articulate-import/$1$2

And this will ensure that the image paths are now correct.

The **Export Disqus Xml** option is for preserving comments when you want to import BlogML into Disqus. If you select it, Articulate shows a download link for XML with the correct new blog post IDs.

## External image import safety

The BlogML importer can download the first external image attachment per post when **Import First Image from Post Attachments** is enabled. To keep this safe:

- Set `Articulate:AllowedMediaHosts` to the list of hosts you trust. Empty = no external image downloads (posts still import).
- `Articulate:MaxImportImageBytes` (default 10 MB) caps each image after the request is received.
- Use the **Verify file** button in the backoffice importer to see which external hosts a BlogML file references and which are currently allowed or blocked.
- Redirects are limited and revalidated on every hop. Targets must still be allowlisted, pass IP safety checks, and cannot downgrade from HTTPS to HTTP.
- Production environments ignore the local/private-host override (`AllowUnsafeLocalExternalImageHostsInDevelopment`).

For related appsettings, see [Configuration](Configuration) and [Settings Reference](Settings-Reference).

## Giscus caveat

Giscus comments live in GitHub Discussions — there is no Giscus-side export. If you import a BlogML file that contains comments and your blog is configured for Giscus, choose **Export Disqus Xml** if you need to preserve those comments; the resulting XML can be re-imported into a Disqus account.

The BlogML importer logs a warning when this combination is detected (BlogML has comments, Giscus is configured, Disqus export was not requested).

BlogML import and export are HTML-oriented compatibility paths. If the source
post body is rich text, Articulate normalizes stored raw HTML and JSON values
with `markup` before they feed excerpts, exports, or legacy XML-RPC reads.

BlogML does not carry Tiptap block structure. Imported content lands as
sanitized HTML in `richText`; the editor may later display it through the
active rich-text UI, but the import itself does not rebuild blocks or preserve
the editor JSON envelope.

## Sample BlogMl files

Here are two sample BlogML files for reference:

* [Sample1](BlogMLSample1.xml)
* [Sample2](BlogMLSample2.xml)
