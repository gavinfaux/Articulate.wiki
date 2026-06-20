# Creating a blog post

Articulate supports multiple ways to create posts. The current paths are:

- create posts directly in Umbraco under the `Articles` archive node
- use the standalone markdown editor at `/a-new/`
- continue using Live Writer / MetaWeblog integrations where they are already part of your workflow

## Current methods

### Directly inside Umbraco

Expand the content tree to the `Articles` node below the Articulate blog root and create a new post there.

Depending on your setup, Articulate can work with:

- rich text posts
- markdown posts

Defaults are applied when saving a new post, including:

- `publishedDate`
- `author`
- `enableComments`

If automatic excerpt generation is enabled, Articulate also generates an excerpt when the field is blank.

## Standalone markdown editor at `/a-new/`

Articulate exposes a standalone markdown editor route at:

```text
/a-new/
```

The route is appended to the blog root URL. If your blog root is `/blog/`, the editor URL is:

```text
/blog/a-new/
```

The current editor behaviour:

- requires OpenIddict client configuration in `appsettings.json`
- uses the authorization code flow with PKCE
- keeps its access token in memory
- requires the user to sign in again after a page refresh
- can upload images capped by `Articulate:MaxImportImageBytes`
- can promote the first image to `postImage` when the blog root has `extractFirstImage` enabled

Use [Markdown Editor Authentication](Markdown-Editor-Authentication) for the setup details.

![Articulate markdown editor signed-out view](Images/markdown-editor-signed-out.png)

![Articulate markdown editor create post form](Images/markdown-editor-create-post-form.png)

![Articulate markdown editor populated and ready to submit](Images/markdown-editor-create-post-submit-form.png)

![Articulate markdown editor image upload flow](Images/markdown-editor-image-upload-flow.png)

![Articulate markdown editor success state after creating a post](Images/markdown-editor-create-post-success.png)

### Live Writer / MetaWeblog

Articulate still includes MetaWeblog support, so older desktop publishing flows can remain useful in long-lived installations.

Treat this as an integration-oriented or legacy-friendly path rather than the primary v6 workflow.

When documenting or supporting this path internally, verify:

- the blog root URL is correct
- the site is reachable from the client tool
- the target environment still allows the chosen auth/publishing workflow

Use [Open Live Writer and MetaWeblog](Open-Live-Writer-and-MetaWeblog) for the current connection summary and endpoint guidance.

## Notes for images and excerpts

In the standalone markdown editor:

- uploaded files are validated before use and capped by `Articulate:MaxImportImageBytes`
- the first image can be stored as the dedicated `postImage` property when enabled
- non-feature images remain in markdown content as image links

In both direct and integrated workflows:

- excerpts can be generated automatically
- comments are controlled per post with `enableComments`

## Legacy v5 notes

Older Articulate docs focused heavily on browser-based markdown posting from mobile devices and Live Writer setup.

Those paths are still helpful context, but current Articulate releases add the OpenIddict-backed authentication requirements for `/a-new/`, so older “just browse to `/a-new` and post” instructions are incomplete on their own.
