# 3. Getting around

### The Folders pane

The tree on the left has two sections:

- **Favorites**: your home folder, Desktop, Downloads, Documents, Pictures, Music, Movies, Applications and the Trash. Shortcuts (symbolic links) to folders that you keep directly in your home folder are listed too, just above the Trash.
- **Locations**: your Mac, shown by its own name with a little monitor icon (it is only a label, nothing opens from it), then your Mac's disk, plus any USB sticks, external drives or network disks you have connected. As in Windows 2000's My Computer, each kind of drive has its own icon: a gray drive for the Mac's own disk, the same with a slot for USB sticks, external drives and mounted disk images, a disc over a drive for CDs and DVDs, and a drive with a cable for disks on the network.

Click a folder's name to open it. Click the small **+** box (or double-click the name) to unfold the folders inside it without leaving where you are, and **−** to fold them away again. With the keyboard, the arrow keys move up and down, → unfolds and ← folds, + and − do the same without moving, Home and End jump to the first and last folder, and Page Up and Page Down move a pageful at a time. Typing the first letters of a folder's name jumps to it, among the folders you can see. When you move with the keys, the folder opens on the right half a second after you stop, so you can run through the tree quickly without waiting for every folder on the way.

As you move around, the tree follows you: it unfolds to and highlights the folder you're in. To turn that off, uncheck **View › Expand to open folder**.

Right-click a folder in the tree for **Open**, **Properties**, and **Eject** for disks you can safely remove. **File › Eject** does the same for the disk the open folder is on, and is dimmed when that disk can't be ejected (your Mac's own disk). The menu also has **Expand to current folder**, which takes the tree back to the folder you're looking at: it unfolds the way there, selects the folder and scrolls it into the middle. Use it when you have scrolled or folded the tree away, or when **Expand to open folder** is off. It's in the menu for empty space in the pane too.

To hide the pane and give the files more room, click **Folders** on the toolbar or the **×** at the top of the pane. Click **Folders** again to bring it back.

### The address bar

The address bar shows the path of the folder you're in, written the way you would type it. Your home folder is written as **~**, as in Terminal, so `~/Documents/Taxes` is the Taxes folder inside your Documents. When the path is too long to fit, its first part is cut off and the end, the folder you're in, stays. Rest the pointer on the path to see it in full, for example `/Users/yourname/Documents/Taxes`.

To go somewhere else by path, click the address bar or press ⌘L (F4 and ⌥D work too), type the location and press Enter (or click **Go**). The path starts out in the form you can type back: inside your home folder it is written with a **~**, so `~/Documents` is your Documents folder and `~` alone is your home folder. Paths outside it are written in full. Only a **~** on its own or followed by `/` means your home folder. `~name`, another user's home folder in a shell, is not looked up and is taken as typed. Quotes around a pasted path, as Terminal or **Copy as Path** add them, are left out. If you type the path of a file, Macsplorer opens the folder that holds it and selects the file. Press Esc to stop typing and go back to the folder you're in.

While you type a folder's path, Macsplorer guesses the folder you mean and shows the rest of its name in gray after what you typed, as the Fish shell does. Press → , End or Tab to accept it (Tab only does this while a guess is showing; otherwise it moves on to the search box as always), and the name and a `/` are filled in; keep typing to ignore it. After you press Backspace or Delete there is no guess until you type again, so it doesn't bring back what you just deleted.

To see what is in the folder you are typing without leaving the field, press ↓. The file list below then shows the guessed folder, or the folder you have typed so far, and keeps following what you type. Nothing is opened yet: press Enter to go there, or Esc to get your own folder back. Enter and **Go** always use exactly what you typed. The guess is a folder inside the folder you have typed so far, and it appears once you type the first letter of the name. You don't have to type accents: **A** finds **Äpfel**, as long as no folder starts with a plain **A**. A hidden folder is only guessed when you start its name with a dot.

### Go To Folder

To get to a folder without clicking through the tree or typing its whole path, press **⇧⌘G** (or choose **View > Go To Folder...**). A small window opens with a box and a list. Type a few letters of the folder's name and the list narrows to the folders that contain those letters in that order: **dwn** finds **Downloads**. The best match comes first, with names that start with what you typed ahead of the rest, then the others in this order: folders you have been to in this window (latest first), the places in the Folders pane such as Desktop and your disks, the folders open in the Folders pane, and the folders in the current folder. Each shows where it is in gray. Type a **/** to match on the whole path instead.

**↑** and **↓** (or **Ctrl+P** and **Ctrl+N**) move through the list, Page Up and Page Down move eight at a time, **Enter** or a double-click goes there, and **Esc** closes the window. On Linux, the shortcut is **Ctrl+Shift+G**.

### Back, Forward and Up

- **Back** returns to the folder you were in before, and **Forward** goes ahead again after going back. The small arrow beside each one shows a list of the places you've been, so you can jump several steps at once.
- **Up** goes to the folder that contains the current one.
- **Refresh** reloads the list and the Folders pane. You rarely need it: when another program adds, removes, renames or changes files in the folder you're looking at, or in a folder that is open in the Folders pane, Macsplorer updates by itself within a second.

---

[← The window at a glance](The-window-at-a-glance) · [Contents](Home) · [Choosing how files are shown →](Choosing-how-files-are-shown)
