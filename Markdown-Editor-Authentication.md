# Markdown Editor Authentication

The standalone Markdown editor at `/a-new/` is Articulate's responsive browser client for quick posts from a desktop, phone, or tablet. It serves the editor from the blog route, then uses Articulate's Management API to create the post.

This page explains the one-time sign-in setup. The editor uses Umbraco's built-in Back Office OpenIddict endpoints and current sign-in flow rather than accepting a username and password itself. The site's Back Office authentication policy, including 2FA where configured, can therefore handle sign-in.

Current installations require the client registration shown below before the editor can sign in.

## Why this is required

The browser editor creates posts through the Articulate Management API using:

- Umbraco Back Office sign-in
- authorization code flow
- PKCE
- backoffice-authenticated API access

## Required configuration

Configure the OpenIddict client in `appsettings.json`:

```json
{
  "Articulate": {
    "ManagementApi": {
      "OpenIddict": {
        "Client": {
          "Enabled": true,
          "ClientId": "umbraco-articulate",
          "DisplayName": "Articulate Markdown Editor",
          "RedirectUris": [
            "https://example.com/a-new/"
          ],
          "PostLogoutRedirectUris": [
            "https://example.com/"
          ]
        }
      }
    }
  }
}
```

Notes:

- set `Enabled` to `true`
- the editor client is always `Public` and uses PKCE
- do not set `ClientSecret`; confidential clients are not supported by the browser editor

## Required redirect concepts

### `RedirectUris`

Allowed callback URLs after successful sign-in.

### `PostLogoutRedirectUris`

Allowed final destinations after sign-out completes.

Important:

- the sign-out endpoint is not a post-logout redirect URI
- if the editor requests a specific post-logout redirect URI, Umbraco honors it only when it appears in `PostLogoutRedirectUris`

## `UmbracoApplicationUrl`

Recommended: set this when the public site URL differs from the request URL or when the site runs behind a proxy:

```json
"Umbraco": {
  "CMS": {
    "WebRouting": {
      "UmbracoApplicationUrl": "https://example.com/"
    }
  }
}
```

This gives Articulate a reliable absolute base URL for generating the editor and auth endpoints.

## Sign-in and sign-out behaviour

Current behavior:

- the editor keeps its access token in memory
- refreshing the page clears that token
- after refresh, the user must sign in again

![Standalone Markdown editor sign-in screen](Images/markdown-editor-signed-out.png)

## Security notes

- use HTTPS
- keep redirect URIs absolute and exact
- only configure override URLs when you have a concrete need
- treat the editor as a backoffice-integrated tool, not a public anonymous posting surface

## Common setup mistakes

- missing `ClientId`
- enabling the client without any absolute `RedirectUris`
- setting `ClientType` to `Confidential` or configuring `ClientSecret`; the browser editor requires a public client
- forgetting to configure `UmbracoApplicationUrl`
- adding a logout destination that is not listed in `PostLogoutRedirectUris`

## Advanced OpenIddict options

Most installations only need the settings above. These optional settings change the editor client or override one of its default Umbraco endpoints:

| Setting          | Purpose                                       |
|------------------|-----------------------------------------------|
| `AuthorizeUrl`   | Override the authorization endpoint.          |
| `TokenUrl`       | Override the token endpoint.                  |
| `EndSessionUrl`  | Override the end-session (sign-out) endpoint. |
| `RevocationUrl`  | Override the token-revocation endpoint.       |
| `CurrentUserUrl` | Override the current-user endpoint.           |
| `LoginLogoUrl`   | Override the login logo shown by the editor.  |

When `Enabled=true`, `ClientId` and at least one absolute `RedirectUris` entry are required.

## Related pages

- [Configuration](Configuration)
- [Creating a blog post](Creating-a-blog-post)
- [Settings Reference](Settings-Reference)
