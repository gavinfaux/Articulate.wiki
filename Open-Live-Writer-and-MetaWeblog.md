# Open Live Writer and MetaWeblog

Articulate still ships the legacy MetaWeblog publishing surface. Desktop clients such as [Open Live Writer](https://openlivewriter.com/) use it.

This is a legacy workflow for established desktop publishing setups, not the primary authoring path.

The integration is disabled by default. Set `Articulate:EnableMetaWeblog` to `true` and restart the application before connecting a client. When disabled, the MetaWeblog, RSD, and Open Live Writer discovery routes return `404` and the built-in themes do not advertise them in their HTML metadata.

## Project status

The last stable Windows release, **0.6.2.0** on **23 May 2017** (Windows .NET Framework 4.6.1), is sunset by the Open Live Writer project. It remains fully usable with Articulate's MetaWeblog endpoint. “Sunset” means that the client is no longer maintained; it does not mean that the existing client stops working.

The legacy Open Live Writer project is Windows-only. Modern .NET 10+ ports for Windows and macOS are available as pre-releases; test them before using them for production publishing.

Articulate's MetaWeblog endpoint is a legacy integration path. Test newer client builds and the publishing flow before relying on them.

## Summary

Open Live Writer connects to Articulate through the blog root URL and the MetaWeblog API exposed under that blog.

Articulate exposes these discovery routes:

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

1. Publish your Articulate blog root and confirm the machine running Open Live Writer can reach it.
2. Start with the public blog root URL — for example, `https://example.com/blog/`.
3. In Open Live Writer, add a blog account and enter the Articulate blog URL when prompted.
4. Sign in with your Umbraco backoffice username and password.
5. Let Open Live Writer try discovery first.

Open Live Writer uses the RSD and WLW manifest to find the MetaWeblog endpoint when discovery succeeds.

![Open Live Writer blog options connected to Articulate](Images/openlivewriter.png)

## If automatic discovery does not work

Some setups do not expose the discovery metadata clearly enough for the client, usually because the active theme does not render the relevant link tags.

In that case, use the MetaWeblog endpoint directly:

```text
{blog-root}/metaweblog/{id}
```

If you configure the endpoint manually, you need:

- The public blog root URL.
- The Articulate root node id.
- A valid Umbraco backoffice username and the matching password.

## Where the endpoint information comes from

Articulate publishes:

- An RSD document at `rsd/{id}`.
- A Windows Live Writer manifest at `wlwmanifest/{id}`.
- The XML-RPC MetaWeblog endpoint at `metaweblog/{id}`.

The RSD document advertises the MetaWeblog endpoint for the current Articulate root.

## Authentication

MetaWeblog authentication uses Umbraco backoffice credentials. Use the same username and password you use to sign in to Umbraco. The account must have permission to create or edit the target blog content.

## Content safety and request limits

MetaWeblog rich text is sanitized with Umbraco's HTML sanitizer before it is persisted.

When Articulate reads rich text back for MetaWeblog responses, it normalizes modern Umbraco rich-text JSON to markup first. Clients never see serialized editor payloads.

MetaWeblog media object images are validated and capped by `Articulate:MaxImportImageBytes`.

MetaWeblog XML-RPC request body size is controlled by the host's ASP.NET Core, Kestrel, IIS, and Umbraco request-size limits.

## Troubleshooting checklist

- The blog root URL is correct.
- The site is reachable from the client machine.
- HTTPS, reverse proxy, or local development certificates do not block the client.
- The Articulate root node id is correct if you entered the endpoint manually.
- The Umbraco user credentials are valid.

## Notes for current Articulate sites

- Use this legacy-compatible integration for existing desktop publishing setups.
- The standalone Markdown editor is available at `/a-new/`.
- Keep the weblog discovery metadata in a custom theme when Open Live Writer needs to discover it.

See also:

- [Creating a blog post](Creating-a-blog-post)
- [Creating a theme](Creating-a-theme)
