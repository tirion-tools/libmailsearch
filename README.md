# libmailsearch

Mail-aware full-text search built on [Tantivy](https://github.com/quickwit-oss/tantivy), split into three modules:

- **`mailsearch-core`** (Rust, `core/`): shared normalization (NFKC, diacritic/bidi stripping), positional CJK/SEA bigrams, Snowball stem expansion, index versioning, and CRC32 integrity verification pinned by shared test vectors (`tests/vectors/`).
- **`mailsearch`** (Rust, `reader/`): read-only search engine exposing a panic-safe C ABI (`reader/include/mailsearch.h`) with tiered ranking (`exact > prefix > stem > typo`), search-as-you-type, highlighting, people suggestions, and cancellation.
- **`mailsearch_query`** (C++20, `cpp/`): bounded, never-failing mail query parser supporting Gmail/Outlook/eM Client operators and natural-language dates (`"last march"`, `"3 weeks ago"`).

The library stores no message bodies and runs no SQL; it returns caller-assigned message IDs.

## Usage

Build the C ABI shared library with `--profile ffi` (`panic = "unwind"`). For the C++ query parser, `add_subdirectory(cpp)` and link `mailsearch_query`.

## Testing

```sh
tools/container.sh tools/gate.sh            # fmt, clippy, test, cpp, fuzz, audit
tools/container.sh tools/gate.sh test       # Rust unit + C ABI tests only
```

## Reference

See [`docs/reference.md`](docs/reference.md) for the full writer/reader/query APIs, index layout, pre-open CRC32 checksum checks, platform notes (Linux and Windows), and fuzz targets.

## Security and licence

Report security issues privately as described in [`SECURITY.md`](SECURITY.md). This repository is not accepting pull requests or issues at this time.

MIT ([`LICENSE`](LICENSE)). See [`THIRD-PARTY-NOTICES.md`](THIRD-PARTY-NOTICES.md).
