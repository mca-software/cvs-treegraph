# Git Support (Experimental)

Since version 1.0.0.29 CVSTreeGraph also opens files of a **Git working copy**. The same window, the same graph,
annotate and diff: the file you open decides which history is read.

- a file in a CVS sandbox (a `CVS` folder next to it) is read with `cvs log`, as always;
- otherwise, if a `.git` folder is found walking up the folders, the history comes from Git.

> **Experimental.** Viewing the graph, annotate and diff only read the repository. Aligning branches and porting
> changes (below) **write commits and push them to the remote**. Try them on a test repository, or on a clone you
> can throw away, before using them on a shared one, and report what does not behave as expected in
> [GitHub Issues](https://github.com/mca-software/cvs-treegraph/issues).

---

## Requirements

- `git.exe` in the `PATH` (Git for Windows)
- Git LFS, if the repository stores files in it
- the branches are read from the remote named `origin`; a repository without it shows its local branches

---

## How The Graph Is Built

The graph shows the history of **one file**, as in CVS, so it is built from the **contents** of the file, not from
commits.

- **One node per distinct content** of the file. A commit that does not change the file adds nothing; two branches
  that hold the same content of the file sit on the same node.
- **The lines are the branches of the server** (`origin`), with their names: `master` first, then the branches in
  natural order (`B12_2` before `B12_10`). A local branch appears as `B12_40 (local)` only where its content of the
  file differs from the server branch of the same name.
- **Revision numbers look like CVS ones** (`1.1`, `1.2`, `1.2.2.1`). They are assigned by CVSTreeGraph to the
  contents: Git has no revision numbers.
- **Every tag sits on the content the file had in the tagged commit.** A build whose content is on no branch any
  more (the branch moved on, or was deleted) gets a line of its own, without a branch label: as CVS shows the
  revisions a moved branch tag left behind.
- A branch where the file does not exist is not a line of the file.
- In a repository converted from CVS with cvs2git, the made-up `unlabeled-*` branches are left out.

---

## Revision Details

The detail pane shows the commit and the blob of the revision.

The same content can reach a branch through several commits: a cherry-pick, a merge, the same fix made twice. The
revision is by **whoever wrote the content first**, and the pane says how it got there:

- `bob (applied by alice)` or `bob (merged by alice)` when someone else brought bob's content onto the line;
- a **First in the repository** block with the commit that brought the content in first, and when;
- **Same content also made by**: every other commit that produced this very content, with branch, date and author.

---

## Annotate And Diff

- **Annotate** is `git blame`, shown like CVS annotate: the revision column is the node of the graph that brought
  the line onto this history, author and date are those of who wrote it.
- **Diff** works between any two nodes, and against the working file: the working revision is the node with the
  content of the file on disk.

---

## Aligning Branches By Dragging

As for [moving branch tags](moving-branch-tags.md) in CVS, you can drag one or more branch labels onto a node. In
Git this **adds a commit** to each branch, which sets this file to the content of the node:

- no checkout: the working copy and its index are not touched;
- when the commit you pick changed only this file, starting from the content the branch has, the new commit is a
  real cherry-pick: same message, same author, and the line `(cherry picked from commit …)`; otherwise CVSTreeGraph
  asks for the message;
- every commit carries a `GitTreeGraph-Align` trailer that says which file was aligned to which content.

**Publishing.** The branches of the server are pushed together, with a single atomic push, after fetching them.

- If a colleague pushed in the meantime without touching the file, the commit is rebuilt on top of their work and
  pushed again.
- If a colleague changed **this file** in the meantime, nothing is published: the graph reloads with their change.
  Their work is never overwritten.
- A local branch of the same name follows only when no working copy has it checked out and it has no commits of its
  own; otherwise it is left as it is, and CVSTreeGraph tells you.

---

## Porting A Change To Other Branches

Pin two revisions as for [propagating changes in CVS](propagating-changes-across-branches.md): the change between
them can be ported to other branches.

- On a branch label (or on several selected ones): **Port the pinned change to …**.
- Each branch gets a **three-way merge** of the change into its own content. The confirmation says what each branch
  receives: a new content, an exact cherry-pick, nothing because it already has the change, or a number of
  conflicts.
- On the branch checked out in your working copy, the port works like `git cherry-pick`: the working file receives
  the merge, and is committed and pushed when the merge is clean.

**Conflicts.** A merge with conflicts does not commit anything: it becomes a red, dashed **Pending merge** node on
the branch. From the menu of that node:

- **Resolve in the merge tool...** opens your three-way merge tool, set in *Tools > Settings > External Programs*
  with the placeholders `$BASE`, `$OURS` (the branch), `$THEIRS` (the change) and `$MERGED` (the result); P4Merge
  works out of the box;
- **Commit the resolved file...** commits the result, once no conflict markers are left;
- **Drop the merge** throws it away.

Pending merges are kept only while CVSTreeGraph is open: it warns you before closing.

---

## Current Limitations

- Renamed files: the history stops at the rename.
- One file at a time: a change that touches several files is ported file by file.
- No branch filter yet: every branch of the server is a line.
- Up to version 1.0.0.29 the Windows Explorer extension shows Open in CVSTreeGraph on CVS files only; since 1.0.0.30
  it does on the files of a Git working copy too ([Windows Explorer integration](windows-explorer-integration.md)).
