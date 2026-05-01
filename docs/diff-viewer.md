# Diff Viewer

The diff viewer is the built-in comparison tool inside CVSTreeGraph. It is designed to make revision-to-revision comparisons fast to open and easy to navigate.

<img width="1541" height="820" alt="image" src="https://github.com/user-attachments/assets/6dbd9d75-bf6b-4f71-960c-99fbb4650e94" />

## Compare Modes

CVSTreeGraph supports three main ways to compare the currently selected revision:

- Compare selected with previous revision.
- Compare selected with working copy.
- Compare selected with a pinned revision.

Pinned comparison is useful when you want to keep one side fixed and browse multiple candidate revisions against it.

## Navigation And Reading

- Jump to first, previous, next, and last change from the header controls.
- Search inside the diff with the built-in Find action.
- Switch between side-by-side and unified views depending on what is easier to read.
- Open the same comparison in an external diff tool if you prefer another viewer.

## Diff Tuning Options

The internal viewer exposes several comparison controls so you can adapt the output to the kind of file you are reading:

- Myers, Patience, or Histogram diff algorithms.
- Character, word, or prefix-suffix comparison granularity.
- Whitespace handling options.
- Optional DFM normalization preview to reduce noise in Delphi form comparisons.

In preview mode, CVSTreeGraph applies the same DFM normalization approach implemented by the downloadable Delphi plugin [DFMTextStabilizer](https://github.com/csm101/DFMTextStabilizer). The normalization is used only for the comparison view, so you get the cleaner, more stable DFM text layout without rewriting the actual file on disk.

## Why This Helps

Old CVS workflows often force you to bounce between logs, exports, and external tools just to understand one change. CVSTreeGraph keeps that loop short by letting you move from graph selection to readable diff immediately, while preserving context about which revisions and branches you are comparing.
