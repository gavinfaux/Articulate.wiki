# Upgrading Articulate

Planning an upgrade? This page highlights the changes that matter when moving from Articulate 5
on Umbraco 13 to Articulate 6.0, 7.0, or 8.0.

For a short upgrade checklist, see the last section. The detailed sections are mainly for sites with custom themes or editor settings.

For the current package-to-Umbraco compatibility matrix and install commands, see [Installation](Installation). This page covers upgrade-specific changes.

Articulate 5 and later starter content uses the `VAPOR` theme. Upgrades keep
the theme value already stored on the blog root.

## Big changes in v6, v7, and v8

### Package layout

Articulate 6, 7, and 8 ship as the main `Articulate` package with the backoffice extension and static assets included.

### Theme structure

Theme customization no longer fits the old one-package-folder model.

The current layout:

- Copied and custom theme views live in the site's Articulate theme views folder.
- Copied and custom theme assets live in the matching public Articulate theme assets folder.
- Older themes that put views directly under the theme root still resolve as a legacy path for compatibility.

### Optional theme layout modernization

Older Articulate themes (and the current built-in themes) use a `Master.cshtml` layout. Every page view sets `Layout = "Master.cshtml"` explicitly. There is no `_ViewStart.cshtml`.

Existing themes can continue using this convention. New and copied themes may use
the standard ASP.NET Core Razor layout pattern instead:

- add `_ViewStart.cshtml` containing `Layout = "_Layout.cshtml";`
- rename/replace `Master.cshtml` with `_Layout.cshtml`
- remove the per-page `Layout = "Master.cshtml"` lines — Razor applies
  `_Layout.cshtml` automatically through `_ViewStart.cshtml`

The bundled **Sample** RCL theme demonstrates the recommended setup.

### Theme copying

You can still copy a built-in theme, but the destination name must not match a built-in theme name.

### Umbraco 13 specifics

On Umbraco 13, older Articulate 5 installs may need pending migrations run and the `Articulate Image Picker` data type saved once. This repairs bundled demo-media references.

### Custom theme upgrade checklist

Older Articulate themes may need one or more of these changes when upgrading
to Articulate 6, 7, or 8:

- views and assets moved into their current separate roots
  (`Views/ArticulateThemes/{Theme}/Views/` and
  `wwwroot/App_Plugins/Articulate/Themes/{Theme}/assets/`)
- replace legacy `Html` and `Url` helpers with the current model extension methods
- partial rendering switched to `Html.PartialAsync`
- URL-bearing CSS values passed through the current safe CSS helpers
- `CommentsDisqus.cshtml` remains the Disqus comment partial
- an `Authors.cshtml` view added if the authors directory should be displayed

### Authors directory

In older Articulate versions, `redirectArchive` also redirected the `/authors/` path. Current Articulate versions narrow its scope: `redirectArchive` controls only archive/list duplicate pages. If the active theme provides `Authors.cshtml`, `/authors/` renders the authors directory. Otherwise `/authors/` redirects to the blog root.

### Rich text editor migration

Articulate keeps the existing rich-text schema. On first boot, it switches the
editor to TipTap only when TinyMCE is not available.

That keeps the new content-block and RTE work compatible with the
`ArticulateRichText` content type. The UI moves to TipTap only when the
TinyMCE package is absent.

To keep TinyMCE compatibility, install the
[TinyMCE.Umbraco](https://github.com/ProWorksCorporation/TinyMCE-Umbraco)
package before starting your site. When TinyMCE is registered, Articulate skips
the UI migration and keeps that installation's TinyMCE configuration in place.
Once Umbraco records the migration step as complete, it does not re-run. So
the package needs to be present before the first upgrade run.

Articulate normalizes rich-text values for excerpts, BlogML export, MetaWeblog
reads, Disqus export, and search snippets. When content is published, Umbraco
renders the rich-text property through its normal pipeline, including configured
blocks and theme partials.

### Rich-text behavior after the migration

The migration writes a default Tiptap configuration to the `ArticulateRichText`
data type. Body rendering and excerpts handle blocks differently:

- **Post body** uses Umbraco's published-content rendering. Inline Block RTE
  (`<umb-rte-block>` elements) works in both Tiptap and TinyMCE.Umbraco once you
  enable the block extension on the data type. Block support is opt-in; enable it
  in `Settings → Data Types → ArticulateRichText`. Block List and Block Grid are
  separate Umbraco property editors and work with any editor.
- **Auto-generated excerpts** use the text markup and exclude block content, so
  they remain short summaries.

The migration runs once at first boot; it does not overwrite a Tiptap-using data type. To add or remove extensions after install, edit the data type in `Settings → Data Types → ArticulateRichText → Editor settings`. Changes persist across upgrades.

The same behavior applies if you keep TinyMCE. Block rendering follows the
property-editor configuration in Umbraco.

### BlogML and rich text

BlogML carries HTML content. It does not preserve the full Tiptap document model
or structured block data.

Articulate handles each post format like this:

- **Markdown posts**: Articulate reads the stored Markdown and converts it to
  HTML for the BlogML export.
- **Rich-text posts**: Articulate reads the stored `richText` HTML as-is. It
  does not run published-content rendering or expand Block RTE, Block List, or
  Block Grid data during export.
- **BlogML imports**: Articulate reads HTML or text and writes sanitised HTML
  into `richText`. It does not reconstruct Tiptap JSON or structured blocks.
- **Post images**: with **Import First Image from Post Attachments** enabled,
  Articulate selects the first `image/*` attachment, validates it, saves it to
  the media library, and sets `postImage`. An external image also needs an
  allowed host and a successful download.

Inline media that is not selected as the post image needs a separate copy and
URL update.


### Search and snippet output

Search snippets and list-view excerpts follow the same pattern: Articulate
derives the public snippet from rendered markup.

## Quick upgrade checklist

1. Upgrade the Umbraco platform to a supported Articulate target.
2. Install the current `Articulate` package.
3. Move Articulate configuration into `appsettings.json`.
4. Set `UmbracoApplicationUrl`.
5. Configure markdown editor auth if you use `/a-new/`.
6. Review custom themes for path, helper, and layout changes. If you want to
   modernize a legacy `Master.cshtml` theme, move it to `_Layout.cshtml` +
   `_ViewStart.cshtml`; this is optional.
7. If you need to keep TinyMCE compatibility, install [TinyMCE.Umbraco](https://github.com/ProWorksCorporation/TinyMCE-Umbraco) before starting. Articulate skips the TipTap UI migration automatically when TinyMCE is registered.
8. Decide whether to upgrade in place or use BlogML export/import.
9. Plan a separate migration for `media/articulate` and any inline images not handled by BlogML import.

## Related pages

- [Installation](Installation)
- [Configuration](Configuration)
- [Importing](Importing)
- [Creating a theme](Creating-a-theme)
