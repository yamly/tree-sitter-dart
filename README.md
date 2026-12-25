# tree-sitter-dart-callfix

An unofficial, modified build of [tree-sitter-dart-orchard](https://codeberg.org/grammar-orchard/tree-sitter-dart-orchard) 0.7.1.
It is not the upstream release and is not endorsed by its authors.

One change: a call may be made on the result of a call (`f()()`, `a.b()()`) and on a null-asserted value
(`onTap!()`, `a?.b!(x)`, `c..a!()`). Both give a `method_invocation` with the fields `function` and `arguments`.
See `grammar.patch`, and `test/corpus/call_callees.txt` for the trees.

```python
import tree_sitter, tree_sitter_dart_callfix
parser = tree_sitter.Parser(tree_sitter.Language(tree_sitter_dart_callfix.language()))
```

Regenerate the parser with tree-sitter CLI 0.26.12: `tree-sitter generate --abi 14`, then `tree-sitter test`.
MIT licence, as the original: see `LICENSE` and `NOTICE.md`.
