# Tests and performance

Tests live in the repository and are not part of the installed package. Run from the repository root:

```sh
powershell -NoProfile -ExecutionPolicy Bypass -File tests/run_tests.ps1 -Daomai path\to\daomai.exe
```

## Results

With DaoMai 0.2.7, interpreter, `--strict`, Windows x64:

| Test | Result |
| --- | --- |
| `tests/wpt_probe.tg`: web-platform-tests `urltestdata.json` (985 cases) | 985 / 985 |
| same inputs against the Rust `url` 2.5.9 crate (`tests/tools/rust_golden`) | 926 / 985 agree; the 59 differences are cases where the crate departs from the web-platform-tests expectations (file URLs, empty-host references, opaque-path trailing spaces, `xn--` leniency) |
| `tests/idna_probe.tg`: WPT `toascii.json` and `IdnaTestV2.json` (2760 cases) | 2759 / 2760 |
| `tests/api_probe.tg`: percent sets, form encoding, hosts, URL records, RFC 3492 vectors, Go `x/net/idna` (24 domains) | all pass, 24 / 24 |
| `tests/rfc3986_probe.tg`: RFC 3986 section 5.4 plus Go `net/url` `ResolveReference` | all pass; 55 cases equal, 1 rejected by Go, 2 where Go drops an empty fragment |
| `tests/legacy_probe.tg`: the 0.1.x probe, updated for [the 0.2.0 changes](legacy.md#breaking-changes-in-020) | pass |

The one IDNA miss is listed under [known differences](troubleshooting.md#known-differences-from-the-standard).

Cases where Go deviates from RFC 3986 were removed from the differential list: `//` and `///x` references (empty authority), uppercase schemes, and an empty reference or `#` when the base has a fragment.

## Golden data

The tools in `tests/tools` regenerate it (Go 1.27 and Rust 1.9x were used): `gen_wpt.go`, `rust_golden`, `gen_rfc3986.go`, `gen_idna.go` (needs `golang.org/x/net`), `gen_idna_wpt.go` and `gen_uts46/gen_uts46.go`.

## Performance

`tests/benchmarks/bench_parse.tg` parses 4000 URLs, a mix of five (180000 bytes in total).

```sh
daomai build tests/benchmarks/bench_parse.tg -o bench.exe --path .
```

Measured with DaoMai 0.2.7 on one Windows x64 machine:

| Run | Time |
| --- | --- |
| Native build, 4000 URLs | about 0.11 s |
| Native build, same loop raised to 40000 URLs (1.8 MB) | about 1.1 s |
| Interpreter (`daomai run`), 4000 URLs, including start-up | about 2 s |

The first use of a non-ASCII domain adds the one-time load of the Unicode tables.
