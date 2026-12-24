## graphify

This project has a knowledge graph at graphify-out/ with god nodes, community structure, and cross-file relationships.

Rules:
- When graphify-out/graph.json exists, use the graph before your first grep, search or source-file read for a codebase question, and put this rule in every subagent prompt that explores code. For a precise structural lookup, run a terse `file:line` command — `graphify def NAME`, `graphify callers NAME` / `graphify callees NAME` (add `--depth 3` for callers of callers), `graphify chain FROM TO`, `graphify importers FILE`, `graphify tests NAME`, or `graphify outline FILE`; `callers` already cross-checks with rg, so do not grep again to confirm. Use `graphify query "<question>"` for a broad question about how a feature spans files. Read raw files only for the lines these commands point to. Use `graphify path "<A>" "<B>"` for relationships and `graphify explain "<concept>"` for focused concepts. When the answer is under a Markdown heading, `graphify section "<heading>"` prints that section's text, so the .md need not be opened. These return a scoped subgraph, usually much smaller than GRAPH_REPORT.md or raw grep output.
- If graphify-out/wiki/index.md exists, use it for broad navigation instead of raw source browsing.
- Read graphify-out/GRAPH_REPORT.md only for broad architecture review or when query/path/explain do not surface enough context.
- After modifying code, run `graphify update .` to keep the graph current (AST-only, no API cost).
- A committed graphify-out/graph.json is rewritten whole on every build, so a large diff to it in a pull request is expected. Do not flag it as churn or suggest skipping the graph rebuild or its hooks.

## porting the C to pr-be

The full method is pr-be/docs/porting.org. Read it before any porting work. The rules that hold always:

- Order of sources: pr-stuff/explorations/*.org, then pr-be/docs, then the graph (`graphify outline FILE` gives a module's classes and methods in one request; `def`, `callers`, `callees`, `tests`, `query`), then the LSP tool for a precise symbol question in either language (pyright on pr-be, clangd on src, installed 2026-12-21: `documentSymbol` lists a module's members including enum values and constants, `hover` gives a type and signature, `goToDefinition`, `findReferences`, `incomingCalls`), then `pr-be/tools/pysyms.py` where neither reaches (`pysyms.py --class Name`, `pysyms.py FILE --find word`), then the C only through `pr-be/tools/cfunc.py` for bodies and messages. A raw read is for the lines a graph or LSP result pointed to.
- Never grep, rg, sed, find or read a file to learn whether a name exists or where it is. Never wrap the same search in `python -c` or a Python heredoc; that is the same thing in a form the guard does not see.
- Get what the graph has first, then decide whether anything else is needed. Write against the class outline, run the code, and let the interpreter report missing names in one pass. Do not check names one call at a time.
- One system at a time (Sam, 2026-12-23): the unit of work is a semantically coherent clump of game behaviour as the Python port sees it, however many C files it touches and whatever Python classes it lands in. The Python's organisation never mirrors the C's. Finish the clump whole: its code, its tests, a green suite, and the doc entries (commands.org, tasks.org, SUMMARY.md) written once for the clump, before the next one starts. Nothing committed unless Sam says so.
