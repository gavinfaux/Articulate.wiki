# Migration from v5 to v6

This page summarizes the user-facing changes that matter when moving from
Articulate 5 on Umbraco 13 to Articulate 6.0 or 6.1.

For the concise upgrade checklist, see the last section.

## Supported platform matrix

| Articulate | Umbraco           | Runtime              |
|------------|-------------------|----------------------|
| `5.x`      | Umbraco 13 LTS    | legacy / maintenance |
| `6.0.x`    | Umbraco `16.5.1+` | .NET 9               |
| `6.0.x`    | Umbraco `17.4.0+` | .NET 10              |
| `6.1.x`    | Umbraco `17.4.0+` | .NET 10              |

Articulate 6 does not support Umbraco 15 or earlier.

## Big changes in v6

### Package layout

Articulate 6 ships as the main `Articulate` package with the backoffice extension and static assets included.

### Theme structure

Theme customization is no longer best described as one package plugin folder.

Current reality:

- copied/custom theme views should live in the site's Articulate theme views folder
- copied/custom theme assets should live in the matching public Articulate theme assets folder
- older themes with views directly under the theme root still resolve as a legacy compatibility path

### Theme layout migration

Older Articulate themes (and the current built-in themes) use a `Master.cshtml` layout convention: every page view sets `Layout = "Master.cshtml"` explicitly, and there is no `_ViewStart.cshtml`.

New and copied themes should move to the standard ASP.NET Core Razor layout pattern:

- add `_ViewStart.cshtml` containing `Layout = "_Layout.cshtml";`
- rename/replace `Master.cshtml` with `_Layout.cshtml`
- remove the per-page `Layout = "Master.cshtml"` lines (Razor applies `_Layout.cshtml` automatically via `_ViewStart.cshtml`)

The bundled **Sample** RCL theme demonstrates the recommended setup. Articulate controllers never call either layout file directly — they render the page view and let Razor resolve the layout.

### Theme copying

Built-in themes can still be copied, but the destination name cannot be the same as a built-in theme name.

### Authors directory

In older Articulate versions, `redirectArchive` also redirected the `/authors/` path. In Articulate 6, `redirectArchive` only controls archive/list duplicate pages. If the active theme provides `Authors.cshtml`, `/authors/` renders the authors directory; otherwise `/authors/` redirects to the blog root.

### Rich text editor migration

Articulate keeps the `Umbraco.RichText` schema stable and only migrates the
`EditorUiAlias` to `Umb.PropertyEditorUi.Tiptap` when TinyMCE is not available
at startup.

That means the new content-block/RTE work stays compatible with the existing
`ArticulateRichText` content type, while the UI only moves to TipTap when the
TinyMCE package is absent.

If you want to keep TinyMCE compatibility, install the
[TinyMCE.Umbraco](https://github.com/ProWorksCorporation/TinyMCE-Umbraco)
package before starting your site. When TinyMCE is registered, Articulate skips
the UI migration and keeps that installation's TinyMCE configuration in place. Once
Umbraco records the migration step as complete it will not re-run, so the
package needs to be present before the first upgrade run.

Articulate also normalizes rich-text values for excerpts, BlogML export,
MetaWeblog reads, Disqus export, and search snippets so raw JSON stays out of
public output. Where the content is published, Articulate asks Umbraco to
render the rich-text property first, so configured blocks and theme partials
come through the normal pipeline instead of a hand-rolled parser.

### BlogML and rich text

BlogML is a portability format, so Articulate does not round-trip the full
Tiptap document model through it. Exports keep the public HTML that Umbraco
would render, including configured rich-text blocks where the published
pipeline can resolve them. When importing BlogML, Articulate writes sanitized
HTML back into `richText` and does not attempt to reconstruct content blocks
or editor JSON.

That means:

- BlogML export is rendered HTML, not Tiptap JSON.
- BlogML import is HTML/text content, not structured block data.
- Tiptap blocks stay in Umbraco editor storage, not in BlogML transport.

### Search and snippet output

Search result snippets and list-view excerpts follow the same pattern: normalize
the saved value first, then derive the public snippet from markup. Raw JSON is
editor storage, not user-facing content.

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
