# CVSTreeGraph

A revision graph tool that actually works on real-world CVS repositories.

If you are still maintaining a CVS codebase, you already know the problem:
- graphs that become unreadable as soon as branches grow
- tools that lag, flicker, or become slow enough to be unusable on large histories
- constant context switching between log, annotate, diff, and external tools

CVSTreeGraph fixes that.

<img width="1541" height="1276" alt="image" src="https://github.com/user-attachments/assets/b9b4853a-ac3e-4f7d-9672-da7e0c5f0381" />

## Download

You can find here the latest build: [CVSTreeGraph Latest Build Download Page] (https://github.com/mca-software/cvs-treegraph/releases/latest)

Each release package contains:

- `CVSTreeGraph.exe`
- `CVSTreeGraphShellExtension.dll`
- `Python/CVSTreeGraph.py`
- `README.TXT`

## What This Tool Solves

### 1. The Revision Graph Is Finally Usable

WinCVS and TortoiseCVS graphs become almost unusable on large histories.

CVSTreeGraph is built to handle:
- large numbers of revisions
- branch-heavy repositories
- long-lived maintenance branches

You can scroll through the entire history smoothly, without lag or redraw artifacts.

No more “close and reopen the graph” cycles just to see updated state.

---

### 2. Stop Jumping Between Tools

CVSTreeGraph keeps the core workflows in one place:

- [Revision graph](docs/revision-graph.md)
- [Annotate (blame)](docs/annotate-viewer.md)
- [Diff viewer](docs/diff-viewer.md)

Selections and action results are synchronized across all views.

You move from a revision to its diff or its blame instantly, without reconstructing context: You click on a node in the graph and diff and annotate  will update for the revision you clicked.

---

### 3. Annotate That You Can Actually Read

Raw `cvs annotate` output is barely usable on real files.

CVSTreeGraph:
- renders annotate inside a syntax-highlighted editor
- keeps revision info visible in the gutter
- lets you jump from a line directly to the corresponding node in the graph

Blame becomes navigable instead of just readable.

---

### 4. Diff Without Friction

Comparing revisions should not require exporting files or opening external tools.

CVSTreeGraph supports:
- compare with previous revision
- compare with working copy
- compare with a pinned revision

Pinned comparisons let you keep one side fixed while browsing candidates.

Advanced diff options are available when needed (algorithm selection, whitespace handling, etc.), but the default behavior is optimized for speed and readability.

#### Note for Delphi programmers:
  If you are programming for languages that require unicode chars (like Chinese or Japanese), you will appreciate that the diff viewer can "normalize" the dfm text to actual unicode the before comparing the two files. 
  You might also consider installing in your delphi IDE this free plugin: [DFMTextStabilizer](https://github.com/csm101/DFMTextStabilizer) to solve the problem once for all.

---

### 5. Repeating Merges Without Losing Your Mind

Propagating the same fix across multiple branches is one of the most painful CVS workflows.

CVSTreeGraph lets you:
- pin a “merge from” revision
- pin a “merge to” revision
- reuse that interval across multiple branches

[This feature is described here](docs/propagating-changes-across-branches.md).

No need to manually reconstruct merge pairs every time.

---

### 6. Moving Branch Tags When It Actually Makes Sense

In strict CVS workflow, every branch should receive its own merge.

In real-world maintenance, that often means creating dozens of identical revisions just to propagate the same trivial fix.

[CVSTreeGraph allows you to move branch tags directly on the graph](docs/moving-branch-tags.md).

This is a deliberate shortcut:
- fewer redundant revisions
- cleaner history
- faster maintenance on large sets of active branches

If you prefer canonical workflows, this feature can be disabled.

---

### 7. Built For Real CVS Usage

- Automatic refresh after commit/update/merge
- Local caching of previously viewed revisions and annotate results
- Fast navigation even on large graphs
- Compact and extended graph layouts
- Collapsible branches
- Smarter tag rendering to reduce clutter

---

## Package Notes

- `CVSTreeGraph.exe` is the main application. No installation required
- `CVSTreeGraphShellExtension.dll` is optional (Explorer integration)
- `Python/CVSTreeGraph.py` is an optional WinCVS macro
- `cvs.exe` must be available in the system `PATH`

---

## Licensing

CVSTreeGraph is distributed as closed-source software.

**Free for personal use.** Download and use at no cost for personal, non-commercial purposes.

**Commercial license required for professional and team use.**
A license covers one seat and includes one year of updates.
After the first year, continued updates require an annual renewal; the application remains fully functional on the last downloaded version regardless.

For pricing and purchase options, visit the product page:
👉 **[mca-software.github.io/products/cvs-treegraph](https://mca-software.github.io/products/cvs-treegraph/)**

---

## Source Code

This repository publishes binaries only.

The source code is maintained separately.

