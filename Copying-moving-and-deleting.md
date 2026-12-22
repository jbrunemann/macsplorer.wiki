# 8. Copying, moving and deleting

### Copy and Paste

1. Select the items and choose **Edit › Copy** (⌘C).
2. Go to the folder where you want them.
3. Choose **Edit › Paste** (⌘V).

You can also right-click a folder in the list and choose **Paste** to put the items straight into it.

If you paste into the folder the items came from, each copy is called "Name - Copy", then "Name - Copy (2)" and so on.

### When the name is already taken

If the folder you paste into already has an item with the same name, Macsplorer asks what to do:

<img src="images/confirm-file-replace.png" alt="The Confirm File Replace question" width="430">

- **Yes** replaces the item that's there. It isn't lost: it goes to the Trash, and ⌘Z brings it back.
- **Yes to All** replaces this one and every other item with a name that's taken, without asking again.
- **No** leaves both alone and goes on with the next item.
- **Cancel** stops. What was already copied or moved stays where it is.

When a folder goes into a folder of the same name, the two are merged: the contents end up together in one folder. If none of the names inside clash, this happens without a question. If some do, Macsplorer first asks whether to merge the folders, then asks about each file whose name is taken.

### Watching it work

When copying or moving takes more than a second, a window shows how it's going: the item it's working on, where it goes, a bar, and about how long is left.

<img src="images/copy-progress.png" alt="The Copying window" width="380">

**Cancel** (or Esc) stops it. What was already copied or moved stays where it is, and the item that was halfway is left out completely: no half-copied files. If that item was replacing one with the same name, the old one is put back.

### Cut and Paste (moving)

Use **Edit › Cut** (⌘X) instead of Copy to move the items. They are shown faded until you paste them somewhere. If the destination already has an item with the same name, Macsplorer asks first, as described above.

### Dragging

You can also move items by dragging them with the mouse. Press on an item (or on one of several selected items), hold the button and move: the items follow the pointer, faded. A folder you move over is highlighted, and letting go puts the items into it. Letting go over empty space in the list puts them into the folder you're looking at. Folders in the Folders pane take items too, and a closed one opens if you hold the pointer over it for a moment.

<img src="images/drag-items.png" alt="Two files dragged onto the Pictures folder" width="560">

What happens depends on where the items go, as in Finder:

- On the same disk they are **moved**.
- To another disk (a USB stick, a network drive) they are **copied**.
- Hold **⌥ Option** while letting go to copy instead, or **⌘ Command** to move.
- Hold **⌥ Option** and **⌘ Command** together to make a **shortcut** instead: a small file that opens the original. It's called "Name - Shortcut".

The pointer shows what will happen: a plus sign for a copy, a little arrow for a shortcut, and a "no" sign where the items can't go, such as onto a file or into the folder they came from. Press **Esc** while dragging to call it off. A drag into a Macsplorer window can be undone with ⌘Z like any other move or copy.

Drag items out of the window to put them in a Finder window, on the desktop, into another Macsplorer window or another app, or onto the Trash in the Dock. Items dragged from Finder can be dropped on Macsplorer in the same way.

On Linux, files dragged from another file manager such as Nautilus go into the folder you're looking at: moved when they are on the same disk, copied otherwise. This works in an X11 session, or on Wayland when Macsplorer is started with `WINIT_UNIX_BACKEND=x11`. Dragging out of the window isn't there yet; use Copy and Paste inside Macsplorer.

### Between windows and Finder

Copy and Cut use the Mac's own clipboard, so you can copy in one Macsplorer window and paste in another, or copy in Finder and paste in Macsplorer, and the other way round.

Finder has no Cut. Items you cut in Macsplorer are pasted as copies in Finder; to move them there, use **Edit › Move Item Here** (⌥⌘V) in Finder. The same goes for Macsplorer: items copied (or cut with a helper such as Command X) in Finder are pasted here as copies, and **Edit › Move Here** (⌥⌘V) moves them instead. It is also in the right-click menus.

### Copy as Path

**Edit › Copy as Path** (⌘⌥C) copies the full location of the selected items as text, for pasting into an email, a document or a chat.

### Delete

Select the items and press the forward **Delete** key (⌦), press ⌘⌫, or choose **Edit › Delete**. They go to the Trash, just as in Finder, so you can get them back with Undo or from the **Trash** in the Folders pane.

#### Deleting for good

To skip the Trash, hold **Shift** while you press Delete (⇧⌦) or hold Shift while a menu is open: **Delete** in the Edit menu and in an item's menu then reads **Delete Permanently** (⇧⌦), as Finder's Move to Trash turns into Delete Immediately when you hold Option. Windows Explorer uses Shift for this too. On a Mac, ⌥⌘⌫ (Finder's Delete Immediately) does the same. Macsplorer always asks "Are you sure you want to delete…?" first, and if you say Yes the items are gone: they don't go to the Trash and **Undo** can't bring them back.

A big folder takes a while. A **Deleting...** window with a progress bar and **Cancel** appears after a second. Macsplorer removes many files at once, so it is usually quicker than `rm -rf`. Cancel stops where it is; what was already deleted stays deleted. If an item can't be deleted (a locked folder, say) the delete stops there and the status bar names the item.

macOS keeps the Trash private. The first time you open it, Macsplorer may say "Operation not permitted". To allow it, open **System Settings › Privacy & Security › Full Disk Access**, switch on Macsplorer (or the terminal you started it from), and start Macsplorer again.

---

[← Renaming](Renaming) · [Contents](Home) · [Undo →](Undo)
