# Troubleshooting

Common issues and quick fixes.

## Installation

1. After install, verify an Articulate blog root exists with Authors and Archive nodes.
1. Browse to the blog home to confirm it renders.
1. If nothing renders, restart the site and check application logs for errors.

## Markdown editor (/a-new)

1. Sign‑in window does not appear
   - Allow pop‑ups for your site and retry.
1. Sign‑in loops or fails
   - Ask an administrator to check the editor client configuration and your backoffice permissions.
1. Cannot publish
   - Ensure your user has Create and Publish permissions under the blog’s Archive node.
1. Images will not upload
   - Re‑authenticate, then try again. Check request size limits if large images fail (see [Configuration > Advanced: request size limits](Configuration#advanced-request-size-limits-optional)).

## BlogML import/export

1. Import rejected
   - Only BlogML XML is accepted. Confirm the file type is .xml.
1. File too large
   - Imports up to 50 MB are supported. If you hit server limits, see [Configuration > Advanced: request size limits](Configuration#advanced-request-size-limits-optional).
1. Mismatched image paths after import
   - Use regex Match/Replace to rewrite image URLs to your site’s media path.
1. Export Disqus XML
   - After import, download the Disqus XML and import it into your Disqus account.

## Comments

1. Disqus not showing
   - Set your Disqus shortname on the blog node (or ensure the theme renders CommentsDisqus).
1. Switching to Facebook
   - Replace the comments partial in your theme (CommentsFacebook) and include required scripts.

## Themes

1. Edits do not apply
   - Copy a built‑in theme to `~/Views/ArticulateThemes/<ThemeName>` and edit your copy.
1. Assets not loading
   - Keep paths consistent; place images/CSS/JS alongside your views if needed.
