### Detecting cookie-based HTTP sessions

The **OWTF MiTM** proxy already process the cookies recieved in the *HTTP* responses to form a single `CookieString` (for previous implementations).

The previous implementation included a custom `Cookie` parser which was working. This has been replaced by another custom implementation of the **python**'s `Cookie.py` module. It is used for parsing and
rendering `Cookie:` request headers and `Set-Cookie:` response headers, but it also exposes a convenient **API** for creating and modifying cookies.


Right now, by default it captures all but the `BLACKLIST_COOKIES` cookies. These are parsed into a list of `Cookie` objects. These are  basically dictionary objects, for e.g

```json
[{
    "attributes": {
        "Path": "/",
        "HttpOnly": true
    },
    "name": "ASP.NET_SessionId",
    "value": "jx0ydsvwqtfgqcufazwigiih"
}, {
    "attributes": {
        "Path": "/"
    },
    "name": "amSessionId",
    "value": "618174515"
}]
```

These are exposed by the **API** to dump them in a nice format in the *web interface*. This is particularly useful in *large pentests* where different *user-access levels* are explored (see **OWASP - Broken Authentication and Session management**)