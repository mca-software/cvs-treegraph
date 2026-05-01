# Annotate (or "blame" using the git jargon) Viewer

The annotate viewer shows line-by-line revision attribution for the currently selected revision. It is the built-in equivalent of running cvs annotate and then reading the output in a much more usable form: this viewer interacts with the graph.
<img width="1181" height="1264" alt="image" src="https://github.com/user-attachments/assets/685fee08-e132-4698-a10b-4aedcb45c855" />


## What It Does

- Runs cvs annotate for the selected revision of the current file: you click on a revision in the graph and the relevant annotation gets loaded
- Shows the annotated text inside a code editor with syntax highlighting (several languages are supported)
- Highlights the lines that belong to the currently selected revision.
- Keeps revision information visible in the gutter so you can inspect blame information while reading code.
- Lets you click a revision in the gutter to bring the revision graph to the corresponding node.
- popup hints in the gutter area show additional information about the revision that introduced the corresponding lines: comment author and exact date+time
- viewer supports "find text" and "goto line" dialogs

## Quality Of Life Features

- Background loading keeps the UI responsive while annotate data is being fetched.
- Cached annotate results make repeated inspection much faster.
- Syntax highlighting follows the file type, so source files remain readable instead of becoming plain text dumps.
- Gutter clicks let you pivot from a blamed line straight back to the matching revision in the graph instead of searching for it manually.
- Previous and next navigation buttons make it easy to walk through all occurrences of the selected revision in file order.
