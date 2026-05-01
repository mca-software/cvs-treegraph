# Moving Branch Tags

CVSTreeGraph supports moving branch tags directly from the revision graph, including multi-selection workflows.
<img width="437" height="536" alt="image" src="https://github.com/user-attachments/assets/eac871a3-28f8-43c8-a2e1-fd64fd227e44" />

## What The Feature Does

- Lets you select one or more branch tags.
- Lets you drag them onto another revision in the graph.
- Validates whether the hovered revision can be used as a drop target.
- Executes the underlying CVS branch-tag move operation and refreshes the graph afterward.

## User Experience

- A drag starts only after a short movement threshold, which helps avoid accidental moves.
- When multiple branch tags are selected, the drag operation treats them as one batch.
- For batch moves, CVSTreeGraph reports progress and then refreshes the loaded history.

## Why It Matters

Branch tag maintenance is one of the more awkward parts of legacy CVS tooling. Doing it visually on top of the graph is much safer and much faster than trying to remember tag names and target revisions from raw text.

This becomes especially useful when many live branches still point to the same release of a file, a bug fix has just been applied to one corrected revision, and you want all those branches to inherit that same fix.

In strict canonical CVS workflow, you would normally extract and merge the same change into every affected branch separately. But if 20, 30, or 40 branches all started from the same base release and all need the exact same one-line or one-fix adjustment, that often produces 20, 30, or 40 different revision numbers that in practice contain identical file content.

That is where this feature becomes a deliberate hack, and for some teams it is a very practical one: instead of replaying the same merge into every branch and polluting the history with many equivalent releases, you move the branch tags so they all point at the revision that already contains the fix.

The result is that every branch now resolves to the corrected file revision without forcing you to manufacture dozens of separate CVS revisions whose contents would be identical anyway.

For teams that keep 20 to 50 branches alive at the same time, this is not a theoretical edge case. It can be part of normal daily maintenance, precisely because the canonical CVS approach is not always the best way to keep history ordered, compact, and readable.

If you are particularly strict about following the canonical CVS workflow, this feature can be disabled in the Advanced Options. So the shortcut is available for teams that need it, but it is not forced on teams that prefer to keep branch propagation fully merge-based.

## Alternative Entry Point

The same operation is also available from the CVS context menu as Move selected branch tag(s)... if you prefer a menu action over drag and drop.
