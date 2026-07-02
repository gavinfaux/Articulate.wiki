# Open Live Writer and MetaWeblog

Articulate still includes the legacy MetaWeblog publishing surface used by desktop clients such as [Open Live Writer](https://openlivewriter.com/).

This is not the primary authoring workflow, but it is still useful when you already have an established desktop publishing setup.

## Project status

The [Open Live Writer](https://openlivewriter.com/) desktop client is in maintenance mode:

- Last official release: **0.6.2** on **23 May 2017** (Windows .NET Framework 4.6.1).
- The [`dev` branch](https://github.com/OpenLiveWriter/OpenLiveWriter/tree/dev) is an in-progress **.NET 10** port. No release is available; if you need it you must build from source.

The 2017 release still works against Articulate's MetaWeblog endpoint for most authoring flows.

## Summary

Open Live Writer connects to Articulate through the blog root URL and the MetaWeblog API exposed under that blog.

Current Articulate discovery routes are:

- `{blog-root}/rsd/{id}`
- `{blog-root}/wlwmanifest/{id}`
- `{blog-root}/metaweblog/{id}`

Example for a blog rooted at `https://example.com/blog/` with Articulate root node id `1234`:

```text
https://example.com/blog/rsd/1234
https://example.com/blog/wlwmanifest/1234
https://example.com/blog/metaweblog/1234
```

## How to connect Open Live Writer to Articulate

1. Make sure your Articulate blog root is published and reachable from the machine running Open Live Writer.
2. Start with the public blog root URL, for example `https://example.com/blog/`.
3. In Open Live Writer, add a blog account and enter the Articulate blog URL when prompted.
4. Sign in with your Umbraco backoffice username and password.
5. Let Open Live Writer try discovery first.

If discovery succeeds, Open Live Writer should find the MetaWeblog endpoint automatically through the Articulate RSD and WLW manifest documents.

![Open Live Writer blog options connected to Articulate](Images/openlivewriter.png)

## If automatic discovery does not work

Some setups do not expose the discovery metadata clearly enough for the client, especially if the active theme does not render the relevant link tags.

In that case, use the MetaWeblog endpoint directly:

```text
{blog-root}/metaweblog/{id}
```

You will need:

- the public blog root URL
- the Articulate root node id
- a valid Umbraco backoffice username
- the matching backoffice password

## Where the endpoint information comes from

Articulate publishes:

- an RSD document at `rsd/{id}`
- a Windows Live Writer manifest at `wlwmanifest/{id}`
- the XML-RPC MetaWeblog endpoint at `metaweblog/{id}`

The RSD document advertises the MetaWeblog endpoint for the current Articulate root.

## Authentication

MetaWeblog authentication uses Umbraco backoffice credentials.

That means:

- use the same username you use to sign in to Umbraco
- use the corresponding password
- the account must have permission to create or edit the target blog content

## Content safety and request limits

MetaWeblog rich text is sanitized with Umbraco's HTML sanitizer before it is persisted.

When Articulate reads rich text back for MetaWeblog responses, it normalizes
modern Umbraco rich-text JSON to markup first so clients never see serialized
editor payloads.

MetaWeblog media object images are validated and capped by `Articulate:MaxImportImageBytes`.

MetaWeblog XML-RPC request body size is controlled by the host's ASP.NET Core, Kestrel, IIS, and Umbraco request-size limits.

## Things to verify when troubleshooting

- the blog root URL is correct
- the site is reachable from the client machine
- HTTPS, reverse proxy, or local development certificates are not blocking the client
- the Articulate root node id is correct if you are entering the endpoint manually
- the Umbraco user credentials are valid

## Notes for current Articulate sites

- this is a legacy-friendly integration path, not the preferred new-editor workflow
- the standalone markdown editor at `/a-new/` remains the more modern browser-based option
- if you build a custom theme and want better client discovery, keep the weblog discovery metadata in place

See also:

- [Creating a blog post](Creating-a-blog-post)
- [Creating a theme](Creating-a-theme)
