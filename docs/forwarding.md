[Back to the README](../README.md)

# What goes through

Point the route at the whole server with `PROXY_TARGET_PATH = ''`; the examples below use httpbin that way.

Status codes, reason phrases, content types and headers come back as they are. Here httpbin's teapot, with its own `418 Unknown` (your site's `Date`, `Server` and security headers left out):

```bash
curl -i http://127.0.0.1:8000/my_test_route/status/418
```

```http
HTTP/1.1 418 Unknown
access-control-allow-credentials: true
access-control-allow-origin: *
access-control-expose-headers: Retry-After, RateLimit, RateLimit-Policy
x-content-type-options: nosniff
x-more-info: http://tools.ietf.org/html/rfc2324
Content-Length: 135


    -=[ teapot ]=-

       _...._
     .'  _ _ `.
    | ."` ^ `". _,
    \_;`"---"`|//
      |       ;/
      \_     _/
        `"""`
```

Any method, query string, header and body goes the other way. httpbin shows what it got (trimmed):

```bash
printf 'hello\n' > hello.txt
curl "http://127.0.0.1:8000/my_test_route/anything/items?a=1&a=2" -X PUT \
     -H "X-Hello: world" -F "note=hi" -F "file=@hello.txt"
```

```json
{
  "args": {"a": ["1", "2"]},
  "files": {"file": "hello\n"},
  "form": {"note": "hi"},
  "headers": {
    "Content-Type": "multipart/form-data; boundary=------------------------O3Q6yIpVNGhVzhwQ2ShfTu",
    "X-Hello": "world",
    ...
  },
  "method": "PUT",
  "url": "https://httpbin.org/anything/items?a=1&a=2"
}
```

Binary replies and cookies come back too:

```bash
curl -s -o duck.png -w '%{http_code} %{content_type} %{size_download} bytes\n' \
     http://127.0.0.1:8000/my_test_route/image/png
# 200 image/png 8090 bytes

curl -i "http://127.0.0.1:8000/my_test_route/response-headers?X-Powered-By=httpbin&Set-Cookie=flavour%3Doatmeal"
# HTTP/1.1 200 OK
# content-type: application/json
# x-powered-by: httpbin
# Set-Cookie: flavour=oatmeal
# ...
```

Redirects go back to the client. A `Location` on the other server is rewritten to go through your route, and the cookies on the redirect come along, so a client that follows it stays on your site:

```bash
curl -i "http://127.0.0.1:8000/my_test_route/cookies/set?flavour=oatmeal"
# HTTP/1.1 302 Found
# Location: /my_test_route/cookies        (httpbin said /cookies)
# Set-Cookie: flavour=oatmeal; Path=/
# ...

curl -L -c jar.txt -b jar.txt "http://127.0.0.1:8000/my_test_route/cookies/set?flavour=oatmeal"
# {"cookies": {"flavour": "oatmeal"}}
```

## How requests are forwarded

| | Pass-through mode (default) | JSON mode (`PROXY_PASS_THROUGH = False`) |
|---|---|---|
| Methods | `GET`, `POST`, `PUT`, `PATCH`, `DELETE`, `HEAD`, `OPTIONS`, each as itself | `GET`, `POST`, `PUT`, `PATCH`, `DELETE`. `HEAD` goes as `GET`; Django REST framework answers `OPTIONS` |
| Path | the route swapped, the rest kept exactly, trailing slash too | the route swapped for `PROXY_TARGET_PATH`, trailing slash dropped |
| Query string | every method, exactly as sent | `GET` only, plus `username` |
| Request headers | the client's, see below | none: requests' defaults |
| Request body | any body, byte for byte | a JSON object, plus `username` |
| Reply status | the other server's | always 200 |
| Reply headers | the other server's, see below | none from the other server: `Content-Type: application/json` |
| Reply body | byte for byte, decompressed | the JSON, encoded again |
| Redirects | handed to the client, `Location` pointed at your route | followed on your server |
| On failure | 502 (can't reach it) or 504 (no answer in time) with `{"status": "error"}` | 200 with `{"status": "error"}` |

Both modes:

- **Login**: the proxy is a Django REST framework view, so `authentication_classes` and `permission_classes` work in both modes, and a refused request is never forwarded.
- **TLS and timeout**: the other server's certificate is checked, and it has 180 seconds to answer. Override `send_request` to change either.
- **Other methods** (`TRACE`, …) get `405 Method Not Allowed` and are not forwarded.
- **Logs**: each request is logged at `DEBUG` level, failures at `ERROR` level with the reason and the traceback. The proxy's own log lines never hold bodies or header values. See [Logging](configuration.md#logging).

Pass-through mode:

- **Request headers**: all the client sends, cookies and `Authorization` included, except the ones that only describe one connection (`Connection` and the headers it names, `Keep-Alive`, `Proxy-Authorization`, `TE`, `Trailer`, `Transfer-Encoding`, `Upgrade`) and the ones requests sets itself (`Host`, `Content-Length`, `Accept-Encoding`, `Expect`). The proxy adds nothing of its own (no `username`, no `X-Forwarded-For`); requests only fills in `User-Agent` and `Accept` when the client sent none.
- **Reply headers**: all the other server sends, every `Set-Cookie` included, except the per-connection ones, `Content-Encoding` and `Content-Length` (requests has already decompressed the body), and `Date` and `Server` (your web server sets its own).
- **Redirects** (301, 302, 303, 307, 308) and other replies with a `Location` (such as 201) come back with it rewritten:
  - an address on the other server under `PROXY_TARGET_PATH` goes through your route: with the quick start settings, `https://httpbin.org/get/next` and `/get/next` both become `/my_test_route/next`;
  - a relative one (`next`, `../list`, `?page=2`) stays as it is, because it already resolves against your route;
  - an address on another host stays as it is, and one on the other server outside `PROXY_TARGET_PATH` becomes absolute, so it still leads there.
- **Bodies are read into memory**, in both directions. Django refuses request bodies over [`DATA_UPLOAD_MAX_MEMORY_SIZE`](https://docs.djangoproject.com/en/stable/ref/settings/#data-upload-max-memory-size) (2.5 MB by default) with a 400; raise it for bigger uploads. Streams (server-sent events, WebSockets) don't go through.
- **Bodies and cookies are not rewritten**: links in HTML still point at the other server, and a cookie's `Path` and `Domain` stay as the other server set them.
