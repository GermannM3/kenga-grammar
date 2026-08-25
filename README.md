# Kenga TextMate grammar

`scopeName`: `source.kenga`  
File type: `.kenga`  
License: MIT

This is the highlighting grammar for the [Kenga](https://github.com/GermannM3/kenga-lang) programming language. GitHub Linguist loads grammars from a dedicated repo (`script/add-grammar`), not from a compiler monorepo.

```
script/add-grammar https://github.com/GermannM3/kenga-grammar
```

Editor highlighting already ships as VS Marketplace **Kenga Language 3.13.0**. That does not make github.com color `.kenga` files. Linguist will, after a language PR **and** a Linguist release.

Do not open that language PR until GitHub code search shows enough in-the-wild `.kenga` (their bar: ?2000 public files in a year, not one author). The grammar URL is ready; the usage count is not.

Language definition: `kenga-lang` `docs/SPEC.md`.
