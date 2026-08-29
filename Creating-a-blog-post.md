Articulate supports different authoring clients for different workflows:

- Use the Umbraco Back Office for full content management.
- Use the responsive Markdown editor for quick posts from a browser, phone, or tablet. It uses the current Back Office sign-in flow and Articulate Management API.
- Use Open Live Writer when authors need a desktop publishing client. It uses the older MetaWeblog XML-RPC protocol and direct username/password validation, so it does not use the Back Office OAuth/2FA flow.

Choose one of these methods to create a blog post:

## Directly in Umbraco

- Expand the content tree to the `Articles` node under the Articulate blog node.
- Click the ellipsis to open the Create dialog.
- Select Rich Text or Markdown for the blog post.

## Using Live Writer

- Enable `Articulate:EnableMetaWeblog` first; see [Open Live Writer and MetaWeblog](Open-Live-Writer-and-MetaWeblog) for setup and its authentication limits. Set the blog URL to your Articulate blog root node and sign in with your Umbraco username and password. Live Writer discovers the endpoint, then lets you write and publish posts.

## Using the Markdown editor (browser, phone, or tablet)

- Open the responsive Markdown editor at the blog root URL with `/a-new` appended. For example, a blog rooted at `/blog` uses `/blog/a-new`.
- Sign in with your Umbraco backoffice account. The editor keeps your sign-in while the page is open, so refreshing the page requires you to sign in again. If the editor is not set up yet, see [Markdown Editor Authentication](Markdown-Editor-Authentication).
- Add the post title, content, tags, categories, and images, then publish when you are ready.
- The page title becomes the post H1. Start Markdown body headings at H2.
- ![Markdown editor](Images/markdown-editor.webp)

<details>
<summary>Markdown editor workflow screenshots</summary>

![New post form](Images/markdown-editor-create-post-form.webp)

![Post details form](Images/markdown-editor-create-post-submit-form.webp)

![Markdown editor image upload flow](Images/markdown-editor-image-upload-flow.webp)

![Post published successfully](Images/markdown-editor-create-post-success.webp)

</details>
