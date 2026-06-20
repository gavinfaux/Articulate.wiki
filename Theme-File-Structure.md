# Theme File Structure

Articulate 6.1 and 7 use a different theme layout from the older one-folder
guidance used by earlier wiki pages.

## Current theme structure

There are two different theme roots to know about:

- Razor views
- static assets
- optional RCL/NuGet package themes

## Built-in themes

Built-in theme Razor views are embedded and resolved from paths like:

```text
/App_Plugins/Articulate/Themes/{Theme}/Views/
```

Built-in theme assets are served from:

```text
/wwwroot/App_Plugins/Articulate/Themes/{Theme}/assets/
```

## Copied or custom user themes

Preferred view layout for copied or custom themes:

```text
/Views/ArticulateThemes/{Theme}/Views/
```

Copied theme assets live under:

```text
/wwwroot/App_Plugins/Articulate/Themes/{Theme}/assets/
```

Articulate also still probes a legacy compatibility layout for user themes that kept views at the theme root:

```text
/Views/ArticulateThemes/{Theme}/
```

That flat-root compatibility path is helpful when upgrading older custom themes, but it is not the preferred new structure.

## RCL package themes

Reusable theme packages can contribute themes from a Razor Class Library. The package registers `IArticulateThemeDescriptorProvider` and returns one or more theme keys. (The `Articulate.Theme.Sample` project in the repository is a live developer reference for this exact structure).

The theme key must match the package folder name and the value saved by the theme picker:

```text
App_Plugins/
  Articulate/
    Themes/
      MyTheme/
        Views/
          _Layout.cshtml
          _ViewStart.cshtml
          List.cshtml
          Post.cshtml
          Author.cshtml
          Authors.cshtml
          Partials/

wwwroot/
  App_Plugins/
    Articulate/
      Themes/
        MyTheme/
          assets/
            css/
            js/
```

Built-in theme keys are reserved. Duplicate package theme keys are ignored.

## Controller-rendered view names

Articulate controllers render these theme views directly:

- `List.cshtml`
- `Post.cshtml`
- `Author.cshtml`

Optional controller-rendered views:

- `Tags.cshtml`
- `Authors.cshtml`

Special non-theme view:

- `MarkdownEditor.cshtml`, resolved from the MarkdownEditor view root

Theme-owned files:

- `_Layout.cshtml`
- `_ViewStart.cshtml`
- `_ViewImports.cshtml`
- `Partials/...`

### Layouts: prefer `_Layout.cshtml`, not `Master.cshtml`

New and copied themes should use the standard ASP.NET Core Razor layout pattern:

- `_ViewStart.cshtml` sets `Layout = "_Layout.cshtml"` once for the whole theme.
- Each page view (`List.cshtml`, `Post.cshtml`, `Author.cshtml`, …) omits any `Layout` assignment and inherits it from `_ViewStart.cshtml`.
- `_Layout.cshtml` holds the shared `<html>` shell, header/footer, asset `<link>`/`<script>` tags, and `@RenderBody()`.

This is the pattern the bundled **Sample** RCL theme demonstrates.

`Master.cshtml` is a **legacy** convention: every page view sets `Layout = "Master.cshtml"` explicitly, and there is no `_ViewStart.cshtml`. The four built-in themes (`VAPOR`, `Material`, `Phantom`, `Mini`) still ship this layout because they originated as Ghost themes, but it is not recommended for new theme work. Articulate controllers never call `Master.cshtml` (or `_Layout.cshtml`) directly — they render the page view, and Razor resolves the layout through the normal `_ViewStart.cshtml` / `Layout` cascade.

When copying a built-in theme as the basis for a custom theme, the recommended migration is to replace its `Master.cshtml` + per-page `Layout = "Master.cshtml"` lines with a single `_Layout.cshtml` + `_ViewStart.cshtml` pair.

Optional partials seen in themes include `CommentsDisqus.cshtml`, `Menu.cshtml`, `Pager.cshtml`, `PostTags.cshtml`, and `SearchBox.cshtml`. Not every theme contains every optional partial.

## Before and after

### Before: older one-folder mental model

```text
App_Plugins/
  Articulate/
    Themes/
      MyTheme/
        Views/
          Post.cshtml
          List.cshtml
          Partials/
        assets/
          css/
          js/
          img/
```

### After: Articulate 6 recommended structure

```text
Views/
  ArticulateThemes/
    MyTheme/
      Views/
        _Layout.cshtml
        _ViewStart.cshtml
        List.cshtml
        Post.cshtml
        Author.cshtml
        Tags.cshtml
        Authors.cshtml
        Partials/
          CommentsDisqus.cshtml
          Menu.cshtml
          Pager.cshtml

wwwroot/
  App_Plugins/
    Articulate/
      Themes/
        MyTheme/
          assets/
            css/
            js/
            img/
```

### Backward compatibility

Articulate still probes the legacy flat user-theme view layout (views directly under the theme root, instead of under `Views/`):

```text
Views/
  ArticulateThemes/
    MyTheme/
      Post.cshtml
      List.cshtml
      Author.cshtml
      Partials/
```

That helps older custom themes keep working during migration, but it is not the preferred new structure. The flat layout resolves whichever layout file the theme uses (`_Layout.cshtml` via `_ViewStart.cshtml`, or the legacy `Master.cshtml`).

## Important differences from older docs

- copied themes no longer live as a single folder under `~/App_Plugins/Articulate/Themes`
- views and assets are split across different roots
- `web.config` is not part of the standard modern theme structure documented here

## Theme copy output

When Articulate copies a built-in theme, it also creates a README in the copied theme folder explaining:

- where the copied views were placed
- where the assets were placed
- which files are the best starting points for customisation

Typical copied-theme output (here, copying a built-in theme) looks like this:

```text
Views/
  ArticulateThemes/
    MyTheme/
      README.md
      Views/
        Master.cshtml
        Post.cshtml
        List.cshtml
        Author.cshtml
        Partials/

wwwroot/
  App_Plugins/
    Articulate/
      Themes/
        MyTheme/
          assets/
            css/
            js/
            img/
```

Because the built-in themes use the legacy `Master.cshtml` convention, a freshly copied theme inherits that convention: each page view sets `Layout = "Master.cshtml"`. To modernise, replace `Master.cshtml` with `_Layout.cshtml`, add a `_ViewStart.cshtml` that sets `Layout = "_Layout.cshtml"`, and remove the per-page `Layout` assignments. See [Creating a theme](Creating-a-theme) for the recommended layout pattern.
