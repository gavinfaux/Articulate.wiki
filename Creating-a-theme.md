The easiest way to create a theme is to choose an existing theme with the feature set that you require and copy/paste its folder. Then to name your theme, just name the copied folder with the theme name of your choice.

A reusable theme can also be packaged as a Razor Class Library — see [Package themes](#package-themes) below.

## Working with models

All of Articulate theme parts are strongly typed. The underlying model that controls all of the main views is:

`Articulate.Models.IMasterModel`

which inherits from `IPublishedContent` so you still get all of those features as well.

There are quite a few Articulate helper methods that rely on `Articulate.Models.IMasterModel` so it's very easy to just pass the current model for pages into these helper methods.

Here are the models for each main view, each of which implements `Articulate.Models.IMasterModel` and also inherits from `IPublishedContent`

* Post.cshtml = `Articulate.Models.PostModel`
* List.cshtml = `Articulate.Models.ListModel`
* Author.cshtml = `Articulate.Models.AuthorModel`
* Tags.cshtml = `Articulate.Models.TagListModel`
* Authors.cshtml = `Articulate.Models.AuthorDirectoryModel`

### IMasterModel

These are the properties of IMasterModel:

    string Theme { get; }
    IPublishedContent RootBlogNode { get; }
    IPublishedContent BlogArchiveNode { get; }
    IPublishedContent BlogAuthorsNode { get; }
    string Name { get; }
    string BlogTitle { get; }
    string BlogDescription { get; }
    string BlogLogo { get; }
    string? BlogLogoCss { get; }
    string BlogBanner { get; }
    string? BlogBannerCss { get; }
    int PageSize { get; }
    string DisqusShortName { get; }
    bool IsDisqusEnabled { get; }
    bool IsCommentsEnabled { get; }
    ArticulateConstants.Comments.Provider CommentsProvider { get; }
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
    string CustomRssFeed { get; }
    string PageTitle { get; }
    string PageDescription { get; }
    string PageTags { get; }

The `CommentsProvider` enum selects the active comment engine — `None`, `Disqus`, or `Giscus`. See [Comments](Comments) for how it is resolved.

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

The `CommentsDisqus.cshtml` partial name is kept for backward compatibility, but the partial is now polymorphic — it dispatches Disqus or Giscus based on `Model.CommentsProvider`. Custom themes that override this partial can branch on the same enum.

For Giscus colours, add `assets/giscus.css` to your theme. Leave `DataTheme` empty and Articulate will serve the active theme's file through `/articulate/giscus-theme/{theme}`. Set `DataTheme` only when you want to force a built-in Giscus theme or a separately hosted absolute CSS URL.

## Helper methods

Articulate comes bundled with all sorts of handy helper methods. Most are now exposed as model extension methods (async where appropriate) rather than `HtmlHelper` extensions.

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

These methods can be used to generate URLs for use in your views:

	string ThemedAsset(this IMasterModel model, string relativeAssetPath)
	string ArticulateRssUrl(this IMasterModel model)
	string ArticulateTagRssUrl(this PostsByTagModel model)
	string ArticulateSearchUrl(this IMasterModel model)
	string ArticulateRootUrl(this IMasterModel model)
	string ArticulateCategoriesUrl(this IMasterModel model)
	string ArticulateTagsUrl(this IMasterModel model)
	string ArticulateTagUrl(this IMasterModel model, string tag)
	string ArticulateCategoryUrl(this IMasterModel model, string category)

Older themes may still call the legacy `Html.ThemedPartial(...)` and `Url.ThemedAsset(...)` helpers — these are still resolved for compatibility, but new themes should prefer the model extension methods above.

## Package themes

A Razor Class Library can supply a reusable theme by registering `IArticulateThemeDescriptorProvider`. The returned theme key must match the theme folder name and the value stored by the theme picker.

Keep the key stable and distinctive — existing blogs store it, built-in names are reserved, and duplicate package keys are ignored.

For a working Razor Class Library theme example, see the sample theme in the Articulate repository.
