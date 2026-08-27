# Creating a theme

The easiest way to create a theme is to start from an existing theme with the
features you need and copy its folder. Rename the copied folder to your theme
name.

A reusable theme can also be packaged as a Razor Class Library. See [Package
themes](#package-themes) below.

## Copy a theme from the back office

In the Umbraco back office, open **Settings → Articulate Dashboard → Theme
Options**. Select a built-in theme, enter a new name, and choose **Create Theme**.
Articulate copies the theme views and assets into the site and creates a README
with the next steps. It does not modify the built-in theme.

After copying, select the new theme on the Articulate blog root and publish it.
You need access to the Umbraco Settings section to use Theme Options. The new
theme name must not match a built-in theme or an existing user theme.

![Copying a built-in theme from Theme Options](Images/theme-copy.webp)

![Selecting the copied theme on the Articulate blog root](Images/blog-theme.webp)

## Theme files

Theme views and public assets use separate folders. See [Theme File
Structure](Theme-File-Structure) for the supported paths and a directory example.

A theme normally contains these views:

- `List.cshtml` — paged posts, category and tag listings, and search results.
- `Post.cshtml` — a single blog post.
- `Author.cshtml` — a single author archive.
- `Tags.cshtml` — an optional tags and categories view.
- `Authors.cshtml` — an optional authors directory.

Themes can use either `_Layout.cshtml` and `_ViewStart.cshtml`, or the legacy
`Master.cshtml` layout convention.

## View models

Articulate supplies a typed model for each main view:

| View | Model |
| --- | --- |
| `List.cshtml` | `Articulate.Models.ListModel` |
| `Post.cshtml` | `Articulate.Models.PostModel` |
| `Author.cshtml` | `Articulate.Models.AuthorModel` |
| `Tags.cshtml` | `Articulate.Models.TagListModel` |
| `Authors.cshtml` | `Articulate.Models.AuthorDirectoryModel` |

All these models inherit from `Articulate.Models.IMasterModel` and Umbraco's
`IPublishedContent`, so standard Umbraco helpers remain available. Common
properties include `Theme`, `RootBlogNode`, `BlogTitle`, `BlogDescription`,
`PageTitle`, and `PageDescription`.

The complete model and helper contracts live in the repository:

- [`IMasterModel.cs`](../blob/develop/src/Articulate/Models/IMasterModel.cs)
- [`MasterModel.cs`](../blob/develop/src/Articulate/Models/MasterModel.cs)
- [`PublishedContentExtensions.cs`](../blob/develop/src/Articulate/Models/PublishedContentExtensions.cs)

## Partials and comments

Themes can render partial views with the normal Razor helper. Articulate looks
for the partial in the active theme first:

```csharp
@await Html.PartialAsync("CommentsDisqus", Model)
```

`CommentsDisqus.cshtml` is the built-in partial name. It renders Disqus only
when post comments are enabled and the Articulate root has a valid
`disqusShortname`. Custom themes can use `IsCommentsEnabled` and
`IsDisqusEnabled` when selecting comment markup. See [Comments](Comments) for
configuration details.

## Package themes

A Razor Class Library can supply a reusable theme by registering
`IArticulateThemeDescriptorProvider`. The returned theme key identifies the
folder and the value stored by the theme picker.

Keep the key stable and distinctive because existing blogs store it. Built-in
theme names are reserved and duplicate package keys are ignored.

For a working Razor Class Library theme example, see the [sample theme README](../blob/develop/src/Articulate.Theme.Sample/README.md)
in the Articulate repository.
