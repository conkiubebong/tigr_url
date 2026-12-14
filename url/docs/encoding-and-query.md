# Encoding and query strings

## Percent-encoding sets

`percent_encode(text, set)` encodes the UTF-8 bytes of every character in the chosen set of the URL Standard.

```tigr
from url import SET_COMPONENT, SET_PATH, SET_USERINFO, in_set, percent_decode, percent_decode_bytes, percent_encode, utf8_decode_lossy

print(percent_encode("a b{c}", SET_PATH))       # a%20b%7Bc%7D
print(percent_encode("u:p@h", SET_USERINFO))    # u%3Ap%40h
print(percent_encode("a+b&c", SET_COMPONENT))   # a%2Bb%26c
print(percent_decode("%C3%A9%zz"))              # é%zz
print(percent_decode_bytes("%FF!"))             # [255, 33]
print(utf8_decode_lossy([104, 105]))            # hi
print(in_set(32, SET_PATH))                     # True
```

The sets are `SET_C0`, `SET_FRAGMENT`, `SET_QUERY`, `SET_SPECIAL_QUERY`, `SET_PATH`, `SET_USERINFO`, `SET_COMPONENT` and `SET_FORM`. All of them include C0 controls and every code point above U+007E. `%` itself is encoded only by `SET_COMPONENT` and `SET_FORM`.

`percent_decode` leaves malformed `%` sequences as they are and replaces invalid UTF-8 with U+FFFD. `percent_decode_bytes` returns the raw bytes; `utf8_decode_lossy` decodes such a list.

## Form data (application/x-www-form-urlencoded)

```tigr
from url import QueryPair, form_urldecode, form_urlencode, parse

def main() -> None:
    u = parse("http://h/?a=1&b=x+y%21")
    pairs = form_urldecode(u.query)
    for pair in pairs:
        print(pair.key + "=" + pair.value)
    # a=1
    # b=x y!

    out = [QueryPair("q", "a b&c")]
    print(form_urlencode(out))   # q=a+b%26c

main()
```

`form_urldecode` does not remove a leading `?`; pass `Url.query`, not `Url.search()`. It skips empty pieces, and a piece without `=` gets an empty value.

## Bounded component encoding

`encode_component` and `encode_query` keep only `A-Z a-z 0-9 - . _ ~` and write a space as `%20`. They limit the size of the output and return `""` when it does not fit.

```tigr
from url import QueryPair, encode_component, encode_query

print(encode_component("a b&c"))                                   # a%20b%26c
print(encode_query([QueryPair("q", "a b"), QueryPair("page", "2")]))  # q=a%20b&page=2
print(encode_component("abcdef", 5) == "")                         # True
```

Both default to `max_bytes=8192` and also return `""` for input containing a C0 control, DEL or a surrogate.
