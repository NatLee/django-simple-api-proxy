<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/NatLee/django-simple-api-proxy/main/docs/images/hero-dark.webp">
    <img src="https://raw.githubusercontent.com/NatLee/django-simple-api-proxy/main/docs/images/hero-light.webp" width="880" alt="A client sends GET /my_test_route/items/7 to your Django site. APIProxy on your site maps /my_test_route/ to /get/ and sends GET /get/items/7 on to the target site, https://httpbin.org. The reply comes back the same way. Pass-through mode, the default since 2.0, passes the method, path, query, headers, any body, and the reply's status, headers, cookies, body and redirects through as they are. JSON mode, PROXY_PASS_THROUGH = False, is the 1.x behaviour: JSON in, JSON out, adds the caller's username and always answers HTTP 200.">
  </picture>
</p>

<p align="center">
  <a href="https://github.com/NatLee/django-simple-api-proxy/actions/workflows/test.yml"><img src="https://github.com/NatLee/django-simple-api-proxy/actions/workflows/test.yml/badge.svg" alt="Test"></a>
  <a href="https://pypi.org/project/django-simple-api-proxy/"><img src="https://img.shields.io/pypi/v/django-simple-api-proxy" alt="PyPI"></a>
  <a href="https://github.com/NatLee/django-simple-api-proxy/blob/main/docs/development.md#supported-versions"><img src="https://img.shields.io/pypi/pyversions/django-simple-api-proxy" alt="Python"></a>
  <a href="https://github.com/NatLee/django-simple-api-proxy/blob/main/docs/development.md#supported-versions"><img src="https://img.shields.io/pypi/frameworkversions/django/django-simple-api-proxy?label=django" alt="Django"></a>
  <a href="https://github.com/NatLee/django-simple-api-proxy/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="License: MIT"></a>
</p>

Django Simple API Proxy turns one route of your Django site into a door to another server. A request that comes in at `/my_test_route/…` goes out to the server you point it at, and the answer comes back the same way, so your browser code, apps and users only ever talk to your site.

Handy when the other server has no CORS headers, needs an API key you don't want in the browser, or should only be reachable for people logged in to your site.

- **Everything goes through as it is**: method, path, query string, headers and body (JSON, forms, files, anything); status code, headers, cookies and body come back.
- **Redirects stay on your site**: they come back pointed at your route.
- **Your login in front**: the proxy is a [Django REST framework](https://www.django-rest-framework.org/) view, so that takes two lines.
- **Yours to change**: subclass it to add an API key, drop cookies or reshape the reply.
- **Mistakes caught early**: `manage.py check` tells you which setting is missing or can't work.

> **Upgrading from 1.x?** 2.0 passes the other server's answers through as they are, status codes and errors included. One setting keeps the old JSON-in, JSON-out behaviour: see [Upgrading to 2.0](https://github.com/NatLee/django-simple-api-proxy/blob/main/docs/upgrading.md).

## Installation

```bash
pip install django-simple-api-proxy
```

## Quick start

1. Add Django REST framework and the proxy to `INSTALLED_APPS` in `settings.py`:

   ```py
   INSTALLED_APPS = [
       ...,
       'rest_framework',
       'django_simple_api_proxy',
   ]
   ```

   Don't skip `rest_framework`: without it, the error pages Django REST framework shows to browsers (for example a 403 from a permission class) fail and turn into a 500.

2. Say where requests go, also in `settings.py`:

   ```py
   TARGET_API_URL = 'https://httpbin.org'
   PROXY_ROUTE_PATH = 'my_test_route'
   PROXY_TARGET_PATH = 'get'
   ```

   Now `/my_test_route/…` on your site maps to `https://httpbin.org/get/…`.

3. Send that route to the proxy in your project's `urls.py`:

   ```py
   from django.conf import settings
   from django.urls import include, path

   urlpatterns += [
       path(settings.PROXY_ROUTE_PATH, include('django_simple_api_proxy.urls')),
   ]
   ```

4. Start the server and send your first proxied request:

   ```bash
   python manage.py runserver
   curl "http://127.0.0.1:8000/my_test_route?q=django"
   ```

   httpbin answers with what it received (formatted, and without `headers` and `origin`):

   ```json
   {
     "args": {"q": "django"},
     "url": "https://httpbin.org/get?q=django"
   }
   ```

   A path the other server doesn't know gets its own 404:

   ```bash
   curl -i "http://127.0.0.1:8000/my_test_route/nope"
   # HTTP/1.1 404 Not Found
   # content-type: text/html
   # ...
   ```

   The same goes for `/my_test_route/` with a slash: it maps to `/get/`, which httpbin doesn't have. The proxy keeps your trailing slash, because the other server may care.

## Put your login in front, keep the API key on the server

```py
from django.conf import settings
from rest_framework.authentication import SessionAuthentication
from rest_framework.permissions import IsAuthenticated

from django_simple_api_proxy.views import APIProxy


class MembersOnlyProxy(APIProxy):
    # Anyone not logged in gets a 403, and nothing is forwarded.
    authentication_classes = [SessionAuthentication]
    permission_classes = [IsAuthenticated]

    def upstream_headers(self, request):
        headers = super().upstream_headers(request)
        headers.pop("Cookie", None)  # your session cookie stays here
        headers["X-Api-Key"] = settings.UPSTREAM_API_KEY
        return headers
```

Without a subclass like this, anyone who can reach the route can use the proxy, and the client's cookies and `Authorization` header are sent on too. [Customising](https://github.com/NatLee/django-simple-api-proxy/blob/main/docs/configuration.md#customising) shows how to route to your class, and everything else it can change.

## Documentation

| Document | What's in it |
|---|---|
| [Configuration](https://github.com/NatLee/django-simple-api-proxy/blob/main/docs/configuration.md) | Settings and their checks, customising with a subclass, logging |
| [What goes through](https://github.com/NatLee/django-simple-api-proxy/blob/main/docs/forwarding.md) | Worked examples with httpbin, and the exact rules for headers, bodies, redirects and failures |
| [JSON mode](https://github.com/NatLee/django-simple-api-proxy/blob/main/docs/json-mode.md) | The 1.x behaviour, and its known limitations |
| [Upgrading to 2.0](https://github.com/NatLee/django-simple-api-proxy/blob/main/docs/upgrading.md) | What changes for your clients and subclasses |
| [Development](https://github.com/NatLee/django-simple-api-proxy/blob/main/docs/development.md) | Supported Python and Django versions, tests, the example project |

## License

[MIT](https://github.com/NatLee/django-simple-api-proxy/blob/main/LICENSE)
