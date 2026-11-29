# Diff Viewer

<img width="1541" height="820" alt="image" src="https://github.com/user-attachments/assets/6dbd9d75-bf6b-4f71-960c-99fbb4650e94" />

Most CVS tools already support diff between revisions.

The issue is not availability, but usability.

In typical workflows:

- diff opens in a separate window or external tool
- the relation with the revision graph is lost
- you move back and forth to reconstruct context

CVSTreeGraph keeps the comparison directly tied to the graph.

---

## Compare From The Graph

Comparisons are always relative to the currently selected node in the graph:

- with the previous revision
- with the working copy
- with a pinned revision

When the selection changes, the comparison updates accordingly.

The diff remains tied to the graph context at all times.

The revisions being compared are highligted inside the graph by a red arc arrow that visually connects them.

---

## Pinned Comparisons

One side of the comparison can be fixed while exploring others.

This is useful when:

- identifying where a regression was introduced
- comparing multiple revisions against a known baseline
- reviewing a sequence of related changes

---

## Navigation

- jump to first / next / previous / last change
- search inside the diff
- switch between side-by-side and unified views

---

## Annotate In The Diff Gutter

The **Annotate** button on the diff toolbar adds the `cvs annotate` information of the
two compared revisions to the editor gutters, so you can see at a glance who
introduced a line — and when — without leaving the diff.

- works in both side-by-side and unified views
- in unified view each row is attributed to the side it belongs to: removed
  lines to the older revision, added and unchanged lines to the newer one
- when comparing against the working copy, only the revision side is annotated —
  the working copy has no revision, so it gets no column
- hovering a revision shows its commit details; clicking it jumps to that node in
  the revision graph
- the author column can be turned off from the diff options menu

It is enabled by default, and the setting is remembered between sessions.

### Ambiguous annotations on normalized DFM files

When the DFM/FMX normalization preview is active, the text shown in the diff is
not the text CVS annotated: lines that Delphi had split are merged back together.
If a merged line comes from several different revisions, no single revision can
be attributed to it, and the gutter shows `????` on a highlighted background. The
tooltip lists the revisions involved and suggests turning off
**Preview DFM/FMX As UTF8AutoConv Normalized** to see the original, untransformed
text.

Merging lines that all belong to the same revision is not ambiguous and is
annotated normally.

---

## Diff Options

The viewer supports:

- Myers, Patience, and Histogram algorithms
- whitespace handling options
- different comparison granularities for detecting changes within the same line
- toggable case sensitiveness

Defaults are tuned for readability, but behavior can be adjusted when needed.

---

## Delphi DFM Support

DFM files tend to produce noisy diffs: non ASCII chars are encoded with numeric escape sequences, strings get split arbitrarily every 65 characters

An optional normalization preview:

- converts escape sequences into the actual unicode characters
- merges lines that have been split

The underlying file is not modified.

Note: If you want Delphi to stop producing these unreadable DFM files and use a more modern layout, have a look at this plugin: [DFMTextStabilizer](https://github.com/csm101/DFMTextStabilizer)



---

## External Tools

Comparisons can still be opened in an external diff tool, and the conflicts of a merge in a three-way merge tool.
Both are set in *Tools > Settings > External Programs*, each in a box of its own:

- **Quick settings** offers the free tools most used: WinMerge, P4Merge, KDiff3 and Meld. Choosing one fills in its
  executable (where it is installed, or where its installer puts it) and its arguments, and shows a link to its
  download page. Typing or browsing another executable selects *Custom*.
- **Diff tool arguments**: `$LEFT` (the older side: a revision, the incoming change) and `$RIGHT` (the newer side,
  often the working file). Empty, they are `"$LEFT" "$RIGHT"`, what was always passed.
- **Merge tool arguments**: `$BASE`, `$OURS` (the branch, or your working file), `$THEIRS` (the incoming change) and
  `$MERGED` (the file the result goes to); `$BASE_TITLE`, `$OURS_TITLE` and `$THEIRS_TITLE` are the titles of the
  three sides, for the tools that show one over each pane (in CVS: the pinned revisions and the branch of the working
  file).
- WinMerge as a merge tool needs a recent version, with the *Merge Result* pane enabled in its options
  (*Compare/Merge* page): the three files stay read-only above, the result is built in the pane below and saved to
  the working file.

If no merge tool is set when one is needed, CVSTreeGraph lists these tools with their download pages.

---

## Summary

The diff viewer is integrated with the revision graph and preserves context during navigation.
