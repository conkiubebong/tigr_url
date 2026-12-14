# URL parsing

`parse` is the basic URL parser of the [WHATWG URL Standard](https://url.spec.whatwg.org/), the one browsers use.

## Parse and inspect

```tigr
from url import parse

u = parse("https://user:secret@Example.com:8443/a/b?q=1#top")
assert u.ok
print(u.scheme, u.host, u.port)     # https example.com 8443
print(u.username, u.password)       # user secret
print(u.pathname(), u.query)        # /a/b q=1
print(u.search(), u.hash())         # ?q=1 #top
print(u.origin())                   # https://example.com:8443

bad = parse("http://exa mple.com/")
print(bad.ok, bad.error)            # False invalid host
```

Failure is a value, not an exception: check `ok`. `error` is one of `invalid base URL`, `relative URL without a base`, `empty host`, `invalid host`, `invalid port` or `port out of range`.

Leading and trailing control characters and spaces are stripped, and tabs and newlines are removed anywhere in the input.

## Resolve against a base

`parse(source, base="")` takes the base as a string. `parse_against(source, base_url)` takes an already parsed `Url`, which avoids parsing the same base again; pass only a record whose `ok` is True.

```tigr
from url import parse, parse_against

print(parse("../x?y", "http://h/a/b/c").href())   # http://h/a/x?y

base = parse("http://h/a/b/c")
assert base.ok
print(parse_against("d", base).href())            # http://h/a/b/d
print(parse_against("//other/p", base).href())    # http://other/p
```

This is the WHATWG algorithm: backslashes count as slashes in special schemes, `http:g` is relative to an `http` base, and `%2e` is a dot segment. For the strict RFC algorithm see [RFC 3986](rfc3986.md).

## The `Url` record

| Field | Meaning |
| --- | --- |
| `ok`, `error` | Parse result |
| `scheme` | Lowercase, without the colon |
| `username`, `password` | Percent-encoded credentials, `""` when absent |
| `host`, `has_host` | Serialized host (IPv6 in brackets); `has_host` separates no host from an empty host |
| `port` | -1 when absent or equal to the scheme default |
| `path` | `list[str]` of segments |
| `opaque`, `opaque_path` | Set for URLs such as `mailto:` whose path is one opaque string |
| `query`, `has_query` | Query without `?` |
| `fragment`, `has_fragment` | Fragment without `#` |

| Method | Returns |
| --- | --- |
| `href()` | The serialized URL |
| `origin()` | `scheme://host[:port]` for http, https, ws, wss and ftp; the inner origin for a `blob:` URL wrapping http or https; otherwise `"null"` |
| `protocol()` | Scheme plus `:` |
| `host_with_port()` | Host plus `:port` when `port` is set |
| `port_str()` | Port as text, or `""` |
| `pathname()` | Serialized path |
| `search()`, `hash()` | Query with `?` and fragment with `#`, or `""` when empty or absent |
| `has_credentials()` | True when a username or password is set |
| `is_special()` | True for http, https, ws, wss, ftp and file |

The method names follow the field names of the web-platform-tests URL data.

## Schemes

`is_special_scheme(scheme)` reports whether the standard treats a scheme as special. `default_port(scheme)` gives 80 for `http` and `ws`, 443 for `https` and `wss`, 21 for `ftp`, and -1 otherwise.

```tigr
from url import default_port, is_special_scheme

print(default_port("wss"), default_port("file"))              # 443 -1
print(is_special_scheme("file"), is_special_scheme("data"))   # True False
```

There are no setters: to change a URL, build a new string and parse it.
