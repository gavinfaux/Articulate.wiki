The easiest way to create a current Articulate theme is to start from a built-in theme and copy it to a new name.

For Articulate 6, this is better than treating the built-in theme folders as your final customisation location.

## Recommended workflow

1. Choose a built-in theme that is close to the feature set you need.
2. Copy the theme to a new name.
3. Edit the copied views in `Views/ArticulateThemes/{Theme}/Views/`.
4. Edit the copied assets in `wwwroot/App_Plugins/Articulate/Themes/{Theme}/assets/`.

<img src="Images/theme-copy.png" alt="Articulate theme copy workflow in the backoffice" width="800" />

Important:

- copied themes cannot use a built-in theme name as the destination
- copied themes are the primary customisation path in current Articulate docs
- manual folder copying is no longer the best default guidance
- copied themes do not include a production asset build pipeline by default, so plan your own asset build if you need one
- legacy themes with `.cshtml` files directly under `Views/ArticulateThemes/{Theme}/` still resolve, but that is now a compatibility path rather than the preferred structure

## Working with models

The core model surface still matters when building Razor themes.

### `IMasterModel`

Main shared model contract for Articulate pages. It includes properties such as:

- current theme
- root blog node
- archive node
- blog title and description
- blog logo and banner
- Disqus short name

### Common model types

- `PostModel`
- `ListModel`
- `TagListModel`
- author-related models such as `AuthorModel` and `AuthorListModel`

## Current theme migration guidance

Articulate 6 moved a lot of theme usage away from older `Html` and `Url` helper calls and toward model extension methods.

### Helper migration examples

| Older pattern | Current Articulate 6 pattern |
| --- | --- |
| `@Html.AuthorCitation(Model)` | `@Model.AuthorCitation()` |
| `@Html.RenderOpenSearch(Model)` | `@Model.RenderOpenSearch()` |
| `@Html.RssFeed(Model)` | `@Model.RssFeed()` |
| `@Html.MetaTags(Model)` | `@Model.MetaTags()` |
| `@Html.GoogleAnalyticsTracking(Model)` | `@Model.GoogleAnalyticsTracking()` |
| `@Html.TagCloud(...)` | `@Model.Tags.TagCloud(...)` |
| `@Html.ThemedPartialAsync("Name")` | `@await Html.PartialAsync("Name")` |
| `@Url.ArticulateSearchUrl(Model)` | `@Model.ArticulateSearchUrl()` |
| `@Url.ArticulateRssUrl(Model)` | `@Model.ArticulateRssUrl()` |

## Partials

Prefer the normal async Razor partial pattern:

```csharp
@await Html.PartialAsync("CommentsDisqus", Model)
```

This replaces the older wiki guidance that recommended `Html.ThemedPartial(...)` as the standard partial rendering approach.

## Still useful helpers

Articulate 6 moved theme code toward model extension methods, but a few helper-style capabilities are still useful to know when building or upgrading a theme:

- `@Model.AdvertiseWeblogApi()` to advertise the MetaWeblog endpoint in page markup
- `@Model.ArticulateRootUrl()` for a reliable blog-home link
- `@Model.ArticulateCategoriesUrl()` and `@Model.ArticulateTagsUrl()` for category and tag index links
- `@Model.ArticulateTagUrl(tag)` and `@Model.ArticulateCategoryUrl(category)` for post metadata links
- `@tagModel.ArticulateTagRssUrl()` for tag RSS links on tag-focused pages
- `@Model.ListTags(...)` and `@Model.ListCategories(...)` for rendering linked post metadata without rebuilding the logic yourself

You can see current examples of these patterns in the built-in themes, especially VAPOR and Material.

## View expectations

Most themes centre on:

- `Master.cshtml`
- `List.cshtml`
- `Post.cshtml`
- `Author.cshtml`

Optional views include:

- `Tags.cshtml`
- `Authors.cshtml`

### `Authors.cshtml`

This matters more in Articulate 6 than the old wiki suggested.

If your theme should render an `/authors/` listing page instead of redirecting, provide `Authors.cshtml`. Otherwise you should expect redirect behaviour or explicitly configure for that outcome.

## `ListModel` change

When upgrading older themes, note that `ListModel` now requires an explicit list-items collection. The older fallback behaviour that discovered posts through Umbraco services is no longer available in Articulate 6.

## Suggested customisation order

For most projects, start here:

1. `Master.cshtml`
2. `Post.cshtml`
3. navigation/search partials
4. comments partial
5. tags or author listing views if your site needs them

## Related pages

- [Themes](Themes)
- [Installed themes](Installed-Themes)
- [Theme file structure](Theme-File-Structure)
- [Migration from v5 to v6](Migration-from-v5-to-v6)
