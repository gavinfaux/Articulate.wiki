# Themes

Articulate 6 keeps the built-in themes, but the theme story is more structured than older wiki pages suggest.

Use these pages together:

## [Installed themes](Installed-Themes)

Overview of the built-in themes that ship with Articulate and the feature-level caveats that still matter in current versions.

## [Theme file structure](Theme-File-Structure)

Current v6+ layout for built-in themes, copied themes, views, partials, and static assets.

## [Creating a theme](Creating-a-theme)

Model types, helper migration guidance, copied-theme workflow, and the current partial/view patterns for Articulate 6.

## Current guidance

For Articulate 6, prefer this workflow:

1. Start from a built-in theme.
2. Copy it to a new theme name.
3. Customize the copied views and assets.

<img src="Images/blog-theme.png" alt="Articulate theme overview and current built-in theme presentation" width="800" />

Important current notes:

- built-in themes can be copied
- copied themes cannot use a built-in theme name as the destination
- copied theme views and assets live in different roots
- reusable RCL/NuGet theme packages can register theme keys with `IArticulateThemeDescriptorProvider`
- some features depend on whether the theme includes the required views, such as `Tags.cshtml` or `Authors.cshtml`

If you are upgrading a custom theme from Articulate 5, also review [Migration from v5 to v6](Migration-from-v5-to-v6).
