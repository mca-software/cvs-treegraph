# Annotate Viewer

The annotate viewer shows line-by-line revision attribution for the currently selected revision. It is the built-in equivalent of running cvs annotate and then reading the output in a much more usable form.

## What It Does

- Runs cvs annotate for the selected revision of the current file.
- Shows the annotated text inside a code editor with syntax highlighting.
- Highlights the lines that belong to the currently selected revision.
- Keeps revision information visible in the gutter so you can inspect blame information while reading code.
- Lets you click a revision in the gutter to bring the revision graph to the corresponding node.

## User Workflow

1. Select a revision in the graph.
2. CVSTreeGraph requests the annotate output for that revision.
3. If the same annotate result was already fetched before, the cached result can be reused immediately.
4. Click a gutter revision when you want the main graph to jump back to that exact revision node.
5. Use the previous and next buttons to move backward and forward between the line blocks that belong to the currently selected revision.
6. Use Find when you need to search inside the annotated text.

## Quality Of Life Features

- Background loading keeps the UI responsive while annotate data is being fetched.
- Cached annotate results make repeated inspection much faster.
- Syntax highlighting follows the file type, so source files remain readable instead of becoming plain text dumps.
- Gutter clicks let you pivot from a blamed line straight back to the matching revision in the graph instead of searching for it manually.
- Previous and next navigation buttons make it easy to walk through all occurrences of the selected revision in file order.
- If no file path is associated with the current graph, the pane explains why annotate is unavailable instead of failing silently.

## Best Use Cases

- Identify when a specific line first appeared in a branch.
- Check whether a suspicious block belongs to the revision you currently selected.
- Read old versions of Delphi, SQL, XML, DFM, or other supported files with proper highlighting while keeping blame context visible.