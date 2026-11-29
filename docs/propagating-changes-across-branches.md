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

## Resolving Conflicts

A merge can leave conflicts in the working file: CVS marks them with `<<<<<<<`, `=======` and `>>>>>>>` lines, which
show your side and the incoming one, without the base. Since 1.0.0.31, when the working file holds conflict markers,
the **Local Changes** node has a **Resolve Conflicts** submenu:

- **With 3-way merge tool...**: opens your merge tool with all three sides. The base is the **Merge From** revision,
  the incoming side is the **Merge To** revision, your side is the working file as it was right before the merge; the
  result is written to the working file. With a tool that shows titles (WinMerge, set from Quick settings), the
  panes read *Pinned "To" 1.16 (aka: Incoming)*, *Pinned "From" 1.15 (aka: Base)* and the branch of the working file
  *(aka: Mine)*.
- **With External Diff...**: the incoming revision against the working file, to edit it by hand.
- **Ask Claude Code in new session...**: starts Claude Code in a console of its own, in the outermost folder of the
  sandbox that holds instructions for Claude (`CLAUDE.md`, `AGENTS.md` or `.claude`), with a request that explains
  the merge and names the three files.
- **Copy prompt for existing session (better)...**: the same request on the clipboard, for a session that already
  knows what you are doing.

CVSTreeGraph remembers the merges it made, also after it is closed, until no marker is left in the file. Conflicts
left by a merge or an update made elsewhere (WinCVS, the command line) have no known base: the merge tool cannot be
used on them, the external diff and Claude Code can.

The merge tool is set in *Tools > Settings > External Programs*: see [External tools](diff-viewer.md#external-tools).

---

## Related Operation: Moving Branch Tags

In some cases, instead of replaying the same change across multiple branches, you may prefer to move branch tags so they all point to a revision that already contains the fix.

See: [Moving Branch Tags](moving-branch-tags.md)

---

## Summary

The feature does not change how CVS merges work.

It makes the merge interval visible, explicit, and reusable directly from the graph.
