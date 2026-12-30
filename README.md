# JavaScript parser for Blood

Parses JavaScript in [Blood](https://github.com/anomalyco/blood). It covers ECMAScript 2026, Annex B and decorators, reports early errors, and writes ESTree JSON.

```sh
blood pkg add github:arye-zamir/blood-javascript-parser@v0.1.0 --path javascript
```

This prints every module a file imports ([tools/imports.blood](tools/imports.blood)):

```blood
pub fn main() -> u8 needs { std.sys.Env, std.sys.Fs, std.sys.Stdio } fails { std.sys.IoError, std.Malformed } {
    for path in std.os.args() {
        let source = std.sys.Fs.read_text(path)?
        let tree = javascript.parse(source) catch {
            error => {
                std.sys.Stdio.eprintln("$path:${error.render(source)}")
                return 1
            }
        }
        for node in tree.nodes() {
            let module = match node.data {
                .ImportDeclaration { source: module, .. } | .ImportExpression { source: module, .. } |
                    .ExportAllDeclaration { source: module, .. } => module
                _ => continue
            }
            if tree.data(module) is .StringLiteral(name) { std.sys.Stdio.write_out("${tree.text(name)}\n")? }
        }
    }
    0
}
```

An error looks like `app.js:1:9: unexpected token`.

## How correct it is

- **test262:** all 103,970 verdicts are right. That is every file of the standard's conformance suite, in each mode the file asks for, including 4,810 files that must be refused. Measured on commit `3bdf15a`.
- **acorn on test262:** acorn 8.19.2 and this parser both accept 49,568 files, and all their trees are identical. acorn refuses 309 more files, which use proposals it does not support.
- **acorn on published code:** the trees are identical for all 4,353 files (141 MB) in the npm packages of TypeScript, Babel, three.js, Monaco, ECharts, React DOM, Vue, D3, jQuery and Lodash.
- **Damaged programs:** more than 10 million cut and spliced variants of these files parse without a crash or a malformed tree.

## How fast it is

Best of 30 runs on one thread of an Apple M5, with all early errors checked:

| File | Size | Time |
|---|---|---|
| `typescript.js` 5.9.3 | 9.1 MB | 25.9 ms |
| `babel.js` 7.29.21 | 5.3 MB | 15.7 ms |
| `babel.min.js` 7.29.21 | 3.2 MB | 13.1 ms |
| `react-dom-client.development.js` 19.3.1 | 1.2 MB | 3.1 ms |
| `three.module.js` 0.188.0 | 0.7 MB | 1.8 ms |

As a whole process that reads `typescript.js` and parses it once, this parser takes 0.03 s and acorn's command line takes 0.27 s.

## Documentation

- [Usage](docs/usage.md): goals, errors, reading and visiting the tree, ESTree JSON
- [Design](docs/design.md): the flat tree, names, patterns, scopes, nesting
- [Development](docs/development.md): running every check and measurement above
- [Known gaps](docs/tech_debt.md)

JSX and TypeScript are not supported, and the parser stops at the first error.

## License

[MIT](LICENSE)
