# Theme file structure

Built-in themes are Razor views and static assets shipped from the Articulate.Web Razor Class Library:

* Built-in Razor views: `src/Articulate.Web/App_Plugins/Articulate/Themes/{Theme}/Views/`
* Built-in static assets: `src/Articulate.Web/wwwroot/App_Plugins/Articulate/Themes/{Theme}/assets/`

Copied themes live under your site's `Views` and `wwwroot` folders:

* Copied theme views: `Views/ArticulateThemes/{Theme}/Views/`
* Copied theme static assets: `wwwroot/App_Plugins/Articulate/Themes/{Theme}/assets/`

Older themes that put views directly under `Views/ArticulateThemes/{Theme}/` still resolve for compatibility, but the nested `Views` folder is preferred for new themes.

If these conventions are not followed, Articulate's view helper methods will not find the theme files.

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
