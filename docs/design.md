# Design

The parser is a hand-written recursive descent parser. It reads a program once and builds a flat tree. There is no separate token list and no second pass for early errors.

## The tree

`Tree` holds one array of nodes. A node is a start offset, an end offset and a `Data` value, and an `Id` is an index into the array.

- **Children precede parents.** A node is pushed when it is complete, so walking `nodes()` from front to back visits every child before its parent. The root is the last node.
- **Every node except the root has exactly one parent.** Nothing is left behind by backtracking or by a changed interpretation.
- **Spans nest.** A child never reaches outside its parent.
- **Variant names are ESTree names.** `test` is a keyword in Blood, so ESTree's `test` is called `condition`.
- **Offsets are bytes** into the UTF-8 source. `to_estree` converts them to UTF-16 units, which is what JavaScript tools expect.
- **The tree does not borrow the source.** It can outlive it.

Lists of children live in a second array. A `List` points at its length, which is followed by the ids. All empty lists share one entry.

## Names

Identifiers, property names and string values are interned. Equal text gives an equal `Name`, so comparing two names compares two integers. The words the grammar knows are interned first, in a fixed order, so `Name` values also answer "is this a keyword" with a range check.

Text is stored as WTF-8: a lone surrogate such as `"\uD83D"` keeps its own three bytes. `Tree.bytes` returns them unchanged and `Tree.text` replaces them.

## Lexing

The lexer runs on demand because the grammar decides what `/` and `}` mean. The parser asks for a regular expression or a template continuation when it is in a position to have one. One token of lookahead is enough almost everywhere; `peek` reads a second token and rewinds.

Names and white space outside ASCII use tables generated from the Unicode Character Database.

## Patterns that look like expressions

`[a, b]` may be an array or a pattern, and the difference shows only at a later `=`, `=>`, `of` or `in`. The parser reads an expression first and converts its nodes in place when it meets that token. Two facts are kept in side lists until then:

- objects with a shorthand default such as `{ a = 1 }`, which are errors unless they become patterns;
- parenthesised nodes, because `[(a)] = b` is valid and `[(a)] => b` is not.

`yield` and `await` seen inside possible arrow parameters are recorded the same way.

## Scopes and early errors

Redeclarations, labels, private names, exports, `break`, `continue`, `super` and strict mode rules are checked while parsing. Bindings are kept per name: each name points at its latest declaration, and each declaration at the one it shadows. Looking up a name takes no search, and leaving a scope restores the names it declared.

Regular expressions are validated too, including named groups, modifiers, Unicode properties and the set notation of the `v` flag.

## Nesting

Left-leaning chains such as `a + b + c`, `a.b.c` and `a()()` are parsed and written with loops, so their length is limited only by memory. Everything else recurses. `Options.max_depth` bounds that recursion and the parser reports `TooDeep` when it is reached. The default of 1000 fits an 8 MiB stack in release and debug builds; [development.md](development.md) shows how that is measured. Pass a smaller limit on a smaller stack.

## Supported syntax

ECMAScript 2026, Annex B, and these proposals:

- decorators and `accessor` fields
- `import defer` and `import source`
- the regular expression buffer boundaries `\A`, `\z` and `\Z`

JSX and TypeScript are not supported.
