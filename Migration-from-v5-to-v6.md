# Migration from v5 to v6

This page summarizes the changes that matter when moving from Articulate 5
on Umbraco 13 to Articulate 6.0 or 6.1.

For the concise upgrade checklist, see the last section.

## Supported platform matrix

| Articulate | Umbraco           | Runtime              | Status            |
|------------|-------------------|----------------------|-------------------|
| `5.x`      | Umbraco 13 LTS    | .NET 8               | Legacy / maintenance |
| `6.0.x`    | Umbraco `16.5.1+` | .NET 9               | Previous release  |
| `6.0.x`    | Umbraco `17.4.0+` | .NET 10              | Previous release  |
| `6.1.x`    | Umbraco `17.5.3+` | .NET 10              | Current            |
| `7.0.x`    | Umbraco `18.0.2+` | .NET 10              | Current            |

Active development lanes: `6.1.x` (Umbraco 17) and `7.0.x` (Umbraco 18). `6.0.x` stays installable on Umbraco 16.5+ or 17.4+ with no new features. Articulate 6 does not support Umbraco 15 or earlier.

## Big changes in v6

### Package layout

Articulate 6 ships as the main `Articulate` package with the backoffice extension and static assets included.

### Theme structure

Theme customization no longer fits the old one-package-folder model.

The current layout:

- Copied and custom theme views live in the site's Articulate theme views folder.
- Copied and custom theme assets live in the matching public Articulate theme assets folder.
- Older themes that put views directly under the theme root still resolve as a legacy path for compatibility.

### Theme layout migration

Older Articulate themes (and the current built-in themes) use a `Master.cshtml` layout. Every page view sets `Layout = "Master.cshtml"` explicitly. There is no `_ViewStart.cshtml`.

New and copied themes should move to the standard ASP.NET Core Razor layout pattern:

- add `_ViewStart.cshtml` containing `Layout = "_Layout.cshtml";`
- rename/replace `Master.cshtml` with `_Layout.cshtml`
- remove the per-page `Layout = "Master.cshtml"` lines — Razor applies
  `_Layout.cshtml` automatically through `_ViewStart.cshtml`

The bundled **Sample** RCL theme demonstrates the recommended setup. Articulate controllers never call either layout file directly. They render the page view and let Razor resolve the layout.

### Theme copying

You can still copy a built-in theme, but the destination name must not match a built-in theme name.

### Umbraco 13 specifics

On Umbraco 13, older Articulate 5 installs may need pending migrations run and the `Articulate Image Picker` data type saved once. This repairs bundled demo-media references.

### Custom theme upgrade checklist

Older Articulate themes may need one or more of these changes when upgrading
to Articulate 6 or 7:

- views and assets moved into their current separate roots
  (`Views/ArticulateThemes/{Theme}/Views/` and
  `wwwroot/App_Plugins/Articulate/Themes/{Theme}/assets/`)
- legacy `Html` and `Url` helpers replaced with model extension methods (e.g.
  `model.RequiresThemedCss(...)`, `model.ThemedAsset(...)`)
- partial rendering switched to `Html.PartialAsync`
- URL-bearing CSS values passed through the current safe CSS helpers
- `CommentsDisqus.cshtml` updated for Giscus markup customization (the partial
  name is kept, but it now dispatches Disqus or Giscus)
- an `Authors.cshtml` view added if the authors directory should be displayed

### Authors directory

In older Articulate versions, `redirectArchive` also redirected the `/authors/` path. Articulate 6 narrows its scope: `redirectArchive` controls only archive/list duplicate pages. If the active theme provides `Authors.cshtml`, `/authors/` renders the authors directory. Otherwise `/authors/` redirects to the blog root.

### Rich text editor migration

Articulate keeps the `Umbraco.RichText` schema stable and only migrates the
`EditorUiAlias` to `Umb.PropertyEditorUi.Tiptap` when TinyMCE is not available
at startup.

That keeps the new content-block and RTE work compatible with the
`ArticulateRichText` content type. The UI moves to TipTap only when the
TinyMCE package is absent.

To keep TinyMCE compatibility, install the
[TinyMCE.Umbraco](https://github.com/ProWorksCorporation/TinyMCE-Umbraco)
package before starting your site. When TinyMCE is registered, Articulate skips
the UI migration and keeps that installation's TinyMCE configuration in place.
Once Umbraco records the migration step as complete, it does not re-run. So
the package needs to be present before the first upgrade run.

Articulate normalizes rich-text values for excerpts, BlogML export, MetaWeblog reads, Disqus export, and search snippets. This keeps raw JSON out of public output. When content is published, Articulate asks Umbraco to render the rich-text property first. Configured blocks and theme partials flow through the normal pipeline.

### Renderer behavior after the migration

The migration writes a default Tiptap configuration to the `ArticulateRichText`
data type. After that, two read paths operate on the field, and they handle
blocks differently:

- **Post body and exports** read through Umbraco's published-content value conversion (`Value<IHtmlEncodedString>`). Inline Block RTE (`<umb-rte-block>` elements) works in both Tiptap and TinyMCE.Umbraco once you enable the block extension on the data type. Block support is opt-in per data type — Articulate's migration omits it. Enable it in `Settings → Data Types → ArticulateRichText`. Block List and Block Grid are separate Umbraco property editors, with their own fields on the document type. They work with any editor.
- **Auto-generated excerpt on save** reads the field through `IArticulateRichTextRenderer.GetMarkup`, which returns only the `Markup` field. Block content is excluded — excerpts are short text summaries.

The migration runs once at first boot; it does not overwrite a Tiptap-using data type. To add or remove extensions after install, edit the data type in `Settings → Data Types → ArticulateRichText → Editor settings`. Changes persist across upgrades.

The same shape applies if you keep TinyMCE. Umbraco stores the value the same way. It renders blocks based on its own property-editor configuration, not on anything Articulate sets up.

### BlogML and rich text

BlogML is a portability format, so Articulate does not round-trip the full
Tiptap document model through it. Exports keep the public HTML that Umbraco
would render. They include configured rich-text blocks where the published
pipeline can resolve them. When importing BlogML, Articulate writes sanitized
HTML back into `richText`. It does not attempt to reconstruct content blocks
or editor JSON.

In practice:

- BlogML export is rendered HTML, not Tiptap JSON.
- BlogML import is HTML or text content, not structured block data.
- Tiptap blocks stay in Umbraco editor storage, not in BlogML transport.
- During BlogML import, `postImage` usually maps to the first imported
  attachment via the `extractFirstImage` flag on the blog root. Other inline
  media needs separate copy and URL update.

### Search and snippet output

Search snippets and list-view excerpts follow the same pattern. Normalize the saved value first, then derive the public snippet from markup. Raw JSON is editor storage; user-facing content is the rendered snippet.

## Quick upgrade checklist

1. Upgrade the Umbraco platform to a supported Articulate 6 target.
2. Install the current `Articulate` package.
3. Move Articulate configuration into `appsettings.json`.
4. Set `UmbracoApplicationUrl`.
5. Configure markdown editor auth if you use `/a-new/`.
6. Review custom themes for path, helper, and layout changes. If a theme still uses the legacy `Master.cshtml` convention, migrate it to `_Layout.cshtml` + `_ViewStart.cshtml`.
7. If you need to keep TinyMCE compatibility, install [TinyMCE.Umbraco](https://github.com/ProWorksCorporation/TinyMCE-Umbraco) before starting. Articulate skips the TipTap UI migration automatically when TinyMCE is registered.
8. Decide whether to upgrade in place or use BlogML export/import.
9. Plan a separate migration for `media/articulate` and any inline images not handled by BlogML import.

## Related pages

- [Installation](Installation)
- [Configuration](Configuration)
- [Importing](Importing)
- [Creating a theme](Creating-a-theme)
