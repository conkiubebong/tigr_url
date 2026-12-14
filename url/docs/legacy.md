# Legacy API and 0.2.0 changes

The 0.1.x names all still exist and are built on the new parser: `parse_url`, `UrlParts`, `resolve_url`, `encode_component`, `encode_query` and `QueryPair`. New code that needs the full record should use [`parse`](parsing.md). The two encoders are described in [Encoding and query strings](encoding-and-query.md#bounded-component-encoding).

```tigr
from url import parse_url, resolve_url

p = parse_url("https://localhost:8443/api/items?a=1#top")
print(p.scheme, p.host, p.port)   # https localhost 8443
print(p.path, p.query, p.fragment)  # /api/items a=1 top
print(parse_url("file:///tmp/a").scheme == "")          # True
print(resolve_url("http://a/b/c/d;p?q", "../g"))        # http://a/b/g
print(resolve_url("http://a/b/c/d;p?q", "g:h") == "")   # True
```

| API | Behavior |
| --- | --- |
| `parse_url(source, max_bytes=8192) -> UrlParts` | Absolute HTTP(S) URL with a host. An empty `scheme` means invalid input or over the UTF-8 byte budget. |
| `UrlParts` | Fields `scheme username password host port path query fragment has_query has_fragment`. `port` is 0 when omitted or equal to the scheme default, and also for an explicit port 0. |
| `resolve_url(base, reference, max_bytes=8192) -> str` | Both inputs and the result must fit the budget, and base and result must be HTTP(S); otherwise `""`. |

## Breaking changes in 0.2.0

The names stayed, but behavior changed because 0.1.x implemented a stricter ad-hoc subset.

- `parse_url` and `resolve_url` now use the WHATWG parser. They accept userinfo (new fields `UrlParts.username` and `password`), Unicode and percent-encoded hosts (returned as lowercase ASCII/Punycode), backslashes as slashes, an empty port, stray `%` in paths, and `http:g`-style references.
- Hosts are lowercased, IPv6 is compressed (`[::ffff:192.0.2.1]` becomes `[::ffff:c000:201]`), numeric IPv4 forms are normalized and `%2e` dot segments are removed.
- `UrlParts.port` is 0 when the port is omitted or equal to the scheme default; before, an explicit default port was kept.
- Migration: if you stored raw hosts, lowercase them before comparing with `parse_url(x).host`. Use `parse(x)` for the full record.
