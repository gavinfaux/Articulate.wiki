# Theme file structure

In v6, built‑in themes are shipped with the package. For customisation, copy a theme to your site so you can edit it safely.

- Built‑in themes: provided by the package (read‑only for most users).
- User themes: copy a theme to `~/Views/ArticulateThemes/<ThemeName>` and edit your copy.

## User theme layout (recommended)

```text
~/Views/ArticulateThemes/<ThemeName>/
  Views/
    Master.cshtml
    List.cshtml
    Post.cshtml
    Tags.cshtml
    Partials/
      ExamplePartialView.cshtml
```

Optionally keep images/CSS/JS alongside your views in a simple `Assets/` folder if you need custom styling. Keep paths consistent inside your views.

## Standard views

There are four standard views under `Views/`:

1. Master.cshtml
   - The master layout for the theme.
1. List.cshtml
   - Paged blog post list (root, tag/category lists, search results).
1. Post.cshtml
   - Single post view.
1. Tags.cshtml
   - Lists posts by categories or tags.

Some themes may omit views they do not support (for example, the Mini theme may omit the Tags view).
