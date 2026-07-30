The easiest way to create a theme is to start from an existing theme that already has the features you need and copy its folder. Rename the copied folder to your theme name.

A reusable theme can also be packaged as a Razor Class Library — see [Package themes](#package-themes) below.

## Working with models

All of Articulate theme parts are strongly typed. The main model for the views is:

`Articulate.Models.IMasterModel`

It inherits from `IPublishedContent`, so you still get the standard Umbraco helpers too.

Many Articulate helper methods rely on `Articulate.Models.IMasterModel`, so you can usually pass the current page model straight into them.

These are the models for the main views. Each implements `Articulate.Models.IMasterModel` and inherits from `IPublishedContent`:

* Post.cshtml = `Articulate.Models.PostModel`
* List.cshtml = `Articulate.Models.ListModel`
* Author.cshtml = `Articulate.Models.AuthorModel`
* Tags.cshtml = `Articulate.Models.TagListModel`
* Authors.cshtml = `Articulate.Models.AuthorDirectoryModel`

### IMasterModel

These are the properties on the `IMasterModel` interface (the type your views declare with `@model IMasterModel`):

    string Theme { get; }
    IPublishedContent RootBlogNode { get; }
    IPublishedContent BlogArchiveNode { get; }
    string Name { get; }
    string BlogTitle { get; }
    string BlogDescription { get; }
    string BlogLogo { get; }
    string? BlogLogoCss { get; }
    string BlogBanner { get; }
    string? BlogBannerCss { get; }
    int PageSize { get; }
    string CustomRssFeed { get; }
    string PageTitle { get; }
    string PageDescription { get; }
    string PageTags { get; }
    ArticulateCommentsOptions CommentsOptions { get; }

`CommentsOptions` exposes the bound `Articulate:Comments` appsettings section. Use it to read Giscus defaults when the per-blog override fields are empty.

### MasterModel concrete extensions

The concrete `MasterModel` (the actual instance passed to `List.cshtml`, `Post.cshtml`, etc.) adds the comment-provider members on top of `IMasterModel`. These are not on the interface, so a custom `@model IMasterModel` view cannot reference them directly — cast to `MasterModel` or use the `Model.CommentsProvider` accessor exposed through the helpers below:

    // Disqus
    string DisqusShortName { get; }
    bool IsDisqusEnabled { get; }

    // Comment gating
    bool IsCommentsEnabled { get; }
    ArticulateConstants.Comments.Provider CommentsProvider { get; }

    // Giscus
    string GiscusScriptSrc { get; }
    string GiscusRepo { get; }
    string GiscusRepoId { get; }
    string GiscusCategory { get; }
    string GiscusCategoryId { get; }
    string GiscusMapping { get; }
    string GiscusStrict { get; }
    string GiscusReactionsEnabled { get; }
    string GiscusEmitMetadata { get; }
    string GiscusInputPosition { get; }
    string GiscusTheme { get; }
    string GiscusLang { get; }
    string GiscusLoading { get; }
    bool IsGiscusEnabled { get; }

The `CommentsProvider` enum selects the active comment engine — `None`, `Disqus`, or `Giscus`. See [Comments](Comments) for how it is resolved.

`BlogAuthorsNode` is on `MasterModel` only. Cast to `MasterModel` to use it in `@model IMasterModel` views.

### PostModel

These are the properties of PostModel:

	IEnumerable<string> Tags {get;}
	IEnumerable<string> Categories {get;}
	bool EnableComments {get;}
	AuthorModel Author {get;}
	string Excerpt {get;}
	DateTime PublishedDate {get;}
	IHtmlString Body {get;}

### ListModel

These are the properties of ListModel:

	PagerModel Pages {get;}

### TagListModel

These are the properties of TagListModel:

	PostTagCollection Tags {get;}

## Working with partials

Themes generally use partial views quite a lot. When rendering a partial from a theme you can use the normal Razor helper; Articulate resolves it against the theme folder first:

	@await Html.PartialAsync("CommentsDisqus", Model)

The `CommentsDisqus.cshtml` partial name is kept for backward compatibility, but the partial dispatches Disqus or Giscus based on `Model.CommentsProvider`. Custom themes can branch on the same enum.

For Giscus colours, add `assets/giscus.css` to your theme. Leave `DataTheme` empty and Articulate will serve the active theme's file through `/articulate/giscus-theme/{theme}`. Set `DataTheme` only when you want to force a built-in Giscus theme or a separately hosted absolute CSS URL.

## Helper methods

Articulate includes helper methods for assets, partials, RSS, and tags. Most are exposed as model extension methods (async where appropriate) rather than `HtmlHelper` extensions.

### Model extension methods (assets, partials, tags)

	// Asset loading on the current model
	IMasterModel RequiresThemedCss(this IMasterModel model, string filePath)
	IMasterModel RequiresThemedJs(this IMasterModel model, string filePath)
	IMasterModel RequiresThemedCssFolder(this IMasterModel model)
	IMasterModel RequiresThemedJsFolder(this IMasterModel model)

	// RSS / Weblog discovery
	IHtmlString RssFeed(this IMasterModel model)
	IHtmlString AdvertiseWeblogApi(this IMasterModel model)
	IHtmlString GoogleAnalyticsTracking(this IMasterModel model)

	// Tags / categories
	HelperResult ListTags(this PostModel model, Func<string, HelperResult> tagLink, string delimiter = ", ")
	HelperResult ListCategories(this PostModel model, Func<string, HelperResult> tagLink, string delimiter = ", ")

### URL helpers

These methods generate URLs for use in your views. The list is illustrative — see `PublishedContentExtensions.cs` for the full set:

	string ThemedAsset(this IMasterModel model, string relativeAssetPath)
	string ArticulateRssUrl(this IMasterModel model)
	string ArticulateTagRssUrl(this PostsByTagModel model)
	string ArticulateSearchUrl(this IMasterModel model)
	string ArticulateRootUrl(this IMasterModel model)
	string ArticulateCategoriesUrl(this IMasterModel model)
	string ArticulateTagsUrl(this IMasterModel model)
	string ArticulateTagUrl(this IMasterModel model, string tag)
	string ArticulateCategoryUrl(this IMasterModel model, string category)
	string ArticulateAuthorsUrl(this IMasterModel model)
	string ArticulateCreateBlogEntryUrl(this IMasterModel model)

### Route predicates

Helpers that test whether the active lane has a given optional route configured (empty `categoriesUrlName`, `tagsUrlName`, or `searchUrlName` disable that route):

	bool HasCategoriesRoute(this IMasterModel model)
	bool HasTagsRoute(this IMasterModel model)
	bool HasSearchRoute(this IMasterModel model)
	bool IsSearchRoute(this IPublishedContent content)

Older themes may still call the legacy `Html.ThemedPartial(...)` and `Url.ThemedAsset(...)` helpers — these are still resolved for compatibility, but new themes should prefer the model extension methods above.

## Package themes

A Razor Class Library can supply a reusable theme by registering `IArticulateThemeDescriptorProvider`. The returned theme key must match the theme folder name and the value stored by the theme picker.

Keep the key stable and distinctive — existing blogs store it, built-in names are reserved, and duplicate package keys are ignored.

For a working Razor Class Library theme example, see the sample theme in the Articulate repository.
