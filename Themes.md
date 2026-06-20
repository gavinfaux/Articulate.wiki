# Themes

Built-in themes still ship. They use the legacy `Master.cshtml` layout; new and copied themes should use the standard `_Layout.cshtml` + `_ViewStart.cshtml` pattern — see [Creating a theme](Creating-a-theme).

Use these pages together:

## [Installed themes](Installed-Themes)

Overview of the built-in themes that ship with Articulate and the feature-level caveats that still matter in current versions.

## [Theme file structure](Theme-File-Structure)

Current layout for built-in themes, copied themes, views, partials, and static
assets.

## [Creating a theme](Creating-a-theme)

Model types, helper migration guidance, copied-theme workflow, and current
partial/view patterns.

## Current guidance

For Articulate 6.1 and 7, prefer this workflow:

1. Start from a built-in theme.
2. Copy it to a new theme name.
3. Customize the copied views and assets.

![Articulate theme overview and current built-in theme presentation](Images/blog-theme.png)

Important current notes:

- built-in themes can be copied
- copied themes cannot use a built-in theme name as the destination
- copied theme views and assets live in different roots
- reusable RCL/NuGet theme packages can register theme keys with `IArticulateThemeDescriptorProvider`
- some features depend on whether the theme includes the required views, such as `Tags.cshtml` or `Authors.cshtml`
- built-in themes use the legacy `Master.cshtml` layout convention; new and copied themes should use the standard `_Layout.cshtml` + `_ViewStart.cshtml` Razor pattern (see [Creating a theme](Creating-a-theme))

If you are upgrading a custom theme from Articulate 5, also review [Migration from v5 to v6](Migration-from-v5-to-v6).
