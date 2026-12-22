# 12. Making it your own

All of these are in the **View** menu.

<img src="images/view-menu.png" alt="The View menu" width="500">

| Option | What it does |
|---|---|
| **Explorer Bar › Folders** | Shows or hides the Folders pane. |
| **Large Icons, List, Details** | Picks a view (see [Choosing how files are shown](Choosing-how-files-are-shown)). |
| **Text Size** | Makes everything bigger (see below). |
| **File name extensions** | Shows the ending of file names, such as `.pdf` or `.jpg`. When you hide them, an ending is still shown where hiding it could be misleading, such as an app named `Invoice.pdf.app`. |
| **Hidden files and folders** | Shows the items your Mac normally hides, such as settings files whose names start with a dot. They appear faded so you can tell them apart. On Linux this also covers names listed in a folder's `.hidden` file and backup files ending in `~`, as in Nautilus. |
| **Special files in color** | Turns the [colored names](Choosing-how-files-are-shown#colored-names) on or off. |
| **Dark mode** | Light text on a dark background. |
| **Expand to open folder** | Lets the Folders pane follow you to the folder you're in. |
| **Natural number sorting** | Sorts numbers in names by their value, so "File 2" comes before "File 10". Turn it off to sort letter by letter. |
| **Mix folders and files** | Sorts folders in between the files instead of putting them all at the top. |
| **Calculate folder sizes** | Shows in the Size column how much each folder holds (see below). Macsplorer remembers this choice. |
| **Click to rename** | Clicking the name of a selected item, then waiting a moment, starts [renaming](Renaming) it. Turn it off if that happens when you don't want it; **F2** and **Rename** still work. Macsplorer remembers this choice. |
| **Refresh** | Reloads the list. |

<img src="images/hidden-items.png" alt="Hidden files shown faded" width="900">

### Folder sizes

Folders normally have nothing in the Size column. Choose **View › Calculate folder sizes** to see how much each one holds, for example to find out what is filling up your disk. Click the **Size** heading to put the biggest first.

- **What is counted**: everything inside the folder and its subfolders, hidden files too. Links aren't followed, so what they point to isn't counted.
- **Sizes appear one by one.** Macsplorer counts in the background, a few folders at a time, and you can keep working. A folder stays blank until its size is known. If you sort by Size, the rows move as the sizes come in.
- **Reloading counts again.** When the list reloads, you see the earlier sizes until the new ones are ready. Going to another folder stops the counting for the one you left.
- **Folders you aren't allowed to open are skipped**, so a folder that contains some can show less than it really holds.
- **Inside zip and tar files** folder sizes aren't calculated.

Very big folders, such as your whole home folder, can take a while. Turn the option off if you don't need it.

### Text Size

If the text is too small to read comfortably, choose **View › Text Size** and pick **Large (125%)**, **Larger (150%)** or **Largest (200%)**. Everything grows together, the text as well as the icons, buttons and spacing, so the window keeps its look. **Normal (100%)** sets it back.

<img src="images/view-menu-text-size.png" alt="The Text Size menu" width="500">

You can also press **⌘+** to go one size up, **⌘−** to go one size down, and **⌘0** to return to Normal. You may want to make the window bigger after choosing a larger size.

<img src="images/text-size-larger.png" alt="Macsplorer at 150% text size" width="900">

### Using another terminal

**Open in Terminal** starts the Terminal app. To use another one, add its app name to `~/Library/Application Support/macsplorer/settings.json`, for example `"terminal": "iTerm"` or `"terminal": "Ghostty"`. The name is the one shown in the Applications folder, without `.app`. **Help › Open config file** opens that file in your text editor. The next **Open in Terminal** uses it, no restart needed. If the name is wrong, the status bar says so.

### Choosing which app opens which files

The **Open With** dialog remembers one app per kind of file (see chapter 6). You can also set several at once by editing `~/Library/Application Support/macsplorer/settings.json` (**Help › Open config file** opens it). Add an `associations` list that matches a file type to an app. For example, to open all the common picture formats in Preview:

```json
"associations": {
  "public.jpeg": "/System/Applications/Preview.app",
  "public.png": "/System/Applications/Preview.app",
  "com.compuserve.gif": "/System/Applications/Preview.app",
  "public.tiff": "/System/Applications/Preview.app",
  "com.microsoft.bmp": "/System/Applications/Preview.app",
  "public.heic": "/System/Applications/Preview.app",
  "org.webmproject.webp": "/System/Applications/Preview.app",
  "public.svg-image": "/System/Applications/Preview.app"
}
```

Each line is a file type, then the app's full path. File types are the names macOS uses for them, so `.jpg` and `.jpeg` files are both `public.jpeg`. Each type needs its own line. To find the name for another kind of file, run `mdls -raw -name kMDItemContentType` followed by a file's path in Terminal, or tick **Always use this program** once in the Open With dialog and look at the line it adds.

Keep the commas between lines and put the list inside the outer `{ }`. A mistake in the file makes Macsplorer ignore all your settings until it is fixed. A change counts the next time you open a file, no restart needed. If the app is no longer installed, the file opens the normal way.

### Dark mode

<img src="images/window-dark.png" alt="Macsplorer in dark mode" width="900">

Macsplorer remembers your text size, dark mode, columns, view, sort order and window size the next time you open it. Windows that are already open pick up a change the next time they're opened.

---

[← Finding files](Finding-files) · [Contents](Home) · [Keyboard shortcuts →](Keyboard-shortcuts)
