# Installation

Match the Articulate package line to your Umbraco installation:

| Umbraco                | Articulate |
|------------------------|------------|
| Umbraco 18             | 7.x (release candidate) |
| Umbraco 17.4+          | 6.1.x |
| Umbraco 16.5+ or 17.4+ | 6.0.x |
| Umbraco 13 LTS         | 5.x |

## Umbraco back office

You can install Articulate as an Umbraco package from [marketplace.umbraco.com](https://marketplace.umbraco.com) and install a local package, or by finding Articulate in the package repository in the Umbraco back office.

Once installed, Articulate will create all of the required documents and also a sample blog post.

## Manually

To manually install a new Articulate blog, you will first need to install the package so the correct document and data types are installed. After that all you need to do is create an 'Articulate' node type in your Umbraco content tree. Articulate will automatically then create all required child nodes. Then all you need to do is publish these nodes and you will have a new Articulate blog root.

If for some reason the Authors or Archive nodes are not set to "List Views", you will need to manually set this in your document type settings for both "Articulate Authors" and "Articulate Archive" doc types - **both of these need to be list views**

## NuGet

You can install Articulate via [NuGet](https://www.nuget.org/packages/Articulate):

```shell
dotnet add package Articulate             # Umbraco 17 / Articulate 6.1
dotnet add package Articulate --prerelease # Umbraco 18 / Articulate 7.x release candidate
```

NuGet cannot install Umbraco data, so you'll need to either use the Articulate dashboard to create the default Articulate document types, data types and content structure, or boot the site once and let the package migrations run. Either way, after the data types and document types are in place, publish the nodes to activate the blog.

In fact the Articulate dashboard can be used to upgrade installations too and will put all the schema elements in sync like data types, document types, etc… with the latest release.
