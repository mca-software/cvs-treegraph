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
- Integrated revision graph, annotate viewer, and diff viewer.
- Selection-synchronized graph, annotate, and diff navigation.
- Fast rendering, smooth scrolling, and responsive interaction on large histories.
- Local caching of revisions and annotate results that have already been viewed.
- Syntax highlighting in both the diff viewer and the annotate viewer.
- Automatic graph refresh after external commit, update, or merge operations.
- One tool for viewing history, committing changes, and handling merge workflows.
- Shortcuts for propagating the same change across multiple branches.
- Drag-and-drop support for moving multiple branch tags.
- Optional DFM normalization in the diff viewer to make visual comparison easier (bonus for Delphi programmers).
- Optional integration with Windows Explorer.

## Package Notes

- `CVSTreeGraph.exe` is the main application. No installation required
- `CVSTreeGraphShellExtension.dll` is optional and is used for Explorer integration.
- `Python/CVSTreeGraph.py` is an optional WinCVS macro to invoke this tool from within WinCVS
- No BPL files are required for runtime distribution.

## Licensing And Support

CVSTreeGraph is currently distributed as closed-source software.

Binary downloads are freely available. If this tool saves you time on a real legacy CVS codebase, consider supporting continued development with a voluntary donation.

## Source Code

This repository is for published binaries and release assets.

The source code is maintained separately.
