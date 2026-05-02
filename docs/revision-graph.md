# Revision Graph

The problem is not that CVS has a graph.

The problem is that every existing CVS graph tool becomes unusable as soon as the repository gets real.

- too many branches → unreadable
- too many tags → visual noise
- too many revisions → slow, laggy, painful to navigate

If you worked with WinCVS or TortoiseCVS long enough, you already know this.

CVSTreeGraph is built specifically to fix that.

---

## Built For Large, Ugly Histories

This is not a “nice demo graph”.

This is designed for repositories with:
- long-lived maintenance branches
- dozens of parallel releases
- years of accumulated history

You can scroll through the entire graph smoothly.

No lag. No flicker. No redraw glitches.

---
## Visual preview of where your local changes will go

If your working copy contains uncommitted changes, CVSTreeGraph shows them as a new node in the graph.

This node is positioned exactly where the next revision would appear after a commit.

To compare your local changes with the last committed revision:

- keep the diff viewer in "compare with previous" mode
- select this "virtual" revision node

This lets you compare your working copy against the previous revision directly from the graph.

<img width="1351" height="357" alt="image" src="https://github.com/user-attachments/assets/3e8a571a-9744-4526-8362-4a4cfabd5e90" />


## No More Reopen Cycles

Classic workflow:
- do a commit or merge
- graph becomes stale
- close graph
- reopen graph
- find your place again

CVSTreeGraph removes that loop completely.

The graph refreshes automatically after:
- commit
- update
- merge
- working copy changes

You always see the current state without losing context.

---

## Compact Or Expanded — Your Choice

<img width="543" height="1165" alt="image" src="https://github.com/user-attachments/assets/d9497709-bc33-4c12-aad6-d602a1a4bcea" />

Compact mode:
- tighter layout
- closer to WinCVS expectations
- optimized for scanning large histories

---

<img width="538" height="1162" alt="image" src="https://github.com/user-attachments/assets/e86f18e9-4e02-4cb4-aedd-525db082335c" />

Extended mode:
- more spacing
- better readability
- more room for labels and metadata

---

## Collapse What You Don’t Care About

Branches can be collapsed individually.

Or you can collapse everything and expand only what matters.

This is essential when dealing with repositories that never cleaned up old branches.

---

## Tag Clutter Under Control

<img width="292" height="182" alt="image" src="https://github.com/user-attachments/assets/8a8f5e32-ced2-485b-8fd6-86bc9d183f31" />

Automated systems often generate hundreds of tags.

Classic tools render them literally → visual chaos.

CVSTreeGraph groups consecutive tags automatically:

`T12_46_[75..117]`

Instead of flooding the graph with dozens of identical labels.

---

## Jump Exactly Where You Need

<img width="1145" height="484" alt="image" src="https://github.com/user-attachments/assets/87204e9e-b5b7-465a-84cc-539c5e79a477" />

You can locate directly by:
- revision number
- tag
- branch tag
- branch name

No manual scrolling across the entire graph.

---

## Context Without Clicking Everywhere

<img width="702" height="426" alt="image" src="https://github.com/user-attachments/assets/09b59bec-6a7c-434e-bab1-66f7d6f5bdfe" />

Hovering nodes gives you:
- commit message
- author
- timestamp

Enough context to decide what to inspect next, without opening dialogs.

---

## The Bottom Line

Other CVS graph tools technically “work”.

Until they don’t.

CVSTreeGraph is designed so that the graph remains usable even when the repository stops being small and clean.
