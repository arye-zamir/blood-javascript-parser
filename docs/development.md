# Development

The workspace has two members. `javascript` is the library and needs no capabilities. `tools` holds the programs that check and measure it.

## Every change

```sh
blood check
blood lint
blood test
```

`javascript/syntax_tests.blood` covers what is accepted and how errors are reported. `javascript/tree_tests.blood` covers the shape of the tree and the ESTree output.

The two suites below decide whether the grammar is right. Neither is stored in this repository.

## test262

[test262](https://github.com/tc39/test262) is the conformance suite of the ECMAScript standard. The runner parses every file in each mode its header asks for and compares the verdict with the header.

```sh
git clone --depth 1 https://github.com/tc39/test262
blood build tools.test262.main --release -o out/test262
out/test262 test262/test
```

It prints one line per wrong verdict, and it exits with 0 only if there is none. For each accepted file it also checks the promises [design.md](design.md#the-tree) makes about trees: one parent per node, children before parents and in source order, spans that nest.

## acorn

[acorn](https://github.com/acornjs/acorn) is a widely used JavaScript parser that prints ESTree JSON. The comparison parses every `.js`, `.mjs` and `.cjs` file in a folder with both and reports each file whose trees differ in any field.

```sh
npm install acorn
blood build tools.acorn.main --release -o out/acorn
out/acorn node_modules/.bin/acorn FOLDER
```

Files go to acorn in batches. A batch that differs is halved until one file is left, so a difference is always reported for a single file. Files only acorn refuses do not fail the run, because acorn does not know every proposal this parser supports.

## Damaged programs

```sh
blood build tools.mutate.main --release -o out/mutate
out/mutate FOLDER ROUNDS SEED
```

This cuts, removes and transplants pieces of every file and parses the result with each goal. An index out of range or an overflow would stop the program. Accepted trees get the same checks as in the test262 run, and are written as ESTree.

## Nesting

```sh
blood build tools.nesting.main --release -o out/nesting
out/nesting out/nesting
```

For each construct, this finds how many nested levels parse and print before the stack runs out, and how many the default `max_depth` allows. The first number must stay above the second, in a build with `--dev` as well.

## Speed

```sh
blood build tools.measure.main --release -o out/measure
out/measure ROUNDS FILE...
```

It prints the best time of the given number of rounds for each file. The time covers `parse` only, with all early errors checked. Run it on an idle machine.

## Unicode tables

`javascript/unicode_tables.blood` is generated from two files of the [Unicode Character Database](https://www.unicode.org/Public/UCD/latest/ucd/): `DerivedCoreProperties.txt` and `PropertyValueAliases.txt`.

```sh
blood run tools.unicode.main -- DerivedCoreProperties.txt PropertyValueAliases.txt javascript/unicode_tables.blood
```

## Releases

Blood has no package registry. A release is a `vX.Y.Z` tag that matches `version` in `javascript/package.blood`.
