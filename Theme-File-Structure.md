# Theme File Structure

Articulate 6 uses a different theme layout from the older one-folder guidance used by earlier wiki pages.

## Current v6+ theme structure

There are two different theme roots to know about:

- Razor views
- static assets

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

## Expected and observed view names

Common view names in the current codebase:

- `Master.cshtml`
- `List.cshtml`
- `Post.cshtml`
- `Author.cshtml`
- optional `Tags.cshtml`
- optional `Authors.cshtml`
- `Partials/...`

Not every built-in theme contains every optional view.

## Before and after

### Before: older one-folder mental model

```text
App_Plugins/
  Articulate/
    Themes/
      MyTheme/
        Views/
          Master.cshtml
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
        Master.cshtml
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
