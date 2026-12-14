# Troubleshooting

| Symptom | Cause and fix |
| --- | --- |
| `ok` is False with `relative URL without a base` | The input has no scheme. Pass a base: `parse("/p", "http://h/")`. |
| `port` is -1 although the input had `:443` | Default ports are dropped. Use `default_port(u.scheme)` when `port` is -1. |
| `parse_url(...).scheme` is `""` | Invalid input, a non-HTTP(S) scheme, no host, or longer than `max_bytes`. `parse` gives the reason in `error`. |
| `resolve_url` returns `""` | Base or result is not HTTP(S), or something exceeds `max_bytes`. |
| `resolve_rfc3986` returns `""` | The base has no scheme. |
| `http:g` resolves differently in two functions | Expected; see [RFC 3986 or WHATWG](rfc3986.md#rfc-3986-or-whatwg). |
| `form_urldecode` gives a key starting with `?` | Pass `u.query`, not `u.search()`. |
| `encode_component` or `encode_query` returns `""` | The output exceeds `max_bytes`, or the input has a control character. |
| A non-ASCII domain is slower the first time | The Unicode tables are parsed on first use. |

## Known differences from the standard

- `xn--a.ß` (a Punycode label that decodes to U+0080) is accepted, while web-platform-tests expects failure.
- The Arabic ZWNJ context uses Joining_Type, but the full ContextO rules are not applied.
