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
- When enabled, Articulate republishes already-published Articulate roots after relevant migration execution.
- During package import, it can also publish newly installed Articulate roots from that package import.
- On Umbraco 17, unattended startup upgrades can run this path while the runtime level is `Upgrading`.
- It does not auto-publish unrelated existing Articulate roots that are currently unpublished.

### `MaxImportImageBytes`

- Type: `long`
- Default: `10485760` (`10 MB`)
- Maximum allowed size for images entering Articulate import/editor flows, including external image downloads, embedded base64 BlogML images, MetaWeblog media objects, and Markdown editor image uploads.

### `AllowedMediaHosts`

- Type: `string[]`
- Default: empty
- Explicit host allowlist used when Articulate downloads external images during BlogML or WordPress WXR import.
- If this list is empty, external image downloads are disabled.

### `AllowUnsafeLocalExternalImageHostsInDevelopment`

- Type: `bool`
- Default: `false`
- Only relevant for non-production runtime modes.
- Lets you import from localhost or private-network image hosts during development.
- Ignored when `Umbraco:CMS:Runtime:Mode` is `Production`.
- Cloud metadata endpoints remain blocked even when this setting is enabled.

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
    "MaxImportImageBytes": 10485760,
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

## Rich text editor upgrade behaviour

On Umbraco 16/17 upgrades, Articulate migrates the built-in `Articulate Rich Text` data type to `TipTap` only if the TinyMCE editor UI is not registered at startup.

If you want to keep TinyMCE compatibility, install the [TinyMCE.Umbraco](https://github.com/ProWorksCorporation/TinyMCE-Umbraco) package before starting your site. When TinyMCE is registered, Articulate detects it and skips the migration automatically. Once Umbraco records the migration step as complete it will not re-run, so this package must be present before the first upgrade run.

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
- the default truncation length is 200 characters

If the post already has an excerpt, Articulate leaves it alone.

### Custom excerpt generation

The `GenerateExcerpt` property on `ArticulateOptions` accepts a `Func<string, string>` that replaces the default excerpt logic. This is configured in code, not through `appsettings.json`:

```csharp
builder.Services.Configure<ArticulateOptions>(options =>
{
    options.GenerateExcerpt = body => body.Substring(0, Math.Min(body.Length, 300));
});
```

Most installations can rely on the built-in default.

## Blog import external image detail

Articulate treats external image import from BlogML and WordPress WXR files as an opt-in convenience feature for trusted hosts. This means you must explicitly allowlist any hosts you want to download images from during import.

### Host allowlisting

Current behaviour:

- if `AllowedMediaHosts` is empty, external image downloads are disabled
- BlogML and WXR posts still import normally; this only affects fetching image attachments when `Import First Image from Post Attachments` is enabled
- host allowlisting is checked during the verify step and again during actual download
- known cloud metadata hosts and wildcard DNS helper domains are blocked even if they appear in the allowlist
- redirects are limited and revalidated on every hop
- redirect targets must also be explicitly allowlisted in `Articulate:AllowedMediaHosts`
- redirects cannot downgrade from HTTPS to HTTP
- images are validated against Umbraco upload rules, image file types, and are capped by `MaxImportImageBytes`
- downloads are pinned to the validated IP address for the actual connection
- downloads do not inherit ambient proxy or authentication headers from application `HttpClient` configuration

### Example: production-oriented allowlist

```json
{
  "Articulate": {
    "MaxImportImageBytes": 10485760,
    "AllowedMediaHosts": [
      "images.example.com",
      "cdn.example.com"
    ],
    "AllowUnsafeLocalExternalImageHostsInDevelopment": false
  },
  "Umbraco": {
    "CMS": {
      "Runtime": {
        "Mode": "Production"
      }
    }
  }
}
```

### CDN redirects

This supports common CDN-style redirects such as `images.example.com` redirecting to `cdn.example.com`, **as long as both hosts are explicitly allowlisted**.

### Local development imports

If you need to import from localhost or private-network hosts during development:

- add the host to `Articulate:AllowedMediaHosts`
- set `Articulate:AllowUnsafeLocalExternalImageHostsInDevelopment` to `true`
- use a non-production runtime mode such as `BackofficeDevelopment`

That override is ignored in production mode. Cloud metadata endpoints remain blocked even when this development override is enabled.

### Proxy and authenticated image hosts

External image import is intended for public image URLs on explicitly trusted hosts. It does not use ambient outbound proxy settings or default authentication headers from application `HttpClient` configuration.

If your environment requires a corporate proxy, or the source image host requires authorization headers or cookies, download those images separately or expose a temporary trusted public migration endpoint instead of relying on implicit application-level HTTP settings.

### Importing without external images

BlogML and WXR posts import successfully even if external images cannot be downloaded. The import proceeds; only the external image attachment download is skipped if the host is not allowlisted.

## Upload and request limits

Large BlogML or WXR files and MetaWeblog XML-RPC requests can hit hosting request-size limits before Articulate receives them.

These limits are related but separate: `MaxImportImageBytes` caps each image Articulate accepts after a request is being processed; the startup/server request limits below cap the total HTTP request size before import or MetaWeblog processing can run.

Keep these aligned for dashboard import uploads:

- `Umbraco:CMS:Runtime:MaxRequestLength`
- ASP.NET Core `FormOptions.MultipartBodyLengthLimit`
- Kestrel `Limits.MaxRequestBodySize`
- IIS `MaxRequestBodySize` when applicable

### ASP.NET Core configuration example

The checked-in test site uses:

```csharp
builder.Services.Configure<FormOptions>(options =>
{
    options.MultipartBodyLengthLimit = 104857600; // 100MB
});

builder.Services.Configure<KestrelServerOptions>(options =>
{
    options.Limits.MaxRequestBodySize = 104857600; // 100MB
});

builder.Services.Configure<IISServerOptions>(options =>
{
    options.MaxRequestBodySize = 104857600; // 100MB
});
```

### Appsettings example

```json
{
  "Umbraco": {
    "CMS": {
      "Runtime": {
        "MaxRequestLength": 102400
      }
    }
  }
}
```

### IIS configuration

If you still rely on IIS `web.config` request settings, update those too:

```xml
<configuration>
  <system.web>
    <httpRuntime maxRequestLength="102400" />
  </system.web>
  <system.webServer>
    <security>
      <requestFiltering>
        <requestLimits maxAllowedContentLength="104857600" />
      </requestFiltering>
    </security>
  </system.webServer>
</configuration>
```

If one layer remains lower than the others, uploads can still fail with `413 Payload Too Large`.

## Related pages

- [Settings Reference](Settings-Reference)
- [Multi-blog and Routing](Multi-blog-and-routing)
- [Markdown Editor Authentication](Markdown-Editor-Authentication)
- [Importing](Importing)

## Legacy v5 appendix

In Articulate 5, configuration was commonly documented through an `ApplicationEventHandler` and `ArticulateOptions.Setup(...)`.

That startup pattern is no longer the recommended configuration model for Articulate 6. Keep it only when maintaining a v5 codebase on Umbraco 13.
