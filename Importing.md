# Importing and exporting (BlogML)

Use the Articulate backoffice dashboard to import BlogML XML and export your current content.

![BlogMl Dashboard](https://raw.githubusercontent.com/wiki/Shazwazza/Articulate/Images/BlogMlImportDashboard.png)

## Options

- File type: BlogML XML only.
- Size: imports up to 50 MB.
- Regex match/replace: useful when migrating image paths (for example, from BlogEngine.NET) to your Umbraco site.
- Export Disqus XML: after import you can download a Disqus XML file to import comments into Disqus.

Note: If your import is rejected due to file size limits, see [Configuration > Advanced: request size limits](Configuration#advanced-request-size-limits-optional).

### Example: rewrite image URLs

Upload your images to a folder such as:

> ~/media/articulate-import/

If the source site uses URLs like `http://shazwazza.com/image.axd?picture=...`, use:

Match:

> `http://shazwazza\.com/image\.axd\?picture=(.*?)("|')`

Replace:

> `/media/articulate-import/$1$2`

## Sample BlogML files

For reference:

 
- [Sample1](BlogMLSample1.xml)
- [Sample2](BlogMLSample2.xml)

 