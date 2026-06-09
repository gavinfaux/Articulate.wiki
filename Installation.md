# Installation

Articulate has two supported tracks:

- **Articulate 6.x**: Umbraco `16.5.1+` on .NET 9, or Umbraco `17.4.0+` on .NET 10
- **Articulate 5.x**: Umbraco 13 LTS, now in maintenance mode

The current guidance on this page is for Articulate 6. Legacy v5 notes are included at the end.

## Articulate 6.x installation

Install the main package:

```bash
dotnet add package Articulate
```

Articulate 6 ships as a single package that includes:

- the Articulate runtime
- the backoffice extension
- static assets used by the backoffice and built-in themes

You do not need to manually copy package files into your site for a standard Articulate 6 installation.

## After installation

Start the site and sign in to the Umbraco backoffice.

The Articulate dashboard now appears in the **Settings** section. This replaces older guidance that referred to the **Developer** section in previous Umbraco and Articulate versions.

Use the Settings dashboard to:

- verify Articulate is installed correctly
- run import and export workflows
- work with current backoffice tooling

<img src="Images/installation-settings-articulate-dashboard.png" alt="Settings section showing the Articulate dashboard" width="800" />

<img src="Images/installation-articulate-package-installed.png" alt="Installed Articulate package or backoffice extension visible in Umbraco" width="800" />

<img src="Images/installation-articulate-settings-extension-insights.png" alt="Articulate installation and settings extension details in Umbraco" width="800" />

## Building from source

When working from source, run the test website for the target you want to validate:

```bash
dotnet run -f net9.0 --project src/Articulate.Tests.Website/Articulate.Tests.Website.csproj
```

Use `-f net9.0` for Umbraco 16 / .NET 9, or `-f net10.0` for Umbraco 17 / .NET 10.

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

For long-term projects, prefer upgrading to Articulate 6 on Umbraco 16+ or 17+.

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
