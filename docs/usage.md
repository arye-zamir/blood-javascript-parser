# Usage

## Parsing

```blood
let tree = javascript.parse(source)?
let tree = javascript.parse(source, javascript.Options { goal: .Script })?
```

`goal` says what kind of program the text is:

| Goal | Meaning |
|---|---|
| `.Module` | An ES module. Strict, with `import`, `export` and top-level `await`. The default. |
| `.Script` | A classic script. Sloppy unless it says `"use strict"`. |
| `.CommonJs` | A script wrapped in a function, as Node.js does. Allows a top-level `return` and `new.target`. |

`max_depth` bounds nesting; see [design.md](design.md#nesting).

A program that JavaScript would refuse fails with a `SyntaxError`. The parser stops at the first one.

```blood
let tree = javascript.parse(source) catch {
    error => {
        std.sys.Stdio.eprintln(error.render(source))
        return 1
    }
}
```

`render` gives `line:column: message`. `error.reason` is an enum to match on, `error.at` a byte offset, and `position_of(source, at)` turns any offset into a line and a column. Columns count UTF-16 units from 1.

## Reading the tree

```blood
let node = tree.node(tree.root())
if node.data is .Program { body, .. } {
    for id in tree.items(body) { inspect(tree, id) }
}
```

| Call | Gives |
|---|---|
| `tree.root()` | the `Program` node |
| `tree.node(id)`, `tree.data(id)` | a node, or only its data |
| `tree.items(list)` | the ids in a list |
| `optional.get()` | `.Some(id)` or `.None` |
| `tree.text(name)`, `tree.bytes(name)` | the text of an identifier or string |
| `tree.number(number)` | the value of a numeric literal |
| `tree.comments()` | every comment, in source order |

`Data` lists every kind of node. A missing array element is a `Hole`.

## Visiting

Most questions need no recursion, because all nodes are in one array with children first:

```blood
for node in tree.nodes() {
    if node.data is .CallExpression { callee, .. } { count(tree, callee) }
}
```

`tree.for_each_child(id) { child => ... }` calls back for each direct child in source order. The closure may fail, and its error passes through.

To attach your own information to nodes, make a vector as long as `tree.nodes()` and index it with `id.index()`. `tree.id_at(index)` goes the other way.

Two identifiers with the same text have the same `Name`. To look for one name, ask once with `tree.names.find("require")` and compare the result.

## ESTree JSON

`tree.to_estree(source)` writes the tree as the JSON that acorn, ESLint and other JavaScript tools use, with UTF-16 offsets. Values JSON cannot hold follow acorn's command line: a big integer has a `null` value and its digits in `bigint`, and a number too large for a double is `null`.

The repository has a command that does the same for a file:

```sh
blood run tools.estree.main -- --script FILE
```
