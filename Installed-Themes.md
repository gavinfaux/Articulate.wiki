# Installed Themes

Articulate ships with four built-in themes:

- `VAPOR`
- `Material`
- `Phantom`
- `Mini`

> **Note:** Looking for an example of a Razor Class Library (RCL) theme, or of the modern `_Layout.cshtml` / `_ViewStart.cshtml` layout pattern? The Articulate repository includes a developer-focused `Sample` reference theme that demonstrates both. See [Creating a theme](Creating-a-theme) for more details.

All four provide a good starting point for copied/custom themes, but they do not all expose the same view set or feature surface. They also share a legacy heritage: each built-in theme uses the older `Master.cshtml` layout convention (every page view sets `Layout = "Master.cshtml"`) rather than the recommended `_Layout.cshtml` + `_ViewStart.cshtml` pattern. Treat that as a starting point to modernise when you copy a built-in theme, not a pattern to copy verbatim.

## Current feature notes

- Built-in themes can be copied to create a user-customisable theme.
- Copied themes cannot use a built-in theme name as the destination.
- Some features depend on whether the theme provides the relevant views.
- No built-in theme currently ships with `Authors.cshtml`. If you want `/authors/` to render a listing page instead of redirecting to the blog root, add that view to your copied or custom theme.

## Feature comparison

This table reflects the views and partials included with the current built-in
themes.

| Theme      | `List.cshtml` | `Author.cshtml` | `Tags.cshtml` | `CommentsDisqus` partial | `SearchBox` partial | Notes                                                  |
|------------|---------------|-----------------|---------------|--------------------------|---------------------|--------------------------------------------------------|
| `VAPOR`    | Yes           | Yes             | Yes           | Yes                      | Yes                 | Most complete built-in option                          |
| `Material` | Yes           | Yes             | Yes           | Yes                      | Yes                 | Default theme; strong starter for image-led blog layouts |
| `Phantom`  | Yes           | Yes             | No            | Yes                      | Yes                 | Leaner starter with fewer built-in extras              |
| `Mini`     | Yes           | Yes             | No            | Yes                      | No                  | Minimal option with the smallest built-in view surface |

## VAPOR

Widest feature coverage of the built-in themes. The safest starting point when you want the most out-of-the-box.

Historically this has been the “everything included” starter theme.

![VAPOR built-in theme preview](https://raw.githubusercontent.com/Shazwazza/Articulate/master/assets/theme-vapor.png)

## Material

More visual and image-forward than VAPOR, with a richer card-based presentation.

Good choice when you want a built-in theme with more visual structure before customisation.

![Material built-in theme preview](https://raw.githubusercontent.com/Shazwazza/Articulate/master/assets/theme-material.png)

## Phantom

Simpler and lighter than the top two starter themes. Good when you want a leaner base and are comfortable adding any missing views yourself.

![Phantom built-in theme preview](https://raw.githubusercontent.com/Shazwazza/Articulate/master/assets/theme-phantom.png)

## Mini

The smallest built-in option. Useful when you want a minimal layout or a stripped-down starting point for customisation.

![Mini built-in theme preview](https://raw.githubusercontent.com/Shazwazza/Articulate/master/assets/theme-mini.png)

## Recommendation

For most custom theme work:

- start with `VAPOR` or `Material`
- copy the built-in theme
- add or restore missing views such as `Tags.cshtml` or `Authors.cshtml` only if your project needs them
