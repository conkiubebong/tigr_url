# tigr-url

URLs for Tigr: the WHATWG URL Standard parser and serializer, RFC 3986 reference resolution, percent-encoding sets, IDNA (UTS 46) with Punycode, and query strings. Pure Tigr, no dependencies. Verified on Windows x64.

## Install

```sh
daomai install tigr-url
```

## Quick start

```tigr
from url import parse

u = parse("HTTPS://User@Bücher.Example:443/a/./b/../c d?x=1#top")
assert u.ok
print(u.href())        # https://User@xn--bcher-kva.example/a/c%20d?x=1#top
print(u.host, u.port)  # xn--bcher-kva.example -1  (443 is the default port)
```

## Imports

| Import | Gives | Docs |
| --- | --- | --- |
| `url` | URL parsing and resolution | [URL parsing](url/docs/parsing.md), [RFC 3986](url/docs/rfc3986.md) |
| `url` | Hosts, IPv4, IPv6, IDNA, Punycode | [Hosts and IDNA](url/docs/hosts-and-idna.md) |
| `url` | Percent-encoding and query strings | [Encoding and query strings](url/docs/encoding-and-query.md) |
| `url` | The 0.1.x bounded HTTP(S) API | [Legacy API and 0.2.0 changes](url/docs/legacy.md) |

Full index: [url/docs/README.md](url/docs/README.md). Licence: [MIT](url/LICENSE-MIT) or [Apache-2.0](url/LICENSE-APACHE); Unicode data and test data have [their own notices](url/docs/architecture.md#origin-and-licences).
