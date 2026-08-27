There are a few ways to create a blog post:

## Directly from inside Umbraco
  * Expand the content tree to the 'Articles' node underneath the Articulate blog node
  * Click the ellipses to show the Create dialog
  * Select either Rich Text or Markdown format for creating the blog post
## Using Live Writer
  * Set the blog URL to your Articulate blog root node, then sign in with your Umbraco username and password. Live Writer will discover the endpoint and you can write and publish from there.
## Using Markdown from your browser (works well on mobile too!)
  * Open the markdown editor at the blog root URL with `/a-new` appended. For example, a blog rooted at `/blog` uses `/blog/a-new`.
  * Sign in with your Umbraco backoffice account. The editor keeps your sign-in while the page is open, so refreshing the page means signing in again. If the editor is not set up yet, see [Markdown Editor Authentication](Markdown-Editor-Authentication).
  * Add the post title, content, tags, categories, and images, then publish when you are ready.
  * The page title is the post H1. Start Markdown body headings at H2.
  * ![Markdown editor](Images/markdown-editor.webp)

<details>
<summary>Markdown editor workflow screenshots</summary>

![New post form](Images/markdown-editor-create-post-form.webp)

![Post details form](Images/markdown-editor-create-post-submit-form.webp)

![Markdown editor image upload flow](Images/markdown-editor-image-upload-flow.webp)

![Post published successfully](Images/markdown-editor-create-post-success.webp)

</details>
