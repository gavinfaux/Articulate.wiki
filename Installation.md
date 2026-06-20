# Installation

Choose the package line that matches your Umbraco installation:

- **Articulate 7.x**: Umbraco 18+ on .NET 10 (release candidate)
- **Articulate 6.1.x**: Umbraco `17.4.0+` on .NET 10 (current)
- **Articulate 6.0.x**: Umbraco `16.5.1+` on .NET 9, or Umbraco `17.4.0+` on .NET 10 (previous release)
- **Articulate 5.x**: Umbraco 13 LTS, in maintenance mode

The installation flow is the same for Articulate 6.1 and 7.

## Install from NuGet

Install the main package:

```bash
dotnet add package Articulate
```

The package includes:

- the Articulate runtime
- the backoffice extension
- static assets used by the backoffice and built-in themes

You do not need to copy Backoffice or theme assets manually.

## After installation

Start the site and sign in to the Umbraco backoffice.

The Articulate dashboard now appears in the **Settings** section. This replaces older guidance that referred to the **Developer** section in previous Umbraco and Articulate versions.

Use the Settings dashboard to:

- verify Articulate is installed correctly
- run import and export workflows
- work with current backoffice tooling

![Settings section showing the Articulate dashboard](Images/installation-settings-articulate-dashboard.png)

![Installed Articulate package or backoffice extension visible in Umbraco](Images/installation-articulate-package-installed.png)

![Articulate installation and settings extension details in Umbraco](Images/installation-articulate-settings-extension-insights.png)

## Articulate 7 release candidates

Until Articulate 7 reaches a stable release, include the release-candidate
version explicitly:

```bash
dotnet add package Articulate --version 7.0.0-rc.1
```

NuGet may show a newer release candidate; use the latest version compatible
with your Umbraco 18 installation.

## Creating the first blog

Once Articulate is installed, create an `Articulate` root node in the content tree if your environment does not already include one.

When a new Articulate root node is saved, Articulate ensures the required child nodes exist:

- `Articles` (`ArticulateArchive`)
- `Authors` (`ArticulateAuthors`)

In current Umbraco backoffice flows, new Articulate roots also start with preset defaults such as:

- theme `Material`
- page size `10`
- default URL names for categories, tags, and search

If you create more than one Articulate root, also review [Multi-blog and Routing](Multi-blog-and-routing).

## Upgrading from Articulate 5

For long-term projects, prefer upgrading to Articulate 6.1 on Umbraco 17 or
Articulate 7 on Umbraco 18.

Use [Migration from v5 to v6](Migration-from-v5-to-v6) for the full checklist. The short version is:

- upgrade the hosting platform first
- move Articulate configuration into `appsettings.json`
- decide whether existing Articulate rich text data types should remain TinyMCE-compatible or migrate to `TipTap`
- review custom themes for helper and folder-structure changes
- plan media migration separately if you used `media/articulate`

If you need to preserve an existing TinyMCE-compatible setup, install the [TinyMCE.Umbraco](https://github.com/ProWorksCorporation/TinyMCE-Umbraco) package before starting your site. Articulate only migrates the built-in rich text data type to TipTap when TinyMCE is not registered; if TinyMCE is present, the migration is skipped automatically.

## Legacy v5 notes

Articulate 5.x remains available for Umbraco 13 LTS, but the current package and configuration story is different from v6.

Older installation guidance often referred to:

- installing from the Umbraco package repository or marketplace
- working from the Umbraco Developer section
- using older package migration flows

That guidance should be treated as historical context only when maintaining an existing Umbraco 13 site.
