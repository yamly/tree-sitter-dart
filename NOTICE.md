# Origin and changes

- Based on tree-sitter-dart-orchard 0.7.1 (tag v0.7.1, commit e0f618eeb41094dcc909534886e6e541144aeecf),
  https://codeberg.org/grammar-orchard/tree-sitter-dart-orchard, a fork of https://github.com/cfping/tree-sitter-dart.
  Copyright (c) 2020-2023 UserNobody14 and others. MIT licence: `LICENSE`, unchanged.
- Modified on 2026-12-25: `grammar.js` (the change is `grammar.patch`), the `src/parser.c`, `src/grammar.json` and
  `src/node-types.json` generated from it, one new corpus file, and the package and import name.
  `src/scanner.c` and `queries/` are unchanged.
- `src/tree_sitter/*.h` and parts of `src/parser.c` come from tree-sitter, copyright (c) 2018 Max Brunsfeld,
  MIT licence: `LICENSE.tree-sitter`.
