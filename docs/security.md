# Security

toml-nv reads documents that may come from outside a program: a
configuration file a user edits, a manifest in a repository someone
else controls, a value given on a command line.  This page says where
that text enters the package, what the package checks, and what the
caller gets when a check fails.

## Untrusted input

| Entry | Sender | Limits | At the limit | Reach |
|---|---|---|---|---|
| `tomlread.parse`, `parse_with`, `parse_with_depth`, `check`: TOML 1.0.0 text | whoever wrote the file or the string | `TomlLimits`, checked as the parser reads: the text at most `max_total_bytes` (64 MiB); arrays and inline tables nested at most `max_depth` (64) deep, and a key or table path of at most `max_depth` segments; a key path, header included, at most `max_key_bytes` (4096); one string at most `max_str_bytes` (16 MiB) as written; one array or table at most `max_items` (1048576) entries; the document at most `max_nodes` (4194304) values and tables | `Err(TooDeep)` or `Err(TooLarge)` with the line, the column, the quantity and the limit | none: no effect, no FFI, no raw pointer |
| `tomlread.parse_bytes`, `parse_bytes_with`: the same, as bytes | as above | the size first; then each byte: a zero byte is refused, and the bytes must be UTF-8; then the limits above | `Err(UnexpectedByte)` at the byte, or as above | none |
| `tomlread.read_all`, `read_all_with`, `read_all_with_depth`: a stream | whoever produces the stream | reads in chunks of 4096 bytes and stops once more than `max_total_bytes` have arrived; then as `parse_bytes_with` | `Err(TooLarge)`, or `Err(Transport)` for the stream's own failure | the caller's `Read` implementation, through the effect it declares |
| `tomlread.parse_value`: one value | whoever wrote the value | the default `TomlLimits` | as `parse` | none |
| `tomledit.parse`, `tomledit.parse_with`: an editing document | as `parse` | the same limits, kept with the document and applied to every edit | as `parse` | none |
| `tomlkeys` paths: `get`, `find`, `has` and the typed reads | the caller, or text a caller passes on | a path is read as a key, with the default limits | `Err` or `None` | none |

The package sits in the `core` layer.  It declares no effect of its
own, calls no FFI function and holds no raw pointer.

### What a read costs

| Reader | Time | Memory beyond the text and the tree |
|---|---|---|
| `parse` and its variants | one pass over the text; each key and each table header is looked up in the table it names in one step | one integer per line of the text, for positions, and two per table, for the rules on which table may be defined where |
| `tomledit.parse` and an edit | the same, and one step per pair to index the document's paths | the spans of every key and value |
| `tomlwrite.to_string` | one pass over the tree | the text it writes |

The parser is recursive over arrays and inline tables, so `max_depth`
bounds its stack.  A value far above the default can exhaust the call
stack on a small one.

## Assessment

| | |
|---|---|
| Date | 2026-12-05 |
| Commit read | `93373d1`, toml-nv 0.1.5 |
| Read | every file under `src/`, whole |

What was tried: documents of n, 2n, 4n and 8n headers, arrays of
tables, keys, dotted keys, inline-table keys, array elements, string
escapes and dates, each timed; keys and headers of many segments; every
`TomlLimits` member at its value and one past it; a valid document cut
at every byte; each kind of opening left unclosed; integers at and past
the edges of 64 bits in every base; floats past the range; dates and
times with each field out of range; bytes that are not UTF-8, and a
zero byte; tables and keys defined twice in each way the specification
names; the toml-test corpus; and 3000 documents changed at random from
a fixed seed, read by every entry under small limits with a time check
and an address-space limit.  The cases are in `tests/limits_tests.nv`,
`tests/growth_tests.nv`, `tests/hostile_tests.nv` and
`tests/mutation_tests.nv`.

Corrected in 0.2.0:

- The parser finds the table a key or a header names in one step, and
  records which tables were defined, and how, on the table itself.  A
  read takes time in proportion to the document.
- A key or a table path longer than `max_depth` segments is refused as
  it is read.
- The position of a value is found by a search over a table of line
  starts made once per document.
- `tomledit` indexes the paths of a document once, and `tomlwrite`
  checks for a key written twice with one lookup per key.
- Strings are assembled from their pieces once, in the parser and in
  the writer.
- `TomlLimits` bounds depth, a key, a string, one container, the number
  of values and the whole document, with the defaults above, and
  `read_all` stops reading at the size limit.

Nothing found is open.
