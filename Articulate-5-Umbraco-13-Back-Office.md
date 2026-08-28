# Articulate 5.x on Umbraco 13: back office

How to use the legacy Articulate 5.x back office on Umbraco 13. Use the main [Installation](Installation) guide for current package lines.

## Open the Articulate dashboard

1. Sign in to the Umbraco back office.
2. Open the Articulate dashboard. In older installs this is **Developer → Articulate Importer**; some 5.x builds expose it under **Settings → Articulate**.
3. Choose the operation you need.

![Articulate BlogML importer in the legacy Umbraco back office](Images/v5-umbraco13-blogml-importer.jpg)

The dashboard provides these options:

- **BlogML Importer** — choose the Articulate blog root, upload a BlogML XML file, then choose whether to overwrite existing posts or publish imported posts. See [Importing](Importing) for the full import workflow.
- **BlogML Exporter** — export blog content for use in another Articulate installation. The exporter can also prepare comments for Disqus migration.
- **Themes** — copy a built-in theme to `~/Views/Articulate/<theme-name>`. Edit the copied files, then select the copied theme on the Articulate root node. See [Creating a theme](Creating-a-theme).

## Create the blog structure

When Articulate is installed from the back office package repository, it creates the required document types, data types, content nodes, and a sample post.

For a NuGet installation, open the Articulate dashboard once and apply the package setup before creating content. If you create the structure manually, create an `Articulate` root node and publish its generated child nodes.

The **Articulate Authors** and **Articulate Archive** document types must use **List view**. Check both document types under **Settings → Document Types** if their child nodes do not display as lists.

## Create a post

1. Open the **Articles** node below the Articulate root.
2. Select **Create**.
3. Choose **Rich Text** or **Markdown**.
4. Enter the post details and publish it.

For the other publishing methods, see [Creating a blog post](Creating-a-blog-post).
