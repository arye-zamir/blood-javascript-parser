# Known gaps

- The parser reports the first error and stops. There is no error recovery.
- `export defer` re-exports from the deferred re-exports proposal are not parsed. test262 has no syntax tests for them yet.
- `to_estree` recurses for everything except left-leaning chains and uses more stack per level than the parser does. It is what limits `max_depth`.
- `tools/acorn.blood` compares the `start`, `end` and `sourceType` of `Program` only for files that end up alone in a batch.
