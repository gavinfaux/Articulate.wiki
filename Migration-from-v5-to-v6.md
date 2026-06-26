# Migration from v5 to v6

This page summarizes the user-facing changes that matter when moving from
Articulate 5 on Umbraco 13 to Articulate 6.0 or 6.1.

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

### Configuration

Configuration moves into `appsettings.json`.

If your older setup used:

- `ApplicationEventHandler`
- `ArticulateOptions.Setup(...)`

rewrite that guidance for Articulate 6.

### Theme structure

Theme customisation is no longer best described as a single folder under `~/App_Plugins/Articulate/Themes`.

Current reality:

- copied/custom theme views should live under `Views/ArticulateThemes/{Theme}/Views/`
- copied/custom theme assets live under `wwwroot/App_Plugins/Articulate/Themes/{Theme}/assets/`
- older themes with views directly under `Views/ArticulateThemes/{Theme}/` still resolve as a legacy compatibility path

### Theme helper migration

Move from old `Html` and `Url` helper usage toward model extension methods.

Also replace old themed partial guidance with:

```csharp
@await Html.PartialAsync("PartialName", Model)
```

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

### Markdown editor

The standalone markdown editor now requires OpenIddict client configuration and uses auth code flow with PKCE.

### Rich text editor migration

Articulate migrates the built-in `Articulate Rich Text` data type to `TipTap`
during package upgrade, but only if the TinyMCE editor UI is not registered at
startup.

If you need to preserve TinyMCE compatibility, install the [TinyMCE.Umbraco](https://github.com/ProWorksCorporation/TinyMCE-Umbraco) package before starting your site. When TinyMCE is registered, Articulate detects it and skips the migration automatically. Once Umbraco records the migration step as complete it will not re-run, so the package must be present before the first upgrade run.

### Media and imports

BlogML migration remains a practical path, but remember:

- media in `media/articulate` is not auto-migrated
- `postImage` can often be mapped during import
- other inline images may still need manual migration

## Quick upgrade checklist

1. Upgrade the Umbraco platform to a supported Articulate 6 target.
2. Install the current `Articulate` package.
3. Move Articulate configuration into `appsettings.json`.
4. Set `UmbracoApplicationUrl`.
5. Configure markdown editor auth if you use `/a-new/`.
6. Review custom themes for path, helper, and layout changes. If a theme still uses the legacy `Master.cshtml` convention, migrate it to `_Layout.cshtml` + `_ViewStart.cshtml`.
7. If you need to keep TinyMCE compatibility, install [TinyMCE.Umbraco](https://github.com/ProWorksCorporation/TinyMCE-Umbraco) before starting. Articulate skips the TipTap migration automatically when TinyMCE is registered.
8. Decide whether to upgrade in place or use BlogML export/import.
9. Plan a separate migration for `media/articulate` and any inline images not handled by BlogML import.

## Related pages

- [Installation](Installation)
- [Configuration](Configuration)
- [Importing](Importing)
- [Creating a theme](Creating-a-theme)
