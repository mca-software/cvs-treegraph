# Propagating Changes Across Multiple Branches

One of the most useful CVS maintenance workflows is taking the same change and replaying it across several long-lived branches. CVSTreeGraph includes shortcuts for that workflow so you do not have to manually reconstruct merge pairs every time.

## Core Idea
<img width="658" height="368" alt="image" src="https://github.com/user-attachments/assets/bc5b889a-ce70-42ed-a657-369f294bb413" />

You can pin two revisions in the graph as merge endpoints:

- a Merge From revision
- a Merge To revision

Once both pins are set, CVSTreeGraph can run a CVS merge using the differences between those two pinned revisions.
<img width="883" height="388" alt="image" src="https://github.com/user-attachments/assets/98c34944-4576-406d-8e0f-59c86c748330" />

## Why This Is Useful

This "pin revisions" workflow saves time when the same fix must be applied to multiple maintenance branches. Instead of repeatedly figuring out the exact merge interval by hand, you can keep selecting source and destination revisions visually from the graph.

This feature is especially useful for teams maintaining parallel release branches where the same hotfix must be propagated more than once.
