# Propagating Changes Across Multiple Branches

Applying the same fix across multiple CVS branches is a repetitive task.

The difficulty is not the merge itself, but reconstructing the correct merge interval every time.

CVSTreeGraph makes that interval explicit and reusable.

---

## Define The Merge Interval Visually

You can pin two revisions in the graph:

- a **Merge From** revision
- a **Merge To** revision

<img width="658" height="368" alt="image" src="https://github.com/user-attachments/assets/bc5b889a-ce70-42ed-a657-369f294bb413" />

These two points define the exact set of changes to propagate.

---

## Reuse The Same Interval

Once the interval is defined, it can be reused across multiple branches.

<img width="883" height="388" alt="image" src="https://github.com/user-attachments/assets/98c34944-4576-406d-8e0f-59c86c748330" />

Typical scenarios:

- applying the same hotfix to several maintenance branches
- keeping parallel releases aligned
- repeating a known-safe change across different lines of development

The merge boundaries do not need to be recalculated each time.

---

## Stay In Context

The selection of merge endpoints happens directly on the revision graph.

This means:

- no need to reconstruct revision numbers manually
- no need to switch between tools
- no loss of context while selecting source and destination

---

## What This Avoids

Without this approach, the usual workflow involves:

- identifying the correct pair of revisions for each branch
- repeating the same reasoning multiple times
- risking inconsistencies between branches

Making the interval explicit once reduces that repetition.

---

## Related Operation: Moving Branch Tags

In some cases, instead of replaying the same change across multiple branches, you may prefer to move branch tags so they all point to a revision that already contains the fix.

See: [Moving Branch Tags](moving-branch-tags.md)

---

## Summary

The feature does not change how CVS merges work.

It makes the merge interval visible, explicit, and reusable directly from the graph.
