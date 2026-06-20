# Welcome to the Articulate wiki

Articulate has four release tracks:

- **Articulate 7.x** for Umbraco 18+ on .NET 10 (release candidate)
- **Articulate 6.1.x** for Umbraco `17.4.0+` on .NET 10 (current)
- **Articulate 6.0.x** for Umbraco `16.5.1+` on .NET 9 or Umbraco `17.4.0+` on .NET 10 (previous release)
- **Articulate 5.x** for Umbraco 13 LTS in maintenance mode

This wiki documents Articulate 6.1 and 7 as the current product lines. Notes
for 6.0 and 5.x remain where they help with upgrades or long-lived sites.

## Current documentation

### [Installation](Installation)

Choose the correct Articulate package for your Umbraco version, install it,
and create your first blog.

### [Configuration](Configuration)

Configure Articulate with `appsettings.json`, including excerpt generation, import limits, rich text upgrade behaviour, and markdown editor authentication settings.

### [Settings Reference](Settings-Reference)

Quick reference for appsettings keys and the important settings stored on each Articulate blog root node.

### [Multi-blog and Routing](Multi-blog-and-routing)

How multiple Articulate roots coexist, how domains and path segments are validated, and which route names are optional.

### [Creating a blog post](Creating-a-blog-post)

Create posts directly in Umbraco or with the standalone markdown editor at `/a-new/`.

### [Open Live Writer and MetaWeblog](Open-Live-Writer-and-MetaWeblog)

Connect Open Live Writer to Articulate, understand the current discovery routes, and find the MetaWeblog endpoint when manual setup is needed.

### [Markdown Editor Authentication](Markdown-Editor-Authentication)

Set up the OpenIddict client configuration required for the standalone
markdown editor.

### [Importing](Importing)

Import BlogML through the Settings dashboard, verify files before import, and configure trusted external image hosts.

### [Comments](Comments)

Use the built-in Disqus partials, understand the current `disqusShortname` behaviour, and export Disqus XML during BlogML migration.

### [Themes](Themes)

Start with the current theme docs, built-in themes, copied theme workflow, and the v6 view and asset layout.

### [Migration from v5 to v6](Migration-from-v5-to-v6)

Upgrade planning guide for moving from Articulate 5 on Umbraco 13 to
Articulate 6.0 or 6.1.

## Legacy v5 notes

- Articulate 5.x remains relevant only for Umbraco 13 LTS maintenance.
- Older pages in this wiki may still include short v5 appendices, especially for startup configuration and package installation.
- If you are upgrading, prefer the current guidance on this wiki and use
  [Migration from v5 to v6](Migration-from-v5-to-v6) for the differences that
  matter.

## Preserved page map

- [Installation](Installation)
- [Themes](Themes)
- [Installed themes](Installed-Themes)
- [Theme file structure](Theme-File-Structure)
- [Creating a theme](Creating-a-theme)
- [Creating a blog post](Creating-a-blog-post)
- [Comments](Comments)
- [Importing](Importing)
- [Configuration](Configuration)
- [Settings Reference](Settings-Reference)
- [Multi-blog and Routing](Multi-blog-and-routing)

## Related links

- [GitHub repository](https://github.com/Shazwazza/Articulate)
- [Releases](https://github.com/Shazwazza/Articulate/releases)
- [Issues](https://github.com/Shazwazza/Articulate/issues)
