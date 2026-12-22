# 15. Questions and answers

**I added a file in another app. Do I need to refresh?**
No. Macsplorer notices changes in the folder you're looking at and in the folders open in the Folders pane, and updates within a second. **Refresh** (⌘R) is still there for everything else.

**Does Macsplorer run on Windows, iPhone or iPad?**
No. It runs on macOS, Linux and Android. See [chapter 14](Linux-and-Android).

**On my phone I can't select more than one file.**
Choose **Edit › Select Items**, then tap each file. Uncheck it again to open files with a tap.

**Can I drag files to move them?**
Yes, see [Dragging](Copying-moving-and-deleting#dragging). On the same disk dragging moves; hold ⌥ Option to copy instead.

**What happens if I paste a file where one with the same name already exists?**
Macsplorer asks whether to replace it. If you say yes, the old one goes to the Trash, so ⌘Z can bring it back. See [When the name is already taken](Copying-moving-and-deleting#when-the-name-is-already-taken).

**I deleted something by mistake.**
Press ⌘Z right away, or open the **Trash** in the Folders pane.

**Some of my files are missing from the list.**
Check that the search box is empty, then turn on **View › Hidden files and folders** to see the items your Mac normally hides.

**The Git summary or the Branch column is missing.**
Both need Git to be installed on your Mac. Macsplorer looks for it when it starts, so if you install Git while Macsplorer is open, close and reopen it. If you have Git and they still don't show, [Git repositories](The-window-at-a-glance#git-repositories) explains when they appear. After changes made by other programs, press ⌘R to bring the summary up to date.

**Which version do I have?**
Choose **Help › About Macsplorer**. A small window shows the app icon, the version, the locale (the region that dates and numbers follow, and the language names are sorted by) and the font the text is set in. When the font comes from a file, its location is a link: click it and the window closes and the font's folder opens with the file selected. Press OK, Return or Escape to close the window.

**Is there a newer version?**
Open **Help › About Macsplorer** and press **Check for Updates**. Macsplorer asks the project's releases page on GitHub for the newest version and says either that you have the latest one or which version is available, with a link to its download page. Macsplorer never checks by itself: nothing is sent until you press the button. The check needs `curl`, which every Mac has.

The address it asks is the `update_url` entry in `~/Library/Application Support/macsplorer/settings.json` (**Help › Open config file** opens it). If the GitHub page ever disappears, change it to the address of a file that says what the newest version is, for example `{"version": "1.5.0", "url": "https://example.org/macsplorer"}`. GitHub's own "latest release" format works as well.

---

[← Linux and Android](Linux-and-Android) · [Contents](Home)
