# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

## [0.5.2] - 2026-12-31

### Fixed

- Release archives no longer contain the absolute paths of the machine that built
  them (`go build -trimpath`), and `make verify-release` refuses an
  archive that does.
- Linux archives record `root:root` as the owner of every file. They named the
  account that built them.
- Built with Go 1.27.5, which `go.mod` now requires (it was 1.27.4). The
  published binaries were built with Go 1.27.4, whose standard library has
  GO-2026-7038, GO-2026-7049, GO-2026-7051 and GO-2026-7052.

## [0.5.1] - 2026-11-29

### Fixed

- The `get_usage` manual's recovery table had no row for `internal_error`,
  which a result that cannot be encoded answers since v0.5.0 (no result
  today can fail to); it has one now, and a test holds every code the
  server answers to a row of the table, not only to a mention.

## [0.5.0] - 2026-11-28

### Changed

- **The MCP tools run on the organization's tool-conventions module,
  nlink-jp/mcptool** (ADR-0002, organization ADR-031): arguments are decoded
  before a tool runs, errors are structured, and the server is run by
  mcptool's `serve.Run`. What a client sees:
  - **Errors are JSON with a code**: `{"code": …, "message": …, "details": …}`
    in place of plain text. An unknown or wrong-typed argument is
    `invalid_arguments` with the argument in `details.argument` (worded
    `unknown argument "…"` / `argument "…" must be …`); neither `ip` nor `ips`
    (`asn` nor `asns`) is `missing_argument` with `details.one_of`; the others
    are `no_database`, `database_error`, `no_token` and `update_failed`. The
    `get_usage` manual's recovery table is read by code.
  - Results are JSON on one line (no indentation), and `<`, `>` and `&` arrive
    unescaped (an AS name's `&` no longer arrives as `\u0026`). The values are
    the same.
  - With several problems in one call, the first one reported may change
    (unknown → missing → type).

### Fixed

- The argument-name check did not follow embedded structs, so an embedded
  field would have been refused as unknown (latent: no argument type embeds
  one). mcptool's registration promotes embedded fields.
- `lookup_asn` answered `"prefixes": null` for an ASN it did not find (or
  could not parse). It now answers `"prefixes": []`, as for a found one, so
  `prefixes` is always an array.

### Security

- A failed download (a refused connection, a timeout) in `update_db` and in
  `asn-lookup update` could print an error quoting the whole request URL,
  ipinfo token included — in the MCP tool's message and on the CLI's stderr.
  The error now names the redacted URL and the cause only; a cancellation
  still reads as one.

## [0.4.1] - 2026-11-28

### Fixed

- An `update_db` cancelled once its download had been read to the end still
  installed the new database. It now stops before installing, and the
  database stays as it was (found by the family-A review of the MCP
  migration).

## [0.4.0] - 2026-11-28

### Added

- **The MCP server speaks both eras of the protocol** (ADR-0001): the
  2026-07-28 revision, whose clients probe with `server/discover`, as well as
  the earlier `initialize` handshake (2025-11-25, 2025-06-18, 2024-11-05). The
  protocol layer is now the organization's shared module nlink-jp/mcp
  (organization ADR-030); the tools, their arguments and their results are
  unchanged.

### Changed

- Protocol details now follow the module:
  - `tools/list`, `tools/call` and unknown methods before `initialize` are
    refused with -32602 (an unknown method was -32601);
  - `arguments` that is not an object is refused with -32602 before reaching
    the tool;
  - a request with `"id":null`, or without `"jsonrpc":"2.0"`, gets -32600;
  - messages are read one per line (up to 16 MiB) instead of as a JSON stream;
  - a parse error or a batch no longer ends the server (a batch gets -32600);
  - a panic in a tool is answered -32603 and the server goes on (it crashed);
  - up to 256 calls wait behind a running one; more are refused with -32603
    "server busy";
  - `notifications/cancelled` now cancels the call (an `update_db` stopped
    midway leaves no partial file).

  Requests piped in are still all answered before the server exits at end of
  input.

### Fixed

- An argument spelt in another case (`{"ASN": ...}`, `"Limit"`) was accepted
  as the declared one; it is now refused by name.
- SIGTERM or SIGINT during `update_db` ended the server with a temporary
  `asndb-*.tmp` left beside the database; a signal now ends the server through
  its context and the file is removed.

## [0.3.2] - 2026-11-27

### Changed

- `make vuln` — and so `make package` — scans every platform in `PLATFORMS`,
  with the environment `build-all` builds each with. It scanned the host's
  build alone, so an advisory in a Linux- or Windows-only package could not
  stop a release.

### Fixed

- **`initialize` no longer echoes back whichever protocol version the client
  asks for.** The server answers with the requested revision only when it
  satisfies it (2025-11-25, 2025-06-18 or 2024-11-05), and with 2025-11-25
  otherwise, as the MCP lifecycle requires. A client asking for 2026-07-28 was
  told the server spoke it, while the server went on speaking the
  handshake-based protocol. 2025-03-26 is not offered: it requires accepting
  JSON-RPC batches, which this server does not.

## [0.3.1] - 2026-11-14

### Security

- **Rebuilt with Go 1.27.4, which `go.mod` now requires** (it was `go 1.25.0`).
  No code of the tool changed. v0.3.0 was built with Go 1.27.1; `govulncheck
  -mode binary` finds 10 standard-library advisories in its darwin-arm64
  binary, in `crypto/tls`, `crypto/x509`, `net/http` and `net/textproto`:
  GO-2026-6603, GO-2026-6605, GO-2026-6607, GO-2026-6608, GO-2026-6610,
  GO-2026-6611, GO-2026-6613, GO-2026-6617, GO-2026-6809, GO-2026-6859. All are
  fixed by Go 1.27.4. Binary mode shows that an affected function is linked
  into the binary, not that the tool calls it; each advisory is described at
  `https://pkg.go.dev/vuln/<ID>`.

### Changed

- `make package` runs `govulncheck ./...` first (`make vuln`) and stops on a
  finding, so a release cannot be built past one.

### Fixed

- **`make verify-release` now fails closed.** Its last block chained unzip, the
  packaged binary's `--version` and `spctl` with `&&` and ended the whole chain
  in `|| true`, so a zip that did not unpack or a binary that did not run exited
  0 and the upload proceeded. Each step is now judged on its own, the packaged
  binary's `--version` must contain the tag being released, and only the
  informational `spctl` line may be ignored. Matches the org template
  (CONVENTIONS.md §Code Signing → Verifying a release).
- **The Linux archives no longer carry macOS file metadata.** macOS `tar` wrote
  each bundled file's extended attributes (`com.apple.provenance`, and a Dropbox
  attribute where the tree is synced) into the `.tar.gz` twice: as AppleDouble
  `._` members, which GNU tar extracts as stray `._<name>` files beside the real
  ones, and as `LIBARCHIVE.xattr.*` / `SCHILY.xattr.*` pax headers, which it
  reports as unknown keywords. `make package` now archives with
  `COPYFILE_DISABLE=1 tar --no-xattrs`; each setting stops one of the two.
  Archives already published still carry them; the files themselves are
  unaffected.

### Internal

- `make verify-release` also judges each Linux archive: no AppleDouble or other
  macOS metadata members — listed with `--options 'tar:!mac-ext'`, because a
  plain macOS listing folds `._` members away — no extended attributes as pax
  headers, and exactly the canonical binary, `README.md` and `LICENSE`, compared
  in the C locale.
- The Linux-archive check in `make verify-release` reads each archive's pax
  headers with Python's `tarfile` instead of grepping the decompressed stream,
  which also matched file text that names the keywords (a bundled CHANGELOG,
  for one).

## [0.3.0] - 2026-09-21

### Changed

- **An MCP tool call carrying an argument the tool does not declare now fails
  instead of being quietly ignored.** This is a deliberate behaviour change,
  required by org ADR-021 §4. Until now a misspelt argument was dropped and the
  call ran without it, which was worst on `lookup_asn`: send `offest` instead
  of `offset` and every page of a large AS comes back as the first 50 prefixes,
  so a loop that walks `has_more` repeats page one forever and reports the AS
  as 50 prefixes wide. Every tool — including `get_usage`, `update_db` and
  `db_status`, which take no arguments — now decodes with
  `DisallowUnknownFields` and refuses the call, naming the offending field:
  `arguments: json: unknown field "offest"`.

  A malformed argument object is refused for the same reason. The decode error
  used to be discarded along with the unknown field, so `{"asn": 15169}` — the
  ASN as a number rather than a string — ran as if no AS had been named and came
  back with "provide 'asn'", an answer that contradicted the request. It now
  reports the type mismatch.

  Nothing runs before the arguments decode, so a rejected call reads no
  database and downloads nothing. Omitting `arguments`, or sending `{}` or
  `null`, still means "no arguments" and is not an error. There is no
  compatibility shim: an argument name this server does not declare has never
  meant anything, so the only fix is to correct it.

### Fixed

- **Every MCP tool input schema is closed.** The schemas omitted
  `additionalProperties: false`, so a mistyped argument read as a legitimate one
  to any client that validates against them. Schemas are now built through a
  single `obj()` helper that sets the flag, and an arch test fails if a tool's
  schema omits it — org ADR-021 §10 requires the test as well as the flag,
  because a rule stated only in prose is re-decided by whoever adds the next
  tool.

## [0.2.0] - 2026-08-31

### Changed

- **`lookup_asn` pages its prefixes inline.** The MCP tool no longer writes the
  full list to a file: it returns one page in `prefixes`, bounded by `limit`
  (default 50) and walked with the new `offset`, with `has_more` saying whether
  any are left. `prefix_count` is still the true total, so nothing is dropped.

  Migration: replace a `workspace_root` call plus a file read with a loop that
  advances `offset` by `limit` while `has_more` is true. `limit: 0` still means
  "all of them", for an AS you already know is small.

### Added

- `lookup_asn` takes `offset`, and every result carries `offset`, `limit` and
  `has_more`.

### Removed

- `lookup_asn`'s `workspace_root`, `workspace_id` and `format` arguments, and
  the `prefixes_file` / `truncated` / `preview` / `note` result fields. `format`
  only ever chose the encoding of the written file.
- The `[mcp] workspace` config key and `ASN_LOOKUP_WORKSPACE`. The server has no
  output directory: it touches no filesystem, so it works unchanged against a
  client that has none.

## [0.1.0] - 2026-07-13

### Added

- Initial implementation.
- `ip` — IP → AS (ASN, name, domain) + country/continent lookup; multiple
  addresses and stdin input; table and JSON Lines output.
- `asn` — ASN → announced IP prefixes (IPv4 + IPv6); accepts `AS15169` or
  `15169`; table and JSON Lines output.
- `update` — download the IPinfo Lite database (`ipinfo_lite.csv.gz`) and
  rebuild the local index atomically.
- `doctor` — report database presence, freshness, and configuration.
- `mcp` — local stdio MCP server exposing `get_usage`, `lookup_ip`,
  `lookup_asn`, `update_db`, and `db_status`. `get_usage` returns an embedded
  operating manual (tools, workspace model, recovery table), and the server
  advertises it via the initialize `instructions` field.
- File-mediated large `lookup_asn` results: the summary + a preview are returned
  inline, and the full prefix list is written to a file in an agent-prepared
  `workspace_root` (with `os.Root` symlink containment) so a huge ASN cannot
  flood the caller's context. `format` (`cidr`/`json`) is chosen per request.
- `asn --count` (counts only) and `asn -n/--limit N` (cap printed prefixes).
- `[mcp] workspace` config / `ASN_LOOKUP_WORKSPACE` env for the default output
  directory.
- Compact, self-contained on-disk index (no MMDB): deduplicated AS/geo records
  plus family-split sorted address ranges; standard library only.
- Configuration via sectioned TOML (`~/.config/asn-lookup/config.toml`) and
  `IPINFO_TOKEN` / `ASN_LOOKUP_TOKEN` environment variables; token redacted in
  logs.
- Freshness warning for databases older than 30 days.
- IPinfo Lite attribution (CC BY-SA 4.0) in `version`, `--help`, and the README.
