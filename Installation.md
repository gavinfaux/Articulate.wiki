# Installation

Choose the Articulate package that matches your Umbraco installation.

| Articulate | Umbraco | Runtime | Status |
|------------|---------|---------|--------|
| 5.2.2 | 13 LTS | .NET 8 | Maintenance |
| 6.0.0 | 16.5.1+ | .NET 9 | Compatibility line |
| 6.0.0 | 17.4.0+ | .NET 10 | Compatibility line |
| 7.0.0 | 17.6.2–17.x | .NET 10 | Current |
| 8.0.0 | 18.1.1–18.x | .NET 10 | Current |

For the legacy 5.x workflow, see [Articulate 5.x on Umbraco 13](Articulate-5-Umbraco-13-Back-Office).

## Umbraco back office

You can install Articulate from [marketplace.umbraco.com](https://marketplace.umbraco.com), from a local package, or from the Umbraco back office package repository.

Once installed, Articulate will create all of the required documents and also a sample blog post.

### Back office verification

![Articulate installed in Umbraco Packages](Images/installation-articulate-package-installed.webp)

![Articulate Dashboard in the Umbraco Settings section](Images/installation-settings-articulate-dashboard.webp)

![Articulate extensions in Umbraco Extension Insights](Images/installation-articulate-settings-extension-insights.webp)

## Manually

If you prefer to set up the blog yourself:

1. Install the Articulate package.
2. Create an `Articulate` node in the Umbraco content tree.
3. Publish the blog root and its child nodes.

Articulate configures the `Articulate Authors` and `Articulate Archive` document types as **List view** automatically. On a site upgraded from a legacy Articulate installation, check the document type settings if either node does not appear as a list.

## NuGet

Install Articulate with the command for your target Umbraco version:

```shell
dotnet add package Articulate --version 5.2.2       # Umbraco 13 LTS
dotnet add package Articulate --version 7.0.0        # Umbraco 17.6.2–17.x
dotnet add package Articulate --version 8.0.0        # Umbraco 18.1.1–18.x
```

NuGet installs the package. Start the site once so package migrations can create the starter blog content. You can then adjust or publish the blog structure.
