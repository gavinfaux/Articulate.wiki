# Installed Themes

Articulate ships with four built-in themes:

- `VAPOR`
- `Material`
- `Phantom`
- `Mini`

> **Note:** Looking for an example of a Razor Class Library (RCL) theme? The Articulate repository includes a developer-focused `Sample` reference theme. See [Creating a theme](Creating-a-theme) for more details.

All four provide a good starting point for copied/custom themes, but they do not all expose the same view set or feature surface.

## Current feature notes

- Built-in themes can be copied to create a user-customisable theme.
- Copied themes cannot use a built-in theme name as the destination.
- Some features depend on whether the theme provides the relevant views.
- No built-in theme currently ships with `Authors.cshtml`. If you want `/authors/` to render a listing page instead of redirecting to the blog root, add that view to your copied or custom theme.

## Feature comparison

This table reflects the current built-in view and partial files in the checked-in codebase.

| Theme | `List.cshtml` | `Author.cshtml` | `Tags.cshtml` | `CommentsDisqus` partial | `SearchBox` partial | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| `VAPOR` | Yes | Yes | Yes | Yes | Yes | Default theme and the most complete starter option |
| `Material` | Yes | Yes | Yes | Yes | Yes | Strong starter for image-led blog layouts |
| `Phantom` | Yes | Yes | No | Yes | Yes | Leaner starter with fewer built-in extras |
| `Mini` | Yes | Yes | No | Yes | No | Minimal option with the smallest built-in view surface |

## VAPOR

Default theme and the safest starting point when you want broad feature coverage.

Historically this has been the “everything included” starter theme.

<img src="https://raw.githubusercontent.com/Shazwazza/Articulate/master/assets/theme-vapor.png" alt="VAPOR built-in theme preview" width="800" />

## Material

More visual and image-forward than VAPOR, with a richer card-based presentation.

Good choice when you want a built-in theme with more visual structure before customisation.

<img src="https://raw.githubusercontent.com/Shazwazza/Articulate/master/assets/theme-material.png" alt="Material built-in theme preview" width="800" />

## Phantom

Simpler and lighter than the top two starter themes. Good when you want a leaner base and are comfortable adding any missing views yourself.

<img src="https://raw.githubusercontent.com/Shazwazza/Articulate/master/assets/theme-phantom.png" alt="Phantom built-in theme preview" width="800" />

## Mini

The smallest built-in option. Useful when you want a minimal layout or a stripped-down starting point for customisation.

<img src="https://raw.githubusercontent.com/Shazwazza/Articulate/master/assets/theme-mini.png" alt="Mini built-in theme preview" width="800" />

## Recommendation

For most Articulate 6 custom theme work:

- start with `VAPOR` or `Material`
- copy the built-in theme
- add or restore missing views such as `Tags.cshtml` or `Authors.cshtml` only if your project needs them
