<p align="center"><img src="https://raw.githubusercontent.com/go-ruby-kramdown/brand/main/social/go-ruby-kramdown.png" alt="go-ruby-kramdown" width="640"></p>

<h1 align="center">go-ruby-kramdown</h1>
<p align="center"><strong>Pure-Go, MRI-faithful Ruby kramdown (no cgo)</strong></p>

<p align="center">
  🌐 <a href="https://go-ruby-kramdown.github.io">Website</a> ·
  📚 <a href="https://go-ruby-kramdown.github.io/docs/">Documentation</a>
</p>

<p align="center">
  <a href="https://go-ruby-kramdown.github.io/docs/"><img alt="Docs" src="https://img.shields.io/badge/docs-mkdocs--material-DC2626?style=flat-square"></a>
  <a href="https://github.com/go-ruby-kramdown/kramdown/blob/main/LICENSE"><img alt="License: BSD-3-Clause" src="https://img.shields.io/badge/license-BSD--3--Clause-blue?style=flat-square"></a>
  <img alt="Go 1.26.4+" src="https://img.shields.io/badge/go-1.26.4%2B-00ADD8?style=flat-square&logo=go&logoColor=white">
  <img alt="Coverage 100%" src="https://img.shields.io/badge/coverage-100%25-1a7f37?style=flat-square">
  <a href="https://github.com/go-ruby-kramdown/kramdown#conformance--testing"><img alt="Conformance 190/198 (95.96%)" src="https://img.shields.io/badge/conformance-190%2F198%20(95.96%25)-1a7f37?style=flat-square"></a>
</p>

---

Pure-Go, MRI-faithful Ruby kramdown (no cgo). It is a pure-Go (no cgo) reimplementation of Ruby's `kramdown`, mirroring its
observable behaviour **without any Ruby runtime**. It is a **standalone,
reusable** module — the backend bound into
[go-embedded-ruby](https://github.com/go-embedded-ruby/ruby) by `rbgo`, the same
pattern as go-ruby-yaml — differential-tested against reference Ruby, 100%
coverage, CI green across 6 arches and 3 OSes.

## Repositories

| Repo | What it is |
|------|------------|
| [**kramdown**](https://github.com/go-ruby-kramdown/kramdown) | the library: Ruby's `kramdown` in pure Go |
| [**docs**](https://github.com/go-ruby-kramdown/docs) | MkDocs Material documentation, versioned with [mike], served at [/docs/](https://go-ruby-kramdown.github.io/docs/) |
| [**go-ruby-kramdown.github.io**](https://github.com/go-ruby-kramdown/go-ruby-kramdown.github.io) | the Hugo landing page |
| [**brand**](https://github.com/go-ruby-kramdown/brand) | logos and brand assets |

## Principles

- **Pure Go, zero cgo.** Cross-compiles and embeds anywhere; a static binary by default.
- **Reference-faithful.** Output matches reference Ruby (MRI), validated by a differential oracle.
- **Standalone & reusable.** No dependency on the Ruby runtime — the dependency runs the other way.
- **100% test coverage** is the target, enforced as a CI gate.

## Status

**Pure-Go, CGO=0, differential-tested.** A faithful port of Ruby's `kramdown`,
validated against the system `ruby` at 100% coverage, `gofmt` + `go vet` clean, CI
green across the six 64-bit Go targets (amd64, arm64, riscv64, loong64, ppc64le,
s390x — including the big-endian lane). It is bound into the
[go-embedded-ruby](https://github.com/go-embedded-ruby/ruby) (`rbgo`) ecosystem
as a native module.

**Conformance: 190 of 198 corpus cases (95.96%) render byte-exact against the Ruby
`kramdown` 2.5.2 gem.** It is not spec-complete — the remaining 8 cases are LaTeX
math (needs a math engine), two Rouge syntax-highlighting cases (need a PHP lexer /
custom formatter), and two advanced IAL / attribute-list cases. Already ported: the
full `Parser::Html` raw-HTML front-end and `html_to_native`, table-of-contents, the
HTML entity table, footnotes, smart quotes, header options, transliterated IDs, and
CJK line-breaks. See the library's
[Conformance & testing](https://github.com/go-ruby-kramdown/kramdown#conformance--testing)
for the measured breakdown.

BSD-3-Clause.

[mike]: https://github.com/jimporter/mike
