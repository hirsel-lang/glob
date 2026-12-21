# Glob

`hirsel.ai/glob@1` is a standalone, zero-authority, non-backtracking
(ReDoS-proof) glob matching, multi-pattern `GlobSet`, and `.gitignore` /
`.hirselignore` library for Hirsel. It uses only `std@1` and requires zero
authority grants. The minimum Hirsel version is 0.5.0.

Matching compiles every pattern into a linear-size Thompson NFA executed in
strictly polynomial `O(S * N)` time and `O(S)` memory (where `S` is the NFA
state count and `N` is the scalar length of the candidate path), eliminating
catastrophic exponential backtracking on pathological inputs such as
`*a*a*a*a*a*a*a*a*b`. Brace alternations are additionally guarded at compile
time by configurable nesting-depth and combinatorial expansion limits.

## Quick start

Bind the package with `hirsel add hirsel.ai/glob@1 --as glob`.

```hirsel
fn match_sources(path: String) -> Result[bool, glob.Error] {
    let set = globset.compile(["src/**/*.hirsel", "laws/*_laws.hirsel"])?
    Ok(globset.is_match(set, path))
}
```

## Modules

### `glob` — Single-pattern Thompson NFA compiler and matcher

* `glob.default_options() -> MatchOptions`
* `glob.compile(pattern) -> Result[Glob, Error]`
* `glob.compile_with(pattern, opts) -> Result[Glob, Error]`
* `glob.is_match(g, path) -> bool`
* `glob.matches(pattern, path) -> Result[bool, Error]`
* `glob.matches_with(pattern, path, opts) -> Result[bool, Error]`
* `glob.pattern(g) -> View[String]`, `glob.options(g) -> MatchOptions`,
  `glob.state_count(g) -> u64`, `glob.strategy(g) -> MatchStrategy`
* `glob.escape(s) -> String`

Supported syntax: `?`, `*`, recursive `**` (`**`, `**/foo`, `foo/**`,
`a/**/b`), character classes (`[abc]`, `[a-z]`, `[!a-z]`/`[^a-z]`, backslash
escapes, ASCII POSIX classes `[:alpha:]`, `[:digit:]`, `[:space:]`, etc.),
backslash escaping, and nested brace alternation `{a,b,c}` with configurable
`max_brace_depth` (default `100`) and `max_brace_expansions` (default `4096`).

`MatchOptions` configures `case_insensitive`, `literal_separator`,
`require_literal_leading_dot`, `backslash_escape`, `allow_unclosed_class`,
`empty_alternates`, `brace_expansion`, `max_brace_depth`, and
`max_brace_expansions`.

### `globset` — Multi-pattern `GlobSet` with fast pre-filtering

* `globset.empty() -> GlobSet`, `globset.builder() -> Builder`
* `globset.add(mut b, take g) -> u64`,
  `globset.add_pattern(mut b, pattern) -> Result[u64, glob.Error]`,
  `globset.add_pattern_with(mut b, pattern, opts) -> Result[u64, glob.Error]`
* `globset.build(take b) -> GlobSet`
* `globset.compile(patterns) -> Result[GlobSet, glob.Error]`,
  `globset.compile_with(patterns, opts) -> Result[GlobSet, glob.Error]`
* `globset.is_match(set, path) -> bool`,
  `globset.matches_all(set, path) -> bool`
* `globset.matches(set, path) -> List[u64]` (sorted, deduplicated indices),
  `globset.matches_into(set, path, mut out)`
* `globset.len(set) -> u64`, `globset.is_empty(set) -> bool`

Patterns are partitioned into exact-extension, basename-literal, exact-literal
(with length-mod-64 bitmask filter), literal-prefix (first-byte mask),
literal-suffix (last-byte mask), required-extension pre-filtered NFA, and
general Thompson NFA buckets.

### `gitignore` — Pure `.gitignore` / `.hirselignore` parser and matcher

* `gitignore.default_options() -> IgnoreOptions`, `gitignore.empty() -> Gitignore`
* `gitignore.parse(content) -> Result[Gitignore, Error]`,
  `gitignore.parse_with(content, opts) -> Result[Gitignore, Error]`
* `gitignore.builder() -> Builder`, `gitignore.builder_with(opts) -> Builder`,
  `gitignore.add_line(mut b, line)`, `gitignore.add_str(mut b, content)`,
  `gitignore.build(take b) -> Gitignore`
* `gitignore.matched(gi, path, is_dir) -> IgnoreMatch`
  (`None | Ignore(rule_idx) | Whitelist(rule_idx)`)
* `gitignore.matched_path_or_parents(gi, path, is_dir) -> IgnoreMatch`
  (top-down Git directory-pruning semantics)
* `gitignore.is_ignored(gi, path, is_dir) -> bool`
* `gitignore.is_match_ignored`, `gitignore.is_match_whitelisted`,
  `gitignore.is_match_none`, `gitignore.match_rule_index`
* `gitignore.root(gi)`, `gitignore.len(gi)`, `gitignore.is_empty(gi)`,
  `gitignore.num_ignores(gi)`, `gitignore.num_whitelists(gi)`,
  `gitignore.rule(gi, idx)`

Supports UTF-8 BOM, `\n`/`\r\n`, `#` comments, `\#`/`\!` escapes, escaped
trailing spaces (`\ `), `!` negation (with bare `!` no-op), trailing `/`
directory-only rules, leading/internal `/` anchoring, and last-match-wins
precedence.

## Verification

```sh
hirsel fmt --check .
hirsel check .
hirsel test . --all --rerun
hirsel pack . --frozen -o /tmp/glob-1.0.0.hpkg
hirsel audit . --frozen
```

See [NOTICES.md](NOTICES.md) for reference revisions and licenses.
