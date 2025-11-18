# Comments

Articulate does not manage comments directly. You can integrate a comments provider via the theme.

## Disqus (recommended)

1. Register your site at [https://disqus.com](https://disqus.com) and get your Disqus shortname.
1. Enter the shortname on your Articulate blog node (where applicable), or keep the default Disqus partial in your theme.

In most themes you will see a section like:

```cshtml
@if (Model.EnableComments)
{
    @Html.ThemedPartial(Model, "CommentsDisqus")
}
```

## Facebook (custom)

There is no built-in Facebook comments option. If you prefer Facebook, customize your theme by replacing the partial name with `CommentsFacebook` and ensure your theme includes the required markup and scripts.

```cshtml
@if (Model.EnableComments)
{
    @Html.ThemedPartial(Model, "CommentsFacebook")
}
```

## Importing comments (Disqus)

When importing BlogML, the importer can export Disqus XML comments. After import, download the generated Disqus XML and import it in your Disqus account.
