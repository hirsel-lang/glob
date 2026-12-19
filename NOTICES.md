# References

`hirsel.ai/glob` uses the repository MIT license. Its glob semantics,
fast-path `GlobSet` strategies, `.gitignore` rule handling, and reference
test suites were informed by and ported from:

* [BurntSushi/ripgrep](https://github.com/BurntSushi/ripgrep/tree/3e85c6c148fdce38a99ceeb9d2780dc7b03b4a4f)
  (`crates/globset` and `crates/ignore/src/gitignore.rs`), dual-licensed
  under the MIT License and the Unlicense: informed `Glob` syntax, POSIX
  character class definitions, recursive `**` handling, `MatchStrategy`
  pre-filtering (`Literal`, `BasenameLiteral`, `Extension`, `Prefix`,
  `Suffix`, `RequiredExtension`), `GlobSet` API and tests, and `.gitignore`
  parsing/precedence rules and tests.
* [git/git](https://github.com/git/git/blob/8c84e6802c0e23503bfe655dadcdc4a15de7373a/t/t3070-wildmatch.sh)
  (`t/t3070-wildmatch.sh`, `gitignore(5)` behavioral specification):
  informed the wildmatch behavioral test vectors (character classes,
  escapes, case-insensitive ranges, POSIX classes, and non-exponential
  ReDoS test vectors). All Hirsel implementation code in this repository
  was written from scratch using a non-backtracking Thompson NFA engine.

## BurntSushi/ripgrep (MIT License / Unlicense)

```text
The MIT License (MIT)

Copyright (c) 2015 Andrew Gallant

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in
all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN
THE SOFTWARE.
```
