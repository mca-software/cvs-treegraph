# Propagating Changes Across Multiple Branches

One of the most useful CVS maintenance workflows is taking the same change and replaying it across several long-lived branches. CVSTreeGraph includes shortcuts for that workflow so you do not have to manually reconstruct merge pairs every time.

## Core Idea

You can pin two revisions in the graph as merge endpoints:

- a Merge From revision
- a Merge To revision

Once both pins are set, CVSTreeGraph can run a CVS merge using the differences between those two pinned revisions.

## Typical Workflow

1. Inspect the graph and identify the two revisions that define the change you want to propagate.
2. Pin one revision as Merge From.
3. Pin the other revision as Merge To.
4. Run the action Merge differences between pinned revisions.
5. Apply the result to the current working copy or to the checked-out target branch.

## Why This Is Useful

This workflow saves time when the same fix must be applied to multiple maintenance branches. Instead of repeatedly figuring out the exact merge interval by hand, you can keep selecting source and destination revisions visually from the graph.

## What CVSTreeGraph Helps With

- Prevents using the same revision for both sides of the merge.
- Confirms the operation before running it.
- Can switch to the required sticky branch when the merge target requires a branch checkout.
- Refreshes the UI after the merge so the working state stays in sync.

## Best Fit

This feature is especially useful for teams maintaining parallel release branches where the same hotfix must be propagated more than once.