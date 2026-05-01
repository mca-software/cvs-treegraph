# CVSTreeGraph

Modern replacement for the obsolete revision graph tools in WinCVS and TortoiseCVS.

<img width="1541" height="1276" alt="image" src="https://github.com/user-attachments/assets/b9b4853a-ac3e-4f7d-9672-da7e0c5f0381" />


This repository publishes Windows binaries and release assets for CVSTreeGraph. It exists for one reason: to make working on legacy CVS repositories feel faster, cleaner, and far less painful.

## Download

Download the latest build from the Releases page.

Each release package contains:

- `CVSTreeGraph.exe`
- `CVSTreeGraphShellExtension.dll`
- `Python/CVSTreeGraph.py`
- `README.TXT`

## Why This Exists

The old revision graph tools in WinCVS and TortoiseCVS did their job for years, but they are frozen in another era. CVSTreeGraph is built to be the modern, high-performance alternative for teams that still live on CVS.

## Highlights

- Modern light and dark UI themes.
- Modern docking user interface with configurable multiple layouts.
- Integrated [revision graph](docs/revision-graph.md), [annotate viewer](docs/annotate-viewer.md), and [diff viewer](docs/diff-viewer.md).
- Selection-synchronized graph, annotate, and diff navigation.
- Very fast rendering, smooth scrolling, and responsive interaction on large histories.
- Local caching of revisions and annotate results that have already been viewed.
- Syntax highlighting in both the diff viewer and the annotate viewer.
- Automatic graph refresh after commit, update, or merge operations, and after working-copy metadata changes that would otherwise force you to close and reopen the graph in older tools.
- One tool for viewing history, committing changes, and handling merge workflows.
- [Shortcuts for propagating the same change across multiple branches](docs/propagating-changes-across-branches.md).
- [Drag-and-drop support for moving multiple branch tags](docs/moving-branch-tags.md).
- Optional DFM normalization in the diff viewer to make visual comparison easier, using the same approach as [DFMTextStabilizer](https://github.com/csm101/DFMTextStabilizer); that separate Delphi plugin actually changes the DFM text format produced by Delphi itself, while CVSTreeGraph applies it only as a diff preview.
- [Optional integration with Windows Explorer](docs/windows-explorer-integration.md).

## Package Notes

- `CVSTreeGraph.exe` is the main application. No installation required
- `CVSTreeGraphShellExtension.dll` is optional and is used for Explorer integration.
- `Python/CVSTreeGraph.py` is an optional WinCVS macro to invoke this tool from within WinCVS
- No BPL files are required for runtime distribution.
- CVSTreeGraph assumes that `cvs.exe` is installed and available in the system `PATH`.

## Licensing And Support

CVSTreeGraph is currently distributed as closed-source software.

Binary downloads are freely available. If this tool saves you time on a real legacy CVS codebase, consider supporting continued development with a voluntary donation.

## Source Code

This repository is for published binaries and release assets.

The source code is maintained separately.
