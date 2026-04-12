# Theme File Structure

Articulate 6 uses a different theme layout from the older one-folder guidance used by earlier wiki pages.

## Current v6+ theme structure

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

Articulate 6 also still probes a legacy compatibility layout for user themes that kept views at the theme root:

```text
/Views/ArticulateThemes/{Theme}/
```

That flat-root compatibility path is helpful when upgrading older custom themes, but it is not the preferred new structure.

## Bypassing the Articulate theme engine

Advanced theme developers can bypass Articulate's theme-specific Razor probing entirely and fall back to standard ASP.NET Core MVC / Umbraco view resolution.

To do that, clear the Articulate root node's `Theme` property so it is completely empty.

When the `Theme` property is empty:

- Articulate does not inject its custom theme directories into the Razor view engine.
- Standard MVC / Umbraco view lookup applies, for example `~/Views/ArticulateRichText.cshtml` or `~/Views/ArticulateMarkdown.cshtml`.
- Articulate logs that the theme engine is being bypassed.
- You are responsible for making sure the required views exist in the normal application view locations.

This is an advanced fallback path. For most projects, the recommended approach is still to copy a built-in theme and customize the copied views and assets or refer to the Sample theme.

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

`Master.cshtml` is a legacy theme convention used by some older/built-in themes. New themes can use normal Razor layout files instead. Articulate controllers do not call `Master.cshtml` directly.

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

Articulate 6 still probes the legacy flat user-theme view layout:

```text
Views/
  ArticulateThemes/
    MyTheme/
      Master.cshtml
      Post.cshtml
      List.cshtml
      Author.cshtml
      Partials/
```

That helps older custom themes keep working during migration, but it is not the preferred new structure.

## Important differences from older docs

- copied themes no longer live as a single folder under `~/App_Plugins/Articulate/Themes`
- views and assets are split across different roots
- `web.config` is not part of the standard modern theme structure documented here

## Theme copy output

When Articulate copies a built-in theme, it also creates a README in the copied theme folder explaining:

- where the copied views were placed
- where the assets were placed
- which files are the best starting points for customisation

Typical copied-theme output looks like this:

```text
Views/
  ArticulateThemes/
    MyTheme/
      README.md
      Views/
        _Layout.cshtml
        _ViewStart.cshtml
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
