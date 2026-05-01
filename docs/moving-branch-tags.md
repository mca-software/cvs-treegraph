# Moving Branch Tags

CVSTreeGraph supports moving branch tags directly from the revision graph, including multi-selection workflows.

## What The Feature Does

- Lets you select one or more branch tags.
- Lets you drag them onto another revision in the graph.
- Validates whether the hovered revision can be used as a drop target.
- Executes the underlying CVS branch-tag move operation and refreshes the graph afterward.

## User Experience

- A drag starts only after a short movement threshold, which helps avoid accidental moves.
- When multiple branch tags are selected, the drag operation treats them as one batch.
- The cursor changes to show whether the current drop target is valid or not.
- For batch moves, CVSTreeGraph reports progress and then refreshes the loaded history.

## Why It Matters

Branch tag maintenance is one of the more awkward parts of legacy CVS tooling. Doing it visually on top of the graph is much safer and much faster than trying to remember tag names and target revisions from raw text.

## Alternative Entry Point

The same operation is also available from the CVS context menu as Move selected branch tag(s)... if you prefer a menu action over drag and drop.