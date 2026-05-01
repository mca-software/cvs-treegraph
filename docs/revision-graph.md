# Revision Graph

The revision graph is the center of CVSTreeGraph. It turns CVS history into a visual map of trunk revisions, branches, branch points, and tags so you can understand a file's evolution without reading raw cvs log output.

## What You See

- Every revision is shown as a node in the graph.
- The trunk stays on the left and branches fan out to the right.
- Branch headers are shown where a named branch starts.
- Revision tags are rendered next to their revisions.
- Sequentially numbered tags that share the same textual prefix are collapsed into compact ranges when possible.

## How It Works For The User

- Selecting a revision updates the rest of the UI so the related annotate and diff views can follow that selection.
- Right-clicking a revision or branch exposes CVS actions such as diff, tag creation, branch creation, sticky checkout, and merge workflows.
- Branches can be expanded and explored visually instead of manually reconstructing the history from revision numbers.
- The graph is built to stay responsive on large histories, with smooth scrolling and quick redraws.

## Why It Matters

Traditional CVS tools usually show history as long textual lists. CVSTreeGraph makes branch structure obvious at a glance, which is especially useful when maintenance branches, release tags, and repeated cherry-pick style merges all coexist in the same file history.

## Typical Uses

- Find where a branch started.
- See which revisions belong to a branch without decoding CVS revision numbers by hand.
- Jump to a specific tag or revision before opening annotate or diff.
- Inspect release tag clusters without being overwhelmed by dozens of nearly identical numbered tags.