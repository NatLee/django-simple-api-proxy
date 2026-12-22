[Back to the README](../README.md)

# Configuration

`pip install django-simple-api-proxy` also installs Django REST framework, [requests](https://requests.readthedocs.io/) and [loguru](https://github.com/Delgan/loguru).

## Settings

| Setting | Example | What it is |
|---|---|---|
| `TARGET_API_URL` | `'https://httpbin.org'` | The server requests go to, without a trailing slash. Required. |
| `PROXY_ROUTE_PATH` | `'my_test_route'` | The route on your site that is proxied. Required. |
| `PROXY_TARGET_PATH` | `'get'` | The path on that server the route maps to; `''` for the whole server. Required. |
| `PROXY_PASS_THROUGH` | `False` | `True` (the default since 2.0) passes everything through; `False` is the [JSON mode](json-mode.md#json-mode) of 1.x. Optional. |

The proxy reads them when Django loads your URLs. If `TARGET_API_URL` or `PROXY_TARGET_PATH` is missing, `manage.py check` and `runserver` stop and tell you what to add (a missing `PROXY_ROUTE_PATH` already stops them at the line of your `urls.py` that uses it):

```
django.core.exceptions.ImproperlyConfigured: django-simple-api-proxy needs TARGET_API_URL in your settings. Add to settings.py, for example:
    TARGET_API_URL = 'https://httpbin.org'  # the server requests are sent on to
```

They also warn, without stopping, about settings that can't work, such as a `TARGET_API_URL` without `https://`:

```
System check identified some issues:

WARNINGS:
?: (django_simple_api_proxy.W001) TARGET_API_URL does not start with http:// or https://, so no request can reach it.
	HINT: Write the full address, e.g. TARGET_API_URL = 'https://httpbin.org'.

System check identified 1 issue (0 silenced).
```

In JSON mode they also warn about slashes around the two paths, which build wrong URLs there (see [JSON mode](json-mode.md#json-mode)); pass-through mode trims those slashes itself. To silence a warning, add its id to `SILENCED_SYSTEM_CHECKS`.

With the [quick start](../README.md#quick-start) settings, paths map like this:

| Request to your site | Pass-through mode sends | JSON mode sends |
|---|---|---|
| `/my_test_route` or `/my_test_route/` | `https://httpbin.org/get` or `…/get/` | `https://httpbin.org/get` |
| `GET /my_test_route/items/42/?a=1` | `https://httpbin.org/get/items/42/?a=1` | `https://httpbin.org/get/items/42?a=1&username=%23anonymous` |

## Customising

Subclass `APIProxy`. This one only lets logged-in users through, keeps your site's own credentials on your site, and adds an API key on the server, so the key never reaches the browser:

```py
from django.conf import settings
from rest_framework.authentication import SessionAuthentication
from rest_framework.permissions import IsAuthenticated
from rest_framework_simplejwt.authentication import JWTAuthentication

from django_simple_api_proxy.views import APIProxy


class MyAPIProxy(APIProxy):
    # Anyone not logged in gets a 403, and nothing is forwarded.
    authentication_classes = [SessionAuthentication, JWTAuthentication]
    permission_classes = [IsAuthenticated]

    def upstream_headers(self, request):
        headers = super().upstream_headers(request)
        headers.pop("Cookie", None)  # your session cookie stays here
        headers.pop("Authorization", None)  # and so does your JWT
        headers["X-Api-Key"] = settings.UPSTREAM_API_KEY
        headers["X-User"] = request.user.get_username()
        return headers
```

`JWTAuthentication` comes from a separate package: `pip install djangorestframework-simplejwt`. With `SessionAuthentication`, Django REST framework also checks the CSRF token on `POST`, `PUT`, `PATCH` and `DELETE` from logged-in browsers.

Then route `PROXY_ROUTE_PATH` to your class in `urls.py`, instead of including `django_simple_api_proxy.urls`:

```py
from django.conf import settings
from django.urls import path

from .views import MyAPIProxy  # wherever you defined it

urlpatterns += [
    path(settings.PROXY_ROUTE_PATH, MyAPIProxy.as_view(), {"resource": ""}),
    path(settings.PROXY_ROUTE_PATH + "<path:resource>", MyAPIProxy.as_view()),
]
```

A logged-in request with a cookie and a JWT, to httpbin's `/headers` (with `PROXY_TARGET_PATH = ''` and `UPSTREAM_API_KEY = 'demo-key'`):

```bash
curl -H "Authorization: Bearer $TOKEN" -H "Cookie: sessionid=abc" \
     http://127.0.0.1:8000/my_test_route/headers
# {"headers": {"X-Api-Key": "demo-key", "X-User": "nat", ...}}   no Authorization, no Cookie
```

**Why drop `Cookie` and `Authorization`?** Pass-through mode sends the client's headers on as they are, cookies and `Authorization` included. That is what makes logins on the other server work through your site. But if your site uses them for its own login and the other server isn't yours, they would reach a third party, so drop them in `upstream_headers()` as above.

What a subclass can change:

| Override | By default | Override it to |
|---|---|---|
| `authentication_classes`, `permission_classes` | `[]`: no login, anyone can use the proxy | require a login, as above |
| `target_api_url`, `proxy_route_path`, `proxy_target_path` | the three settings | proxy a second server from another subclass |
| `pass_through` | `PROXY_PASS_THROUGH` (`True`) | switch the mode for one subclass |
| `upstream_headers(request)` | the client's headers | add an API key, drop cookies |
| `relay_response(upstream)` | copies status, headers, cookies and body | change the reply |
| `rewrite_location(request, location)` | points `Location` at your route, see [How requests are forwarded](forwarding.md#how-requests-are-forwarded) | map redirects differently |
| `send_request(method, url, params=None, data=None, json=None, timeout=180, verify=True, headers=None, allow_redirects=None)` | calls `requests.request` | change the timeout, reuse a session |
| `get`, `post`, `put`, `patch`, `delete`, `head`, `options` | forward the request | replace one method completely |
| `update_payload(request, params)`, `response(resp)` | JSON mode only, see [JSON mode](json-mode.md#json-mode) | |

If you override `send_request`, accept `**kwargs`: pass-through mode also passes `headers` and `allow_redirects=False` through it.

## Logging

The proxy logs through loguru: every request at `DEBUG` level, failures at `ERROR` level with the reason and the traceback. Request bodies are logged by size or field name only, never by value, and headers by name only. The `PUT` from [What goes through](forwarding.md#what-goes-through) logs this:

```log
2026-11-03 16:39:45.063 | DEBUG    | django_simple_api_proxy.pass_through:_forward:258 - Proxy PUT /my_test_route/anything/items
2026-11-03 16:39:45.064 | DEBUG    | django_simple_api_proxy.pass_through:get_proxy_path:135 - Upstream URL: https://httpbin.org/anything/items
2026-11-03 16:39:45.064 | DEBUG    | django_simple_api_proxy.pass_through:_forward:265 - Forwarding headers ['Accept', 'Content-Type', 'User-Agent', 'X-Hello'] and 306 bytes of body
2026-11-03 16:39:45.714 | DEBUG    | django_simple_api_proxy.pass_through:_forward:275 - API server answered 200 (application/json, 557 bytes)
```

and a `POST` of `{"user": "nat", "password": "hunter2"}` in JSON mode this:

```log
2026-11-03 16:40:00.380 | DEBUG    | django_simple_api_proxy.json_mode:_forward:171 - Proxy POST /my_test_route/
2026-11-03 16:40:00.383 | DEBUG    | django_simple_api_proxy.json_mode:preprocess_request_body:101 - JSON body fields: ['user', 'password']
2026-11-03 16:40:00.383 | DEBUG    | django_simple_api_proxy.json_mode:get_proxy_path:146 - Upstream URL: https://httpbin.org/anything
2026-11-03 16:40:00.383 | DEBUG    | django_simple_api_proxy.json_mode:update_payload:84 - Username: #anonymous
```

Unless you configure it, loguru prints all of this to stderr. Its default handler also prints the values of local variables in tracebacks (`diagnose=True`), so when a request fails, its body can still show up in the traceback. If bodies may hold passwords or tokens, turn the proxy's log off, or keep only `INFO` and up without the variable values:

```py
import sys

from loguru import logger

logger.disable("django_simple_api_proxy")  # no log from the proxy at all

# or
logger.remove()
logger.add(sys.stderr, level="INFO", diagnose=False)
```
