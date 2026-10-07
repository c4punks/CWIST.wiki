# Multipart Uploads

*Header:* `<cwist/net/http/multipart.h>`

An RFC 7578 `multipart/form-data` parser for file uploads and forms.

```c
#include <cwist/net/http/multipart.h>
#include <cwist/core/mem/alloc.h>

static void upload(cwist_http_request *req, cwist_http_response *res) {
    char *boundary = cwist_multipart_extract_boundary(
        cwist_http_header_get(req->headers, "Content-Type"));
    if (!boundary) { res->status_code = CWIST_HTTP_BAD_REQUEST; return; }

    cwist_multipart_result *form = cwist_multipart_parse(req->body->data, req->body->size, boundary);
    cwist_free(boundary);
    if (!form) { res->status_code = CWIST_HTTP_BAD_REQUEST; return; }

    for (cwist_multipart_field *f = form->fields; f; f = f->next) {
        if (f->filename) {
            /* f->data, f->data_len: file bytes; f->content_type may be NULL */
        } else {
            /* ordinary form field f->name */
        }
    }
    cwist_multipart_result_destroy(form);
}

cwist_app_post(app, "/upload", upload);
```

| Function | Description |
|---|---|
| `char *cwist_multipart_extract_boundary(const char *content_type)` | Boundary from a `Content-Type` value; free with `cwist_free()`. `NULL` if absent. |
| `cwist_multipart_result *cwist_multipart_parse(const char *body, size_t body_len, const char *boundary)` | Parse a body (binary-safe). `NULL` on malformed input or allocation failure. |
| `void cwist_multipart_result_destroy(cwist_multipart_result *result)` | Free the result (`NULL` is ignored). |

Each `cwist_multipart_field` has `name`, `filename` (`NULL` for non-file
fields), `content_type` (`NULL` if absent), `data`, `data_len` and `next`.

Request bodies are held in memory, so uploads are limited by
`CWIST_HTTP_MAX_BODY_SIZE` (10 MiB). Tutorial 15 has a complete example.
