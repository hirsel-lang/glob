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
* [Go](https://github.com/golang/go/blob/203c30e5a71d9c7be4c271af79364a1120c6c541/src/path/match_test.go),
  BSD 3-Clause: every row of `matchTests` in `src/path/match_test.go` is in
  `go_path_match_suite`. Patterns that Go refuses and POSIX defines keep the
  POSIX answer there.
* POSIX.1-2017 XCU 2.13 (pattern matching notation) and XBD 9.3.5 (bracket
  expressions), and the `gitignore(5)` manual: the wildmatch rows in
  `laws/glob_laws.hirsel` are derived by hand from these documents. No test
  vectors are taken from git. All Hirsel implementation code in this
  repository was written from scratch using a non-backtracking Thompson NFA
  engine.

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

## Go (BSD 3-Clause License)

```text
Copyright 2009 The Go Authors.

Redistribution and use in source and binary forms, with or without
modification, are permitted provided that the following conditions are
met:

   * Redistributions of source code must retain the above copyright
notice, this list of conditions and the following disclaimer.
   * Redistributions in binary form must reproduce the above
copyright notice, this list of conditions and the following disclaimer
in the documentation and/or other materials provided with the
distribution.
   * Neither the name of Google LLC nor the names of its
contributors may be used to endorse or promote products derived from
this software without specific prior written permission.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS
"AS IS" AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT
LIMITED TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR
A PARTICULAR PURPOSE ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT
OWNER OR CONTRIBUTORS BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL,
SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT
LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE,
DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON ANY
THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT
(INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE
OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
```
