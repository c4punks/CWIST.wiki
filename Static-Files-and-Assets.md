# Static Files and Assets

CWIST serves files two ways:

| | Static directories | Content-hashed assets |
|---|---|---|
| API | `cwist_app_static()` | `cwist_app_asset_add()` and friends |
| Source | a directory on disk, watched for changes | data registered in memory (or read once from a file) |
| URL | `/prefix/path/in/dir` | `/assets/name.<hash>.ext` |
| Caching | `Cache-Control` you choose (default `public, max-age=3600`), ETag and Last-Modified | `public, max-age=31536000, immutable` |
| WASM builds | no | yes |

Both answer `GET` and `HEAD` and pass through the middleware chain. On a route
miss, assets are tried first, then static directories.

## Static directories

*Header:* `<cwist/app.h>`

```c
cwist_app_static(app, "/static", "./public");
cwist_app_static_with_cache(app, "/build", "./dist", "public, max-age=31536000, immutable");
```

| Function | Description |
|---|---|
| `cwist_error_t cwist_app_static(cwist_app *app, const char *url_prefix, const char *directory)` | Mount `directory` at `url_prefix`. |
| `cwist_error_t cwist_app_static_with_cache(cwist_app *app, const char *url_prefix, const char *directory, const char *cache_control)` | Same with a `Cache-Control` value (`NULL` keeps the default). |
| `void cwist_app_set_max_memspace(cwist_app *app, size_t size)` | Capacity of the in-memory file pool. |

Files are loaded into a fixed memory pool and served by pointer (no copy per
request). A watcher thread reloads changed files; replaced buffers are
retired after a grace period through libttak's epoch reclamation, so a
request still sending the old content is never left with freed memory. Paths
are normalized and directory traversal is rejected. Responses carry a
precomputed ETag and Last-Modified and use the MIME table of
`cwist_http_response_send_file()`.

## Content-hashed assets

*Header:* `<cwist/sys/app/assets.h>`

```c
cwist_app_asset_add(app, "css/app.css", css, css_len, NULL);   /* content type from the extension */
cwist_app_asset_add_file(app, "js/app.js", "./dist/app.js", NULL);

/* in a page layout: */
const char *href = cwist_app_asset_url(app, "css/app.css");
/* "/assets/css/app.3f2a9c1d0b7e6a54.css" */
```

The URL embeds the first 16 hex digits of the content's SHA-256 before the last
extension, so changed content gets a new URL and unchanged content keeps its
URL across restarts and workers. Hashed URLs get the immutable cache policy,
an ETag and `304` answers to a matching `If-None-Match`. The logical name is
also served (`/assets/css/app.css`) with `Cache-Control: no-cache` for tools
that cannot know the hash.

| Function | Description |
|---|---|
| `cwist_error_t cwist_app_asset_prefix(struct cwist_app *app, const char *url_prefix)` | Change the prefix (default `/assets`) before the first asset is added. |
| `cwist_error_t cwist_app_asset_add(app, name, data, len, content_type)` | Register an asset from memory (copied). Adding a name again with different content publishes a new hashed URL; the old one keeps working until the app is destroyed. |
| `cwist_error_t cwist_app_asset_add_file(app, name, path, content_type)` | Register an asset read once from a file. |
| `const char *cwist_app_asset_url(struct cwist_app *app, const char *name)` | Hashed URL of the newest asset with that name (owned by the app), or `NULL`. |

Names use ASCII letters, digits, `.`, `-`, `_`, `~` and `/`-separated
segments without empty, `.` or `..` segments. Register assets before
`cwist_app_listen()`: forked workers only see what existed when they forked.

A typical use is bundling the stylesheets produced by the CSS composer and
component scopes (`cwist_css_bundle()`); see [HTML Components](HTML-Components).
