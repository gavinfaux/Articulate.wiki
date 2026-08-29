# Open Live Writer and MetaWeblog

Articulate supports [Open Live Writer](https://openlivewriter.com/) as a desktop publishing client through the older MetaWeblog XML-RPC protocol. It remains useful when authors prefer a desktop editor or an existing desktop publishing workflow needs to continue.

The integration is supported but disabled by default. MetaWeblog requests provide username and password credentials for direct validation; the endpoint does not use the browser-based Back Office OAuth/2FA flow. Keep it disabled unless a desktop workflow needs it. Set `Articulate:EnableMetaWeblog` to `true` and restart the application before connecting a client. When disabled, the MetaWeblog, RSD, and Open Live Writer discovery routes return `404` and the built-in themes do not advertise them in their HTML metadata.

## Project status

The established stable Windows release, **0.6.2.0** on **23 May 2017** (Windows .NET Framework 4.6.1), is no longer maintained. It remains fully usable with Articulate's MetaWeblog endpoint. The [Open Live Writer releases](https://github.com/OpenLiveWriter/OpenLiveWriter/releases) page lists the stable Windows client and newer Windows and macOS ports. The newer ports are pre-releases, so test the client and publishing flow before using one for production publishing.

“Older” describes the MetaWeblog protocol and integration style here, not an unsupported Articulate feature. Articulate keeps the integration available for desktop workflows, but its direct credential model is separate from modern Back Office authentication.

## Summary

Open Live Writer is Articulate's desktop authoring path. It connects through the blog root URL and the MetaWeblog API exposed under that blog. Use the Markdown editor instead when you need a responsive browser client or the modern Back Office authentication flow.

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

MetaWeblog requests carry an Umbraco username and password. Articulate validates those credentials directly and checks the user's permission to create or edit the target blog content. This endpoint does not use the browser-based Back Office OAuth flow or perform an interactive 2FA challenge.

Use the Markdown editor when the site requires modern Back Office authentication or when authors need to publish from a phone or tablet. Keep MetaWeblog traffic on HTTPS.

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

- Use this supported, opt-in integration for desktop publishing setups.
- Use the responsive Markdown editor at `/a-new/` for quick posts from a browser, phone, or tablet, or when the site uses modern Back Office authentication.
- Keep the weblog discovery metadata in a custom theme when Open Live Writer needs to discover it.

See also:

- [Creating a blog post](Creating-a-blog-post)
- [Creating a theme](Creating-a-theme)
