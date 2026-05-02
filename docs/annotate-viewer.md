# Annotate Viewer

<img width="1181" height="1264" alt="image" src="https://github.com/user-attachments/assets/685fee08-e132-4698-a10b-4aedcb45c855" />


`cvs annotate` already exists.

The problem is that WinCVS or TortoiseCVS do nothing useful to improve the raw output of the cvs command: they just execute the command and open it in a simple text viewer. 
This quickly becomes hard to use:

- long outputs
- hard to correlate lines with revisions
- constant need to jump back to the graph to understand context

CVSTreeGraph keeps annotate usable by integrating it directly with the revision graph.

---

## Annotate From The Selected Revision

The annotation is always relative to the currently selected node in the graph.

When the selection changes, the annotate view updates accordingly.

This keeps blame information aligned with what you are inspecting, without manual reloads.

---

## Readable Code, Not Raw Output

- syntax highlighting based on file type
- proper code editor instead of plain text output

You read the file as code, not as a dump.

---

## Revision Context In The Gutter

Each line shows:

- revision
- author
- timestamp

The information stays visible while you read the code.

---

## Navigate Between Code And History

<img width="677" height="610" alt="image" src="https://github.com/user-attachments/assets/1d161579-bcdf-4c3d-bc7d-c31c9b6930d4" />

- clicking a line’s revision jumps to the corresponding node in the graph.
- you can move from code → revision → diff without searching manually

This removes the typical back-and-forth between separate tools.

(in the above image you can see what happens if you click on a revision number in the gutter of the annotate viewer: the graph gets scrolled to make the corresponding revision visible and it gets highlighted by an arrow. This arrow fades away in a couple of seconds)

---

## Inspect Without Interrupting Flow

Hovering over gutter entries shows:

- commit message
- additional revision details

You can decide what to inspect next without opening extra dialogs.

---

## Navigation

- find text
- go to line
- next / previous occurrence of the selected revision

---

## Summary

The annotate viewer keeps blame information readable and directly connected to the revision graph.

It is designed to reduce context switching when inspecting code history.
