# Theme file structure

Built-in themes are shipped with Articulate. When you customize a theme, copy it into your site instead of editing the package-owned files directly.

Copied themes live under your site's view and public asset folders:

* Copied theme views: the site's Articulate theme views folder, with one folder per theme.
* Copied theme static assets: the site's public Articulate theme assets folder, with one folder per theme.

Older themes that put views directly under the theme root still resolve for compatibility, but the nested views folder is preferred for new themes.

Themes using the legacy `Master.cshtml` layout convention remain supported. The
`_Layout.cshtml` and `_ViewStart.cshtml` pattern is an optional modernization.

Use either the preferred nested structure or the legacy flat structure. Files
outside these supported locations are not included in Articulate's automatic
theme view lookup.

## Standard views

Common views in the `Views/` folder include:

* `List.cshtml` — used to list paged blog posts (root node, category/tag listings, search results).
* `Post.cshtml` — single blog post view.
* `Author.cshtml` — single author archive view.
* `Tags.cshtml` — optional view listing all posts by categories or tags.
* `Authors.cshtml` — optional authors directory view.
* `_Layout.cshtml`, `_ViewStart.cshtml` — normal Razor layout / startup files.
* `Partials/` — theme-owned partial views for navigation, paging, tags, search, or comments (e.g. `CommentsDisqus.cshtml`).

Some themes omit views for features they don't support — for example the Mini theme does not implement `Tags.cshtml` or `Authors.cshtml`.

## Theme assets

Put CSS, JavaScript, images, and Giscus theme CSS under the theme's public assets folder.

If your theme supports Giscus comments, add `assets/giscus.css` to customize the comment iframe palette. Leave `DataTheme` empty in appsettings and Articulate will serve that file through the built-in Giscus theme endpoint; if the file is absent, Giscus uses `preferred_color_scheme`.

The easiest way to create a theme is to start from an existing theme that already has the features you need and copy its folder. Then rename the copied folder to your theme name of choice.
