# Architecture

The file-by-file map is in [MODULE_MAP.md](../MODULE_MAP.md).

## Design

- Strings are sequences of code points, so the state machine of the standard maps one to one onto Tigr code. The parser works on the code point list and builds each serialized component once.
- The Unicode tables (UTS 46 mapping, canonical decompositions, combining classes, joining types, bidi classes, marks; Unicode 18.0.0) are generated from the Unicode Character Database by `tests/tools/gen_uts46/gen_uts46.go` into `url/_uts46_data.tg`. They are parsed lazily, on first use of a non-ASCII code point, so ASCII-only programs do not pay for parsing them.
- Two resolution algorithms are offered because they differ on purpose: `parse(ref, base)` is the WHATWG algorithm and `resolve_rfc3986` is the strict RFC 3986 section 5.2 algorithm.
- Failure is a value (`ok == False`), not an exception.
- Unlike Rust `url`, there are no setters. Unlike Go `net/url`, the parser is the WHATWG one used by browsers, not the RFC 3986 one.

## Origin and licences

Implemented from the specifications: [WHATWG URL Standard](https://url.spec.whatwg.org/), [RFC 3986](https://www.rfc-editor.org/rfc/rfc3986), [RFC 3492](https://www.rfc-editor.org/rfc/rfc3492), [UTS #46](https://www.unicode.org/reports/tr46/), RFC 5892 and RFC 5893.

Rust `url` 2.5.9 / `idna` 1.1.0 (MIT or Apache-2.0, <https://github.com/servo/rust-url>) and Go `net/url` and `golang.org/x/net/idna` v0.65.0 (BSD-3-Clause) were used only to produce golden vectors; none of their code is copied.

| Material | Licence |
| --- | --- |
| Module code | [MIT](../LICENSE-MIT) or [Apache-2.0](../LICENSE-APACHE) |
| Unicode data | [Unicode License v3](../LICENSE-UNICODE) |
| web-platform-tests data used in tests | [BSD-3-Clause](../LICENSE-WPT.md) |
