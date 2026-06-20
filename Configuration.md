# Configuration

This page documents Articulate 6.1 and 7 configuration. Articulate 6.0 uses
the same core configuration model unless noted otherwise.

Articulate is configured through `appsettings.json`, not through an `ApplicationEventHandler` or `ArticulateOptions.Setup(...)`.

The examples use current option names and appsettings conventions.

## `Articulate` appsettings section

Articulate binds the `Articulate` configuration section into `ArticulateOptions`.

Current options:

### `AutoGenerateExcerpt`

- Type: `bool`
- Default: `true`
- When enabled, Articulate generates an excerpt automatically if the excerpt is blank.

### `MaxImportImageBytes`

- Type: `long`
- Default: `10485760` (`10 MB`)
- Maximum allowed size for images entering Articulate import/editor flows, including external image downloads, embedded base64 BlogML images, MetaWeblog media objects, and Markdown editor image uploads.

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
- Cloud metadata endpoints remain blocked even when this setting is enabled.

## Markdown editor authentication

The standalone `/a-new/` editor uses Umbraco's Backoffice OpenIddict endpoints with auth code + PKCE.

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

During upgrades, Articulate migrates the built-in `Articulate Rich Text` data
type to `TipTap` only if the TinyMCE editor UI is not registered at startup.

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

External image behaviour, host allowlist rules, dev/prod overrides, and proxy/redirect details live in [Importing](Importing#external-image-import-and-trusted-hosts).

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

## Upload and request limits

Large BlogML files and MetaWeblog XML-RPC requests can hit hosting request-size limits before Articulate receives them.

These limits are related but separate: `MaxImportImageBytes` caps each image Articulate accepts after a request is being processed; the startup/server request limits below cap the total HTTP request size before import or MetaWeblog processing can run.

Keep these aligned for dashboard import uploads:

- `Umbraco:CMS:Runtime:MaxRequestLength`
- ASP.NET Core `FormOptions.MultipartBodyLengthLimit`
- Kestrel `Limits.MaxRequestBodySize`
- IIS `MaxRequestBodySize` when applicable

### ASP.NET Core configuration example

A typical 100 MB configuration is:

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

That startup pattern is no longer the recommended configuration model for current Articulate releases. Keep it only when maintaining a v5 codebase on Umbraco 13.
