# Installation

Use the Articulate package line that matches your Umbraco installation.

| Articulate | Umbraco | Runtime | Status |
|------------|---------|---------|--------|
| 5.2.2 | 13 LTS | .NET 8 | Maintenance |
| 6.0.0 | 16.5.1+ | .NET 9 | Latest stable |
| 6.0.0 | 17.4.0+ | .NET 10 | Latest stable |
| 7.0.0-rc1 | 17.5.3+ | .NET 10 | PR in progress |
| 8.0.0-rc1 | 18.0.2+ | .NET 10 | PR in progress |

## Umbraco back office

You can install Articulate as an Umbraco package from [marketplace.umbraco.com](https://marketplace.umbraco.com), from a local package, or by finding Articulate in the package repository in the Umbraco back office.

Once installed, Articulate will create all of the required documents and also a sample blog post.

## Manually

To install a blog manually:

1. Install the Articulate package.
2. Create an `Articulate` node in the Umbraco content tree.
3. Publish the blog root and its child nodes.

Set the `Articulate Authors` and `Articulate Archive` document types to **List view**.

## NuGet

Install Articulate with the command for your target Umbraco version:

```shell
dotnet add package Articulate --version 5.2.2       # Umbraco 13 LTS
dotnet add package Articulate --version 6.0.0       # Umbraco 16.5.1+ or 17.4.0+
dotnet add package Articulate --version 7.0.0-rc1    # Umbraco 17.5.3+ (PR in progress)
dotnet add package Articulate --version 8.0.0-rc1    # Umbraco 18.0.2+ (PR in progress)
```

NuGet installs the package but not Umbraco content. Start the site once so the package migrations can run. Then create or publish the blog structure as needed.
