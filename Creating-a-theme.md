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

## Package themes

If you want to ship a reusable theme as a NuGet package, create a Razor Class Library (RCL) package and register `IArticulateThemeDescriptorProvider` from that package.

A package theme key is the stable value saved by the theme picker. Use the same key for:

- the value selected in the Articulate theme picker
- the package theme folder name
- the theme path Articulate resolves at runtime

Keep the key short and stable. Built-in theme names are reserved, and duplicate package keys are ignored. For public packages, prefer a distinctive key such as `AcmeEditorial` rather than a generic key such as `Editorial`.

Package theme folders should follow the same Articulate theme path:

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

The package key returned by `GetThemeKeys()` must match `MyTheme` in the folder path above.

Example:

```csharp
using Articulate.Services;
using Umbraco.Cms.Core.Composing;
using Umbraco.Cms.Core.DependencyInjection;

public sealed class MyThemeDescriptorProvider : IArticulateThemeDescriptorProvider
{
    public IEnumerable<string> GetThemeKeys()
    {
        yield return "MyTheme";
    }
}

public sealed class MyThemeComposer : IComposer
{
    public void Compose(IUmbracoBuilder builder)
    {
        builder.Services.AddSingleton<IArticulateThemeDescriptorProvider, MyThemeDescriptorProvider>();
    }
}
```

### Sample reference theme

The Articulate repository includes a `Sample` theme (`src/Articulate.Theme.Sample`) which showcases how to build a complete, modern Articulate theme using a Razor Class Library (RCL). Although it is purely a developer reference and is not bundled into the main Articulate release by default, you can explore its source code to see live examples of:

- `IArticulateThemeDescriptorProvider` registration.
- Implementing an optional `/authors/` physical listing view (`Authors.cshtml`).
- Integrating responsive layouts, CSS styling, and custom Javascript cleanly within an RCL's `wwwroot/` folder.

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
- author-related models such as `AuthorModel`, `AuthorDirectoryModel`, and `AuthorDirectoryItemModel`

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

For URL-bearing background images, assign a CSS custom property with `ToCssBackgroundImageVariableValue(...)` and consume it from the theme stylesheet. Legacy helpers such as `BlogLogoCss` and `BlogBannerCss` are compatibility shims and should not be used in new theme code.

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

Articulate controllers render these theme views directly:

- `List.cshtml`
- `Post.cshtml`
- `Author.cshtml`

Optional controller-rendered views:

- `Tags.cshtml`
- `Authors.cshtml`

`Master.cshtml` is a legacy theme convention used by some older/built-in themes. New themes can use normal Razor layout files such as `_Layout.cshtml` and `_ViewStart.cshtml`; Articulate controllers do not call `Master.cshtml` directly.

Theme-owned partials are optional. Add only the ones your theme needs, for example:

- `CommentsDisqus.cshtml`
- `Menu.cshtml`
- `Pager.cshtml`
- `PostTags.cshtml`
- `SearchBox.cshtml`

### `Authors.cshtml`

This matters more in Articulate 6 than the old wiki suggested.

If your theme should render an `/authors/` listing page instead of redirecting to the blog root, provide `Authors.cshtml`.

## `ListModel` change

When upgrading older themes, note that `ListModel` now requires an explicit list-items collection. The older fallback behaviour that discovered posts through Umbraco services is no longer available in Articulate 6.

## Suggested customisation order

For most projects, start here:

1. `List.cshtml`
2. `Post.cshtml`
3. `Author.cshtml`
4. `_Layout.cshtml` and `_ViewStart.cshtml` if your theme uses standard Razor layouts
5. navigation/search/comments partials as needed
6. `Tags.cshtml` or `Authors.cshtml` if your site needs those pages

## Related pages

- [Themes](Themes)
- [Installed themes](Installed-Themes)
- [Theme file structure](Theme-File-Structure)
- [Migration from v5 to v6](Migration-from-v5-to-v6)
