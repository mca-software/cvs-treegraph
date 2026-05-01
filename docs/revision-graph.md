# Revision Graph

If you already know the old WinCVS or TortoiseCVS revision graph, the value of CVSTreeGraph is not that it shows a graph at all. The value is that it makes the same workflow usable on large, branch-heavy, long-lived CVS histories.

## What Is Better Than The Old Graph

The graph is built around the problems that usually make old CVS graph views painful in real repositories:

- too much vertical space wasted on labels and branch headers
- too many branch lines visible at once when you only care about one area
- too many similarly named release tags cluttering the same node
- too much friction when jumping to a specific revision, tag, or branch by name
- too little context when hovering a node or a diff or merge relationship
- having to close and reopen the graph continuously because repository operations or sandbox metadata changes are not reflected automatically

CVSTreeGraph addresses those points directly.

## Self-Refresh Instead Of Manual Reopen Cycles

This is another place where old CVS graph tools tend to break flow.

After commit, update, merge, sticky-target changes, or other working-copy state changes, CVSTreeGraph can refresh the graph and related state instead of leaving you with a stale picture and forcing you to close and reopen the graph window.

That includes not only operations started inside CVSTreeGraph, but also changes detected from the sandbox state itself. In practice, the application watches the relevant working-copy state around the current file and reacts when the local CVS metadata changes.

For anyone used to the classic WinCVS cycle of “do an operation, realize the graph is stale, close it, reopen it, navigate back where you were”, this is a real day-to-day improvement, not just a nice implementation detail.

## Compact Mode And Extended Mode

The graph supports a Compact mode, exposed directly in the graph canvas context menu.

Compact mode is the closer match to what long-time WinCVS or TortoiseCVS users expect from the classic CVS graph: tighter, simpler, and optimized to keep the history visible with less horizontal spread.

When Compact mode is off, the graph switches to the more extended and more informative layout. That mode reserves more room for labels, branch headers, decorations, and general readability. It does spend more space, but it also exposes more context and makes complex branch areas easier to inspect.

So the tradeoff is not “compact is modern and extended is legacy”. It is almost the opposite:

- Compact mode is the familiar old-school graph style, but cleaner and more usable.
- Extended mode is the richer view you switch to when you want more information on screen at once.

In practice:

- Compact mode is useful when you want the classic condensed graph feel.
- Extended mode is useful when you want the graph to carry more context, even at the cost of space.

## Collapsible Branches

Branches can be collapsed individually, and the graph also provides Collapse All and Expand All actions.

This matters a lot on repositories that carry years of dead release branches. Instead of forcing you to stare at every side branch forever, CVSTreeGraph lets you collapse branch subtrees and keep only the parts of the file history you actually care about visible.

Collapsing is branch-aware, not just visual hiding. The graph tracks branch keys, so collapsing a branch hides that branch and its descendants consistently. Expanding a node can also reopen collapsed ancestor scopes when needed.

This is one of the main differences from the older CVS graphs: the graph becomes navigable instead of merely drawable.

## Smarter Tag Rendering

Release-tag clutter is reduced automatically, and this matters a lot on repositories with automated build or delivery pipelines.

Many CVS repositories ended up with periodic build systems that create a new tag on every build, usually by keeping a common textual prefix and incrementing only the final numeric part. After enough time, one revision can easily collect hundreds or thousands of tags that are almost identical except for that trailing number.

That is where the old tools break down:

- WinCVS gives you no practical way to tame that flood of tags, so the node just becomes cluttered.
- TortoiseCVS can hide tags entirely, but it cannot compress the numbered series into something still visible and useful.

CVSTreeGraph takes the middle path. When a revision carries many numbered tags with a shared prefix and only the trailing numeric suffix changing, it can collapse them into compact ranges instead of listing every single tag separately.

Example style:

- instead of showing many separate tags like build123, build124, build125
- the graph can render them as a compact range such as build[123..125]

So you keep the information that the revision is heavily tagged, without wasting half the graph on repetitive numbering noise. And if you really want the old TortoiseCVS behavior, CVSTreeGraph can also hide tags completely.

## Locate By Revision, Tag, Branch Tag, Or Branch Name

The graph includes a Locate Reference workflow with typed suggestions.

You can search by typing:

- a revision number
- a normal tag name
- a branch tag name
- a branch-style reference

Suggestions appear while typing and are collected from the loaded revision numbers and tags. Once resolved, the graph can jump to the matching revision or branch target instead of forcing you to visually hunt for it.

This is the feature that makes the graph practical on very large histories: you do not need to manually pan around until you happen to find the right node.

## Popup Hints And Hover Context

The graph has real hover help, not just static labels.

Node hover hints can show contextual information for the hovered revision. There are also dedicated hover hints for graph relationships that matter during comparison and merge workflows, including:

- when the currently displayed internal diff corresponds to a diff arc
- when a merge arc indicates the two revisions involved in a merge-oriented action

That extra hover context reduces the amount of clicking needed to answer simple questions like “what pair am I diffing right now?” or “what action is associated with this arc?”.

## Better For Branch-Centric Work

The graph is also more usable when your daily work is branch-heavy rather than trunk-only.

- Named branch headers are treated as first-class graph elements.
- Branch labels can be selected directly.
- Branch-tag moves can be driven from the graph itself.
- Merge-oriented actions start from graph selections and pinned revisions instead of external bookkeeping.

This is the area where old CVS graphs usually stop at visualization, while CVSTreeGraph starts becoming an operational tool.

## Why Experienced CVS Users Usually Care

If you worked with WinCVS or TortoiseCVS for years, you already know what a simple revision graph is supposed to show. The real question is whether the graph stays useful when the file history is ugly.

CVSTreeGraph is better precisely in those ugly cases:

- many branches
- many release tags
- repeated maintenance merges
- long-lived product lines
- large histories where visual scanning alone stops working

That is where Compact mode, collapsible branches, locate-by-reference, smarter tag collapsing, and richer hover context stop being nice extras and start being the reason the graph remains usable.