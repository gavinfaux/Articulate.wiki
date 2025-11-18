# Upgrading from v5 to v6

This page highlights key differences when moving from Articulate 5 (Umbraco 13) to Articulate 6 (Umbraco 15/16/17). Keep it simple—follow links to the repo docs for details.

## What changed

1. Themes and assets are delivered via a Razor Class Library (RCL) with static web assets.
1. The front‑end Markdown editor route `/a-new` is current (no redirect).
1. Backoffice management UI consolidates tasks like BlogML import/export and theme copy/edit.

## What stays the same

1. Live Writer (MetaWeblog) remains supported.
1. Disqus remains the recommended comments provider.

## Migration tips

1. Install the v6 NuGet package in Umbraco 15/16/17.
1. Use the dashboard to ensure schema (doc types, data types, content) is created/updated.
1. Copy/adjust your theme as needed; test routes and RSS.

## Learn more

- Breaking changes and deeper context: [Breaking changes v5 → v6](https://github.com/Shazwazza/Articulate/blob/develop/docs/breaking-changes-v5-v6.md)
- Backoffice Management
- Creating a blog post

## After upgrading, test

1. Blog home, lists, and post pages render.
1. `/a-new` opens the editor and you can sign in.
1. Comments render (if Disqus shortname is set).
1. RSS feeds respond.
