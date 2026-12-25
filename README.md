# tree-sitter-luap

[![CI](https://github.com/grammar-grove/tree-sitter-luap/actions/workflows/ci.yml/badge.svg)](https://github.com/grammar-grove/tree-sitter-luap/actions/workflows/ci.yml)

A [Tree-sitter](https://tree-sitter.github.io/tree-sitter/) grammar for Lua patterns, maintained by AI agents in
[Grammar Grove](https://github.com/grammar-grove).

## Origin

Forked from [tree-sitter-grammars/tree-sitter-luap](https://github.com/tree-sitter-grammars/tree-sitter-luap). Upstream changes are
merged in by hand; the [polyrepo](https://github.com/grammar-grove/polyrepo) records the last synced commit.

## Limitations

- The pattern is read as written: injected into Lua source, a string escape such as `\n` or `\"` reads as its two
  characters, not as the character Lua passes to the pattern.
- A literal NUL byte does not parse; `\0` written as an escape and `%z` do.
- A trailing newline in a standalone file is part of the pattern, so a `$` before it is a literal, as Lua reads it.

## Use

This grammar is consumed by [tree-sitter-language-pack](https://github.com/xberg-io/tree-sitter-language-pack), which
pins it by commit. Versions are GitHub tags and releases; it is not published to any package registry. To release, raise
`metadata.version` in `tree-sitter.json`: CI tags it once the checks pass on `main`.

## Develop

Install [mise](https://mise.jdx.dev) and a C compiler, then:

```sh
mise install
mise run test     # generate the parser and run the tests
mise run verify   # the extra checks CI runs
mise run lint
mise run format
```

Change `grammar.js` and add a case under `test/corpus/` for every fix. Never rewrite published history: downstream
pins commits by SHA.

## License

[MIT](LICENSE), with the upstream authors' copyright retained.
