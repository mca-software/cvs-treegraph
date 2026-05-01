# Revision Graph

If you already know the old WinCVS or TortoiseCVS revision graph, the value of CVSTreeGraph is not that it shows a graph at all. The value is that it makes the same workflow usable on large, branch-heavy, long-lived CVS histories.

## CVSTreeGraph is FAST

Old tools have very inefficent layout and rendering engines, making it really painful to navigate big graphs containing many revisions, tags and branches. CVSTreeGraph rendering and scrolling is very fast and smooth: you can actually "swipe" through the whole graph without any flickering or lagging.

## Self-Refresh Instead Of Manual Reopen Cycles

This is another place where old CVS graph tools tend to break flow.

After commit, update, merge, sticky-target changes, or other working-copy state changes, CVSTreeGraph refreshes the graph and the related state **automaticaly** instead of leaving you with a stale picture and forcing you to close and reopen the graph window.

That includes not only operations started inside CVSTreeGraph, but also changes detected from the sandbox state itself. In practice, the application watches the relevant working-copy state around the current file and reacts when the local CVS metadata changes.

For anyone used to the classic WinCVS cycle of “do an operation, realize the graph is stale, close it, reopen it, navigate back where you were”, this is a real day-to-day improvement, not just a nice implementation detail.

## Compact Mode 
<img width="543" height="1165" alt="image" src="https://github.com/user-attachments/assets/d9497709-bc33-4c12-aad6-d602a1a4bcea" />

## ... And Extended Mode
<img width="538" height="1162" alt="image" src="https://github.com/user-attachments/assets/e86f18e9-4e02-4cb4-aedd-525db082335c" />

The graph supports a Compact mode, exposed directly in the graph canvas context menu.

Compact mode is the closer match to what long-time WinCVS or TortoiseCVS users expect from the classic CVS graph: tighter, simpler, and optimized to keep the history visible with less horizontal spread.

When Compact mode is off, the graph switches to the more extended and more informative layout. That mode reserves more room for labels, branch headers, decorations, and general readability. It does spend more space, but it also exposes more context and makes complex branch areas easier to inspect.

## Collapsible Branches

Branches can be collapsed individually, and the graph also provides Collapse All and Expand All actions.

## Smarter Tag Rendering

<img width="292" height="182" alt="image" src="https://github.com/user-attachments/assets/8a8f5e32-ced2-485b-8fd6-86bc9d183f31" />

Release-tag clutter is reduced automatically, and this matters a lot on repositories with automated build or delivery pipelines.

CVSTreeGraph still allows you to totally hide tag indicators, but it can also show them while collapsing consecutively numbered tags in a single tag indicator. In the above image the label `T12_46_[75..117]` is placed instead of all the separate tags that range from `T12_46_75` to `T12_46_117`: both WinCVS and TortoiseCVS would have rendered explicitly with many tag indicators.. and they would have been very slow at it.

## Locate By Revision, Tag, Branch Tag, Or Branch Name

<img width="1145" height="484" alt="image" src="https://github.com/user-attachments/assets/87204e9e-b5b7-465a-84cc-539c5e79a477" />

## Popup Hints And Hover Context
<img width="702" height="426" alt="image" src="https://github.com/user-attachments/assets/09b59bec-6a7c-434e-bab1-66f7d6f5bdfe" />

