# Remote video embed

This file provides a Markdown snippet you can paste into your website or Markdown page to reference the externally-hosted video (Google Drive direct-download link).

HTML video embed (recommended for direct playback in browsers):

```html
<video controls width="640">
  <source src="https://drive.google.com/uc?export=download&id=1a8ALfsg-a2yHhvgtC9jI3JEvOwrlHXpb" type="video/mp4">
  Your browser does not support the video tag.
</video>
```

Plain link (falls back if embed doesn't work):

[Open / download video](https://drive.google.com/uc?export=download&id=1a8ALfsg-a2yHhvgtC9jI3JEvOwrlHXpb)

Notes:
- Google Drive links can be unreliable for streaming or cross-origin requests; for production hosting consider S3, Cloudflare R2, YouTube, or Vimeo.
- If you move the file, update the URL above.
