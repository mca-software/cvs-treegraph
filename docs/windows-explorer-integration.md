# Windows Explorer Integration

## What You Can Do

- From inside the application, "Reveal in Explorer" jumps back to the currently opened file in Windows Explorer.
- You can drag a file from Explorer onto the application window to open it quickly.
- If you want tighter shell integration, Explorer can also expose an Open in CVSTreeGraph command directly in the file context menu.

## Optional Context-Menu Hook

The only part that depends on the optional Explorer shell extension is the Open in CVSTreeGraph entry in the Explorer context menu.

The entry appears on files tracked by CVS and, since version 1.0.0.30, on the files of a Git working copy (see [Git support](git-support.md)). It does not appear on the files Git keeps inside the `.git` folder, nor on files outside any CVS sandbox or Git repository.

That integration is installed simply by enabling the feature from the Settings menu.

Reveal in Explorer and opening files by drag and drop are provided by the main application itself and remain available even when that shell hook is not installed.

If the shell extension component is not present, only the Explorer context-menu command is unavailable.

## SourceTree Custom Action

Since version 1.0.0.31, if SourceTree is installed, CVSTreeGraph can add itself to its **Custom Actions**: right-click
a file in SourceTree, then *Custom Actions > CVSTreeGraph*. The action starts CVSTreeGraph with `--detach`, so
SourceTree does not wait for it to be closed.

- At its first start CVSTreeGraph offers the action (and the Explorer context menu), once per copy of the program;
  both can be turned on or off later in *Tools > Settings > Advanced features*.
- SourceTree reads its custom actions only when it starts: restart it to see the change.
