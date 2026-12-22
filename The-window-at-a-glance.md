# 2. The window at a glance

From top to bottom:

| Part | What it does |
|---|---|
| **Title bar** | Shows the name of the folder you're in. Drag it to move the window. The folder icon at the far left turns into a red dot when you point at it, and clicking it closes the window, as on other Mac windows. The buttons on the right minimize, maximize and close the window, and double-clicking the bar also maximizes it. |
| **Menu bar** | File, Edit, View and Help. |
| **Toolbar** | Back, Forward, Up, Folders, Refresh, Undo and Views. Hold the pointer over a button to see what it does and its shortcut. |
| **Address bar** | The path to the current folder. You can click any part of it. |
| **Search box** | To the right of the address bar. Shows only the items whose name contains what you type. Press **/** to go there. |
| **Folders pane** | On the left: your favorite places, your disks, and all the folders on them as a tree. |
| **File list** | On the right: the contents of the current folder. |
| **Status bar** | At the bottom: how many items there are, how big they are, how much free space the disk has, and your computer's name. Inside a Git repository it also shows the branch and the state of the repository (see [Git repositories](The-window-at-a-glance#git-repositories)). Drag the ridged corner at its right end to make the window bigger or smaller. |

### Git repositories

While you are anywhere inside a Git repository, the status bar gets an extra pane with the branch symbol and a summary in the format of [posh-git](https://github.com/dahlbyk/posh-git#git-status-summary-information):

`[main ≡ +0 ~2 -1 | +1 ~1 -0 !]`

<img src="images/git-status.png" alt="The status bar inside a Git repository" width="900">

- The branch name comes first, or `(abc1234...)` when you are not on a branch. While a merge or rebase is under way it says so, for example `main|MERGING`.
- Next to the branch: `≡` means it matches its remote, `↑3` that you are 3 commits ahead (time to push), `↓2` that you are 2 behind (time to pull), `↓2 ↑3` both, and `×` that its remote branch is gone. Nothing means it has no remote.
- Before the `|` are the staged changes (added `+`, modified `~`, removed `-`, conflicted `!`), after it the ones that are not staged yet. Files Git doesn't know yet count as added.
- A final `!` says there are changes that are not staged, `~` that everything that changed is staged.

To see which folders are Git repositories, turn on the **Branch** column (right-click a column heading, see [Details](Choosing-how-files-are-shown#details)). It shows the branch of every folder that is a repository, and nothing for the rest.

<img src="images/git-branch-column.png" alt="The Branch column" width="900">

The summary and the **Branch** column need Git to be installed. Without it they are simply left out. The summary is worked out when you enter a repository and kept while you move around inside it, so big repositories stay quick. It is worked out again with **View › Refresh**, after you change something in Macsplorer, and when another program changes the folder you're looking at. Changes deeper inside the repository show up at the next refresh.

---

[← Getting started](Getting-started) · [Contents](Home) · [Getting around →](Getting-around)
