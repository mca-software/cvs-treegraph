# Windows Explorer Integration

## What You Can Do

- From inside the application, "Reveal in Explorer" jumps back to the currently opened file in Windows Explorer.
- You can drag a file from Explorer onto the application window to open it quickly.
- If you want tighter shell integration, Explorer can also expose an Open in CVSTreeGraph command directly in the file context menu.

## Optional Context-Menu Hook

The only part that depends on the optional Explorer shell extension is the Open in CVSTreeGraph entry in the Explorer context menu.

That integration is installed simply by enabling the feature from the Settings menu.

Reveal in Explorer and opening files by drag and drop are provided by the main application itself and remain available even when that shell hook is not installed.

If the shell extension component is not present, only the Explorer context-menu command is unavailable.
