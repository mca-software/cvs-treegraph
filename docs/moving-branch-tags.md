# Moving Branch Tags

<img width="437" height="536" alt="image" src="https://github.com/user-attachments/assets/eac871a3-28f8-43c8-a2e1-fd64fd227e44" />

CVS allows moving branch tags, but doing it from the command line or classic tools is error‑prone and disconnected from the actual history.

CVSTreeGraph exposes the operation directly on the revision graph.

---

## Select And Move

- select one or more branch tags
- drag them onto a target revision

The drop target is validated before the operation is executed.

For multiple selections, the move is applied as a single batch.

---

## What This Does (And What It Doesn’t)

Moving a branch tag **repoints the branch head** to a different revision.

- it does **not** create a new revision
- it does **not** merge changes
- it simply changes where the branch resolves

This is a deliberate deviation from strictly merge-based workflows.

---

## When It Is Useful

Typical case:

- many active branches point to the same base release
- a small fix is applied once
- the same fix is required on all those branches

Instead of creating identical revisions on each branch, you can move their tags so they all point to the revision that already contains the fix.

Result:

- fewer redundant revisions
- more compact history
- less maintenance work

---

## Trade-Offs

This approach is practical, but it changes history semantics:

- branch heads move without explicit merge commits
- history may not reflect how the change was propagated

For teams that require strict traceability, a merge-based approach may be preferred.

---

## Safety And Feedback

- drag starts only after a small movement threshold (to avoid accidental moves)
- invalid targets are rejected
- the "move branch" does not start immediately on "drop": it shows a confirmation dialog.
- batch operations report progress and refresh the graph

---

## Alternative Entry Point

The same operation is available via context menu:

`Move selected branch tag(s)...`

---

## Related Workflow

If you prefer to propagate changes using merges instead of moving tags, see:

[Propagating Changes Across Multiple Branches](propagating-changes-across-branches.md)

---

## Summary

Moving branch tags provides a fast, visual way to realign multiple branches to an existing revision.

Use it when reducing duplication matters more than preserving strictly merge-based history.
