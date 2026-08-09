You can create a blog post a few different ways:

## Directly from inside Umbraco
  * Expand the content tree to the 'Archive' node underneath the Articulate blog node
  * Click the ellipses to show the Create dialog
  * Select either Rich Text or Markdown format for creating the blog post
## Using Live Writer
  * Set the blog URL to your Articulate blog root node, then sign in with your Umbraco username and password. Live Writer will discover the endpoint and you can write and publish from there.
## Using Markdown from your browser (works well on mobile too!)
  * Open the markdown editor at the blog root URL with `/a-new` appended. For example, a blog rooted at `/blog` uses `/blog/a-new`.
  * Sign in via Umbraco Backoffice OpenIddict (authorization code flow + PKCE). The editor keeps its access token in memory, so refreshing means signing in again. Configure the client under `Articulate:ManagementApi:OpenIddict:Client` in `appsettings.json` (see [Markdown Editor Authentication](Markdown-Editor-Authentication)).
  * Add the post title, content, tags, categories, and images, then publish when you are ready.
  * The page title is the post H1. Start Markdown body headings at H2.
  * ![Markdown editor](https://raw.githubusercontent.com/Shazwazza/Articulate/master/assets/markdown-editor.png)
