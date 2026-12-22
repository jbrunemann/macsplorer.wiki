# 10. Properties

To see the details of an item, select it and press ⌘I, choose **File › Properties**, or right-click it and choose **Properties**. With nothing selected, you get the properties of the folder you're in.

<img src="images/properties-file.png" alt="Properties of a file" width="380"> <img src="images/properties-folder.png" alt="Properties of a folder" width="380">

The window shows:

- **The name**, in a box you can type in to rename the item.
- **The type**: what kind of file it is.
- **Location**: the folder it is in.
- **Size**: for a folder, the total of everything inside it, plus how many files and folders it **Contains**. Big folders take a moment to count. The numbers go up while it counts.
- **Created, Modified, Accessed**: when the item was made, last changed and last opened.
- **Permissions**: who may **Read** the item, **Write** (change) it, and **Execute** it (run it as a program). "Owner" is you, "Group" is a group of users on your Mac, and "Others" is everyone else. Check or uncheck the boxes to change them. For a folder, once you have changed a box, **Apply to all subfolders and files** becomes available: check it and click **OK** or **Apply** to make the same change to everything inside the folder (a box you turned on is turned on there too, a box you turned off is turned off there too; the other boxes stay as they are, and a file only gets **Execute** if it could already be run). Links inside are left alone. Big folders take a moment, and the status bar says when it is done or what failed.

Click **OK** to save your changes and close the window, **Apply** to save them and keep it open, or **Cancel** to close without saving.

If you select several items first, the window shows them together: their combined size and how many files and folders they contain.

<img src="images/properties-selection.png" alt="Properties of three selected items" width="380">

### Customizing a folder

A folder's Properties window has a second tab, **Customize**, where you give the folder a color and a picture, the same way Finder's **Customize Folder** does. Finder shows the changes too, and folders you customized in Finder show up here with their settings.

<img src="images/properties-customize.png" alt="The Customize tab of a folder's Properties" width="380">

- **Color**: click a color square, or the white one with the line through it for no color. These are Finder's colors: the color is a Finder tag, so the folder also shows that tag in Finder.
- **Other...** opens the Color window for any other color: pick one of the basic colors, or click **Define Custom Colors >>** to pick from the whole range or type the numbers. **Add to Custom Colors** keeps a color in the boxes below for next time. The color you picked shows as a square next to the button. Finder only knows its own seven colors, so Finder shows the one that looks most like yours. If you change the color in Finder later, Finder's color is used from then on.
- **Emblem**: the picture drawn on the folder, on its front below the tab. Click the box and type one of two things, then look at **Preview** to see how it turns out. Leave the box empty for a plain folder.
  - **An emoji.** Press Control-Command-Space to open the Mac's emoji picker, or paste one. Emoji keep their own colors on the folder. Examples: 🚀 for a project, 🍲 for recipes, 📝 for notes, 💰 for money matters. Type one emoji only.
  - **The name of an SF Symbol.** These are Apple's built-in line pictures, such as `star.fill`, `house.fill`, `heart.fill`, `camera.fill`, `book.fill` or `figure.outdoor.cycle`. A symbol is drawn in the dark blue of the title bar, whatever the folder's color. Names are written in lowercase with dots between the words. To find a name, open the free **SF Symbols** app from Apple, or search the web for "SF Symbols" and the thing you want. If this Mac doesn't have a symbol with the name you typed, a red line under the box says so, and the folder stays without an emblem until you fix the name.
- **Preview** shows the folder as Macsplorer draws it.
- **Restore Default** takes the color and the emblem off.

<img src="images/color-dialog.png" alt="The Color window with Define Custom Colors open" width="470">

Click **OK** or **Apply** to save. Macsplorer always draws the Windows 2000 folder, in the color you picked and with the emblem on it; Finder draws its own look. **Large Icons** also shows the emblem; **List** and **Details** show only the color, and in the **Folders** pane the folders under **Favorites** show just the emblem, on the plain yellow folder (no color). The tab isn't there for apps or other packages.

On Linux the tab has colors only: no emblem, and no Finder. A colored folder is the yellow folder in its color. The color is kept with the folder itself, so it stays when you move or copy the folder within Macsplorer, but some disks (USB sticks formatted for Windows, some network drives) can't keep it; Macsplorer then says so in the status bar.

<img src="images/customized-large-icons.png" alt="Customized folders in Large Icons" width="900">

---

[← Undo](Undo) · [Contents](Home) · [Finding files →](Finding-files)
