# Installation

## Umbraco 15/16/17 (v6) via NuGet

Install the package from NuGet:

```powershell
PM> Install-Package Articulate
```

Or with the .NET CLI:

```bash
dotnet add package Articulate
```

After installation, use the Articulate dashboard to create the default document types, data types, and content structure.

[Image: install-dashboard.png]

### Verify it worked

1. In the backoffice, confirm an Articulate blog root with Authors and Archive nodes exists.
1. Browse to your site and check the blog home renders.

### Next steps

1. Create your first post (see Creating a blog post).
1. Copy a built‑in theme to customise (see Backoffice Management → Themes).
1. Optional: import content using BlogML.

## Umbraco 13 (v5) via the back office

You can install Articulate as an Umbraco package by downloading it from [our.umbraco.com](http://our.umbraco.org/projects/starter-kits/articulate) or by finding Articulate in the Umbraco back office package repository. Once installed, Articulate creates the required documents and a sample post.

If the Authors or Archive nodes are not set to "List View", set this in the document type settings for both "Articulate Authors" and "Articulate Archive" types.

### Supported versions (overview)

- v5 supports Umbraco 13 LTS.
- v6 supports Umbraco 15, 16, and 17.
