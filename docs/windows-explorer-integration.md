# Windows Explorer Integration

Windows Explorer integration is optional. If you want CVSTreeGraph to participate in normal Windows file browsing workflows, the release package can include the required Explorer integration DLL.

## What It Includes

- Optional shell extension support through CVSTreeGraphShellExtension.dll.
- Optional Explorer context menu integration that can be enabled or disabled.
- A Reveal in Explorer command inside the application.
- Support for opening files by dropping them onto the main window.

## What The User Gets

- You can expose CVSTreeGraph directly from Explorer for supported file-based workflows.
- From inside the application, Reveal in Explorer jumps back to the currently opened file in Windows Explorer.
- Dragging a file from Explorer onto the application window provides a fast way to open a new target without browsing manually inside the app.

## Why It Is Optional

Some teams want a completely self-contained executable with no Explorer hooks. Others want CVSTreeGraph to feel like a normal part of the Windows shell. Keeping the integration optional lets you choose the lighter or more integrated setup.

## Deployment Note

Explorer integration depends on the shell extension DLL being present next to the main executable. If the DLL is not available, the application can report that the Explorer integration component is missing.