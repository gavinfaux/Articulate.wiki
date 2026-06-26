After installation a new dashboard will be available in the Developer section:

![BlogMl Dashboard](https://raw.githubusercontent.com/Shazwazza/Articulate/master/assets/BlogMlImportDashboard.png)

## Options

Most of the options are self explanatory apart from the regex match expressions. These are used to replace certain text in each imported blog post. A good example of this is if you are importing from BlogEngine.Net, you'll want to replace the image paths in the posts with new valid Umbraco images paths.

In this example, you'd want to upload your exported media/image files from BlogEngine.Net and add them to your Umbraco site's files. For this example, we'll upload all images to the folder:

> ~/media/articulate-import/

This example will assume we are importing from the shazwazza.com blog which have images/media paths prefixed with http://shazwazza.com. Then in the regex match expression we would use the expression:

> http://shazwazza\.com/image\.axd\?picture=(.*?)("|')

In the regex replace you'd use:

> /media/articulate-import/$1$2

And this will ensure that the image paths are now correct.

The last option: Export Disqus Xml is used if you want to import the comments from the BlogMl into your Disqus account. If you select this checkbox you will be presented with a link to download the XML to use to import comments to your Disqus account with the correct (new) blog post IDs.

## External image import safety

The BlogML importer can download the first external image attachment per post when **Import First Image from Post Attachments** is enabled. To keep this safe:

- Set `Articulate:AllowedMediaHosts` to the list of hosts you trust. Empty = no external image downloads (posts still import).
- `Articulate:MaxImportImageBytes` (default 10 MB) caps each image after the request is received.
- Use the **Verify file** button in the backoffice importer to see which external hosts a BlogML file references and which are currently allowed or blocked.
- Redirects are limited and revalidated on every hop. Targets must still be allowlisted, pass IP safety checks, and cannot downgrade from HTTPS to HTTP.
- Production environments ignore the local/private-host override (`AllowUnsafeLocalExternalImageHostsInDevelopment`).

For full rules, see [Configuration: External image import safety](https://github.com/Shazwazza/Articulate/blob/develop/docs/configuration.md#external-image-import-and-trusted-hosts).

## Giscus caveat

Giscus comments live in GitHub Discussions — there is no Giscus-side export. If you import a BlogML file that contains comments and your blog is configured for Giscus, those comments are silently dropped. Choose **Export Disqus Xml** if you need to preserve comments during a BlogML import; the resulting XML can be re-imported into a Disqus account.

The BlogML importer logs a warning when this combination is detected (BlogML has comments, Giscus is configured, Disqus export was not requested).

## Sample BlogMl files

Some people have been asking to see some sample BlogMl files as a reference, so here are 2 different samples:

* [Sample1](BlogMLSample1.xml)
* [Sample2](BlogMLSample2.xml)
