[Back to the README](../README.md)

# Upgrading to 2.0

2.0 makes pass-through the default. If you upgrade from 1.x and set nothing, your clients get the other server's answers as they are:

| | 1.x | 2.0 |
|---|---|---|
| Status code | always 200 | the other server's; 502 or 504 if it can't be reached in time |
| Failures | `{"status": "error"}` | the other server's own error reply |
| Reply | JSON only | any content type, with headers and cookies |
| `username` | added to the query string or JSON body | not added |
| Headers, forms, files, query strings on `POST` | dropped or refused | passed on |
| Trailing slash | dropped | kept |
| Redirects | followed on your server | handed to the client |

You are affected if your clients look for `{"status": "error"}` or count on HTTP 200, if the other server reads `username`, or if you subclass `APIProxy` and override `update_payload()`, `preprocess_request_body()` or `response()`. Those three only run in JSON mode, and `manage.py check` points out subclasses that still override them (`django_simple_api_proxy.W005`).

To keep the 1.x behaviour, add one line to `settings.py`:

```py
PROXY_PASS_THROUGH = False
```

or set `pass_through = False` on your subclass. Everything else (settings, URLs, method names) works as in 1.x.
