# Templates

*Header:* `<cwist/core/template/template.h>`

A small text template engine that renders against a cJSON context.

```c
#include <cwist/core/template/template.h>

cJSON *ctx = cJSON_Parse("{\"title\":\"Posts\",\"user\":null,"
                         "\"posts\":[{\"t\":\"Hello\"},{\"t\":\"<b>World</b>\"}]}");
cwist_sstring *html = cwist_template_render(
    "<h1>{{ title | upper }}</h1>"
    "{% if not user %}<a href=/login>Log in</a>{% endif %}"
    "<ul>{% for p in posts %}<li>{{ p.t | escape }}</li>{% endfor %}</ul>", ctx);
if (html) {
    cwist_sstring_assign(res->body, html->data);
    cwist_sstring_destroy(html);
}
cJSON_Delete(ctx);
```

| Syntax | Meaning |
|---|---|
| `{{ key }}` | value of `key` (dotted paths such as `item.key` inside loops) |
| `{{ key \| upper }}`, `lower`, `escape`, `trim`, `length`, `default("n/a")` | filters |
| `{% if key %}...{% else %}...{% endif %}` | conditional (truthiness of the value) |
| `{% if not key %}...{% endif %}` | negated conditional |
| `{% for item in array %}...{% endfor %}` | loop over a JSON array |
| `{% include "partial.html" %}` | include another file |
| `{# comment #}` | ignored |

| Function | Description |
|---|---|
| `cwist_sstring *cwist_template_render(const char *template_str, const cJSON *context)` | Render a string; destroy the result with `cwist_sstring_destroy()`. `NULL` on failure. |
| `cwist_sstring *cwist_template_render_file(const char *file_path, const cJSON *context)` | Render a template file. |

Values are inserted as is; apply `escape` to anything that comes from users.
For component-based pages, see [HTML Components](HTML-Components).
