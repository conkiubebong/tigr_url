# Hosts and IDNA

## Domain names

```tigr
from url import domain_to_ascii, domain_to_unicode, punycode_decode, punycode_encode

print(domain_to_ascii("日本語。jp"))              # xn--wgv71a119e.jp
print(domain_to_unicode("xn--bcher-kva.example"))  # bücher.example
print(punycode_encode("bücher"))                   # bcher-kva
print(punycode_decode("bcher-kva"))                # bücher
print(domain_to_ascii("a_b.example"))              # a_b.example
print(domain_to_ascii("a_b.example", True) == "")  # True
```

| API | Behavior |
| --- | --- |
| `domain_to_ascii(domain, be_strict=False)` | UTS 46 ToASCII, non-transitional, with bidi and joiner checks and no hyphen checks. Returns `""` on failure. |
| `domain_to_unicode(domain)` | Maps, normalizes and decodes each valid `xn--` label; an invalid one stays as it is. Returns `""` if a code point is disallowed. |
| `punycode_encode(label)`, `punycode_decode(encoded)` | [RFC 3492](https://www.rfc-editor.org/rfc/rfc3492), one label, without the `xn--` prefix. `""` on overflow or malformed input. |

`be_strict=True` adds the STD3 ASCII rules (only letters, digits and `-` in labels, no leading or trailing `-`) and the DNS limits of 63 characters per label and 253 in total. Without it, `domain_to_ascii` can return characters that are not allowed in a URL host, such as a space; `parse_host` and `parse` reject those.

`domain_to_ascii` passes an ASCII `xn--` label through without decoding or validating it.

## Hosts and addresses

```tigr
from url import ends_in_number, parse_host, parse_ipv4, parse_ipv6, serialize_ipv4, serialize_ipv6

print(serialize_ipv4(parse_ipv4("0x7f.1")))              # 127.0.0.1
print(serialize_ipv6(parse_ipv6("2001:0db8:0:0:0:0:0:1")))  # 2001:db8::1
print(len(parse_ipv6("1::2::3")))                        # 0

ok, host = parse_host("[::1]", False)
print(ok, host)                                          # True [::1]
ok, host = parse_host("EXAMPLE.com", False)
print(ok, host)                                          # True example.com
print(ends_in_number("foo.0x1"))                         # True
```

| API | Behavior |
| --- | --- |
| `parse_host(text, is_opaque) -> tuple[bool, str]` | The host parser of the URL Standard; returns `(ok, serialized host)`. Pass `is_opaque=True` for non-special schemes. IPv6 keeps its brackets. |
| `parse_ipv4(text) -> list[int]` | Four octets, or `[]`. Accepts decimal, `0x` hex and leading-zero octal parts, one to four of them. |
| `parse_ipv6(text) -> list[int]` | Eight 16-bit pieces, or `[]`. No brackets. |
| `serialize_ipv4(octets)`, `serialize_ipv6(pieces)` | Text form. Pass only a successful parse result, not `[]`. |
| `ends_in_number(text)` | True when the last label looks like an IPv4 number, so the host must parse as IPv4. |
