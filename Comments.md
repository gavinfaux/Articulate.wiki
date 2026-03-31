# Comments

Articulate does not implement its own first-party comment system. Instead, it provides theme integration points so you can plug in a comment platform.

## Current built-in support

Articulate's built-in themes currently ship with **Disqus** partials out of the box.

The built-in themes validate and use the blog root's `DisqusShortName` value. When that setting is missing or invalid, the current themes render guidance instead of trying to initialize Disqus.

## Enabling Disqus

To enable Disqus for a blog:

1. Configure your Disqus site and obtain the short name.
2. Set `DisqusShortName` on the Articulate blog root node.
3. Use a theme that includes the built-in `CommentsDisqus` partial, or render that partial from your custom theme.

Current built-in themes include Disqus partials such as:

- `Views/Partials/CommentsDisqus.cshtml`

## Custom comment integrations

If you do not want to use Disqus, the current recommendation is to treat comment integration as a **theme customisation task**.

That means:

- update your theme's post view
- replace or remove the Disqus partial
- render your own provider-specific embed code

This is different from older wiki guidance that treated multiple third-party comment engines as built-in, interchangeable options.

## Removed historical guidance

The old wiki referenced:

- Google+
- Facebook as a built-in documented swap-in option

That guidance is now obsolete for current Articulate docs and should not be treated as supported out-of-the-box behaviour in Articulate 6.

## Importing Disqus comments during BlogML migration

Articulate still supports exporting Disqus-compatible XML during BlogML import workflows.

In the import dashboard you can choose:

- `Export Disqus Xml`

When selected, Articulate can generate a Disqus import file after the BlogML import completes. This is useful when moving content into Articulate but keeping comments in Disqus.

See [Importing](Importing) for the current workflow.
