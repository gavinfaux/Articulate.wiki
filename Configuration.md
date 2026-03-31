# Configuration

Articulate 6 is configured through `appsettings.json`, not through an `ApplicationEventHandler` or `ArticulateOptions.Setup(...)`.

This page documents the current configuration surface in the checked-in Articulate 6 codebase and the bundled test-site examples.

## `Articulate` appsettings section

Articulate binds the `Articulate` configuration section into `ArticulateOptions`.

Current options:

### `AutoGenerateExcerpt`

- Type: `bool`
- Default: `true`
- When enabled, Articulate generates an excerpt automatically if the excerpt is blank.

### `AutoPublishOnStartup`

- Type: `bool`
- Default: `false`
- When enabled, Articulate content created during installer/startup workflows is published automatically.

### `MaxExternalImageBytes`

- Type: `long`
- Default: `10485760` (`10 MB`)
- Maximum allowed size for external image downloads during BlogML import.

### `AllowedMediaHosts`

- Type: `string[]`
- Default: empty
- Explicit host allowlist used when Articulate downloads external images during BlogML import.
- If this list is empty, external image downloads are disabled.

### `AllowUnsafeLocalExternalImageHostsInDevelopment`

- Type: `bool`
- Default: `false`
- Only relevant for non-production runtime modes.
- Lets you import from localhost or private-network image hosts during development.
- Ignored when `Umbraco:CMS:Runtime:Mode` is `Production`.

## Markdown editor authentication

The standalone markdown editor in Articulate 6 uses Umbraco's built-in backoffice OpenIddict endpoints with authorization code flow and PKCE.

Configuration lives under:

```json
"Articulate": {
  "ManagementApi": {
    "OpenIddict": {
      "Client": {
      }
    }
  }
}
```

Current keys under `Articulate:ManagementApi:OpenIddict:Client`:

### Required or commonly used keys

- `Enabled`
- `ClientId`
- `DisplayName`
- `ClientType`
- `ClientSecret`
- `RedirectUris`
- `PostLogoutRedirectUris`

Notes:

- `Enabled` turns the standalone editor client registration on.
- `ClientType` defaults to `public`.
- `ClientSecret` is only required for confidential clients.

### Optional override URLs

- `AuthorizeUrl`
- `TokenUrl`
- `EndSessionUrl`
- `RevocationUrl`
- `CurrentUserUrl`
- `LoginLogoUrl`

## Minimal example

```json
{
  "Articulate": {
    "AutoGenerateExcerpt": true,
    "AutoPublishOnStartup": false,
    "MaxExternalImageBytes": 10485760,
    "AllowedMediaHosts": [
      "images.example.com",
      "cdn.example.com"
    ],
    "AllowUnsafeLocalExternalImageHostsInDevelopment": false,
    "ManagementApi": {
      "OpenIddict": {
        "Client": {
          "Enabled": true,
          "ClientId": "umbraco-articulate",
          "DisplayName": "Articulate Markdown Editor",
          "RedirectUris": [
            "https://localhost:44366/a-new/"
          ],
          "PostLogoutRedirectUris": [
            "https://localhost:44366/"
          ]
        }
      }
    }
  }
}
```

## Required Umbraco settings

Articulate also relies on a few Umbraco settings that are configured outside the `Articulate` section.

### `Umbraco:CMS:WebRouting:UmbracoApplicationUrl`

Set the application's absolute public base URL.

This matters for:

- markdown editor endpoint generation
- safe absolute redirect and callback URLs
- avoiding request-header-derived fallback behaviour

### Runtime mode

`Umbraco:CMS:Runtime:Mode` affects import behaviour for local/private hosts:

- `Production`: local/private host override is ignored
- non-production modes such as `BackofficeDevelopment`: local/private host override can be enabled if you explicitly set `AllowUnsafeLocalExternalImageHostsInDevelopment`

## How excerpt generation works

When `AutoGenerateExcerpt` is enabled, Articulate generates the excerpt from the post body:

- rich text posts are stripped, decoded, normalized, then truncated
- markdown posts are converted to HTML first, then excerpted

If the post already has an excerpt, Articulate leaves it alone.

## Related pages

- [Settings Reference](Settings-Reference)
- [Markdown Editor Authentication](Markdown-Editor-Authentication)
- [Importing](Importing)

## Legacy v5 appendix

In Articulate 5, configuration was commonly documented through an `ApplicationEventHandler` and `ArticulateOptions.Setup(...)`.

That startup pattern is no longer the recommended configuration model for Articulate 6. Keep it only when maintaining a v5 codebase on Umbraco 13.
