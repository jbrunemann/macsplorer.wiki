# 4. Choosing how files are shown

Pick a view under **View**, or with the **Views** button at the right of the toolbar.

<img src="images/views-menu.png" alt="The Views button and its menu" width="700">

### Details

A table with one row per item and columns for its name, size, the date it was last changed and its attributes. This is the view the app starts in.

- **Sort** by clicking a column heading. Click it again to reverse the order. Name and the other columns start from A to Z or oldest first; Size and Modified start with the biggest and the newest. The small triangle shows which column is sorted and in which direction.
- **Resize a column** by dragging the line between two headings. Double-click the line to make the column just wide enough for its contents. Press Esc during the drag to cancel.

**Choosing columns.** Right-click any column heading to turn columns on or off.

<img src="images/header-menu.png" alt="The column heading menu" width="900">

The available columns are:

| Column | Shows |
|---|---|
| **Name** | The item's name. This one is always shown. |
| **Size** | How big a file is. Folders are left blank unless you turn on **View › Calculate folder sizes**. |
| **Type** | What kind of file it is, for example "Plain Text Document". |
| **Modified** | When it was last changed. |
| **Attributes** | Who may read, change or run it (see [Properties](Properties)). |
| **Comment** | The comment you gave it in Finder's Get Info window. |
| **Created** | When it was made. |
| **Accessed** | When it was last opened. |
| **Owner**, **Group** | Which user and group it belongs to. |
| **Branch** | The Git branch of a folder that is a Git repository, with the branch symbol in front. Blank for everything else. |

Choose **Reset Sorting and Widths** at the bottom of that menu to sort by name again and give every column its original width. The columns you have shown stay as they are.

Choose **More...** above it for the **Column Settings** window. There you can check and uncheck columns, put them in a different order with **Move Up** and **Move Down**, and type an exact width for the selected column.

<img src="images/column-settings.png" alt="The Column Settings window" width="352">

Your columns, their order and their widths are the same in every folder and every window, and Macsplorer remembers them for next time.

### Large Icons

Big icons laid out in rows, with the names underneath. Long names are cut short after two lines. Click one to see its full name.

<img src="images/large-icons.png" alt="Large Icons view" width="900">

### List

Small icons with names, arranged in columns that run from top to bottom. When there are more items than fit, the list scrolls sideways.

<img src="images/list.png" alt="List view" width="900">

### What the icons tell you

- **Yellow folders** are folders. The ones in your Favorites carry a small symbol, the same one Finder uses for them.
- **A zipper** marks zip and tar archives: on a folder in Large Icons, on a paper page in the List and Details views. Show Package Contents opens them as a folder (see [Archives](Opening-files#archives-zip-and-tar-files)). While you're inside one, the address bar shows the folder with the zipper.
- **Paper pages** are files. A colored mark on the page shows the kind of file, for example a spreadsheet, a picture, a PDF or a program's source code. A plain page with gray lines is a file of a kind Macsplorer doesn't know.
- **Apps**, and anything you have given a custom icon in Finder, show their real icon.

### Colored names

With **View › Special files in color** turned on (it is at first), some names are colored so they stand out:

- **Green**: programs and scripts that can be run.
- **Turquoise**: links (aliases) that point to another file or folder.
- **Red**: archives such as `.zip` files and disk images, and links whose original has gone missing. Only the ones with a [zipper](Choosing-how-files-are-shown#what-the-icons-tell-you) on their icon can be looked into with Show Package Contents; the others, such as `.rar` or `.dmg`, can't.

---

[← Getting around](Getting-around) · [Contents](Home) · [Selecting files →](Selecting-files)
