# NiSH Notes

A note-taking app for Windows that looks like a real notebook: lined paper with a red margin
on the left, and a folder menu on the right where you sort your pages.

No installer and no admin rights: unzip it and double-click `NiSHNotes.exe`.

## Download

Get `NiSH-Notes-windows.zip` from the [latest release](https://github.com/nish-vibes/nish-notes/releases/latest),
right-click it → **Extract All**, and put the `NiSH Notes` folder anywhere (Documents, a USB stick).
Start `NiSHNotes.exe` inside it; pin it to the taskbar if you like. Windows may show "Windows protected
your PC" the first time because the app isn't signed: click **More info → Run anyway**.

If it says it can't start ("Failed to resolve Python.Runtime…"), Windows has blocked the unzipped files.
1.5.1 and later unblock themselves; for 1.5.0, right-click the zip → **Properties** → tick **Unblock** → OK, and extract it again.

Since 1.5 the app comes as a folder instead of a single file: a single file had to unpack about
100 MB to a temp folder every time it started, so the folder starts several times faster. Your notes
and settings stay where they were; delete the old `NiSHNotes.exe` once the new one runs.

## What it does

- **Lined pages** in a handwriting font (switch to plain text in the **⋯** menu). The first line
  of a page is its name, so there is nothing to fill in before you start writing.
  Everything is **saved automatically** while you type. If a save ever fails (a USB stick was
  pulled out, say) a popup tells you, and the app keeps trying.
- **A light editing toolbar** at the top of the page:
  - **Style** shows the style you're in and opens a menu with **Title**, **Subtitle** and **Body**, and a
    **font**: Handwriting, Clean, Book or Typewriter. Both go on the text you have selected; with nothing
    selected, on the line the cursor is in. The sizes of the styles stay the same; only the typeface changes.
  - **B** and *I*, and **⋯** for underline, strikethrough, superscript (Ctrl+.) and subscript (Ctrl+,).
  - **Lists**: bulleted, numbered and checklist, plus indenting. Click a checklist circle to tick it off.
  - **Table.**
- **Quiet tools.** The page and folder tools are faint until the pointer comes near them (or you Tab
  to them), then they light up, so the page stays calm while you write. The window buttons are always shown.
- **Undo and Redo** (the arrows at the top, or Ctrl+Z / Ctrl+Y) go back through everything on the
  page in order: typing, formatting, tables and drawing. The page title has its own Ctrl+Z.
- **Tables.** The table button (or Ctrl+Alt+T). Tab moves to the next cell and adds a row at the end.
  A small bar above the table adds and removes rows and columns; right-click a cell for more.
  Rows stay on the ruled lines.
- **Margin notes.** The narrow column left of the red line is its own little text area, for dates,
  keywords or reminders next to your page. A margin note follows its line: when lines are added or removed above it,
  it moves with them.
- **Voice memos.** Click the microphone at the top of the page, talk, and click **Stop and save**.
  The memo appears in the margin on the line you were writing on. Click it for a small player (play and
  pause, a bar to move through it, delete). Press and hold, then drag it to another line of the margin
  (or Alt+↑/↓ with the keyboard). The sound files are kept in the `_Voice memos` folder
  in your notes folder.
- **Copy and paste stay tidy.** A word or a line pasted into a line takes that line's style (bold and
  italic come along); whole lines pasted onto an empty line keep theirs. Text copied out of NiSH Notes
  pastes into other programs without the handwriting font or paper colour. A table pasted into a
  table cell comes in as text.
- **Scribble.** Draw on the page with a pen or a see-through marker in six colours and three sizes.
  The eraser removes whole strokes, and Undo/Redo work as you'd expect.
- **Folders on the right.** Click a folder to open or close it. Each folder has a coloured tab.
- **Sort by dragging.** Hover over a folder or page and drag its handle (or the row itself) to move it.
  Drop a page on a folder to move it there. No mouse or no dragging? Use **Move up / Move down** in the
  ⋯ menu, or Alt+↑/↓.
- **Right-click** (or the **⋯** that appears on hover) to rename, recolour, move or delete.
  Double-click a name to rename it, or just type a new title at the top of the page.
- **Search** finds pages by name, text and margin notes, and shows a line of each page with your words marked.
- **Drop .txt, .md or .html files** from Explorer onto the window to add them as pages.
- **Deleting asks nothing, and can be undone.** Click **Undo** (or press Ctrl+Z) right after, or find the page
  under **Recently deleted** at the bottom of the folders and click **Put back**. Click a page's name there to
  read it first without putting it back. Pages stay there for 30 days.
- **Hide the folders** with the button at the top right of the page (or Ctrl+\\) to give the page the whole window.
  On a narrow window, or zoomed in, they hide by themselves.
- **No Windows title bar.** The window buttons (minimize, fill the screen, close) sit on the dark
  desk at the top right. Drag the desk around the page to move the
  window, double-click it to fill the screen. The edges still resize the window and Windows' snapping works.
  Want the Windows title bar back? **⋯ → Hide the Windows title bar**.
- The window remembers its size, and whether it filled the screen, also after hiding in the tray.
- **Esc** deselects selected text, closes a menu or leaves Scribble; with nothing selected, a window that
  fills the screen goes back to its own size. Filling the screen keeps the Windows taskbar visible.
- **Spelling** (in the **⋯** menu): turn it off or on, check margin notes too, choose the language (it changes
  the next time NiSH Notes starts), and open Windows' spelling settings for your dictionary.
- **Ctrl+W** or **Ctrl+Q** closes the window but keeps NiSH Notes running in the tray, so it opens
  instantly next time. To quit completely, right-click the tray icon → **Quit NiSH Notes**.
- **Keep running when closed** (in the **⋯** menu): the window's X then only hides the window and
  NiSH Notes waits in the notification area (the tray, by the clock). Click its icon to open it again,
  right-click it to quit. Starting `NiSHNotes.exe` again also brings the window back, and only one
  copy of the app ever runs. If you don't see the icon, it may be under the ˄ arrow by the clock.

## Keyboard and accessibility

Everything works without a mouse. **Esc** leaves the page (Tab is kept for indenting and tables),
**F6** moves between the page, the margin, the folders and the page tools. Menus open with the
⋯ button, Shift+F10 or the Menu key, and are used with the arrow keys; **Esc** goes back to where
you were. The style menu opens with the current style selected. Checklist items are read out as
done or not done, the window title names the open page, and animations stop when Windows'
"Show animations" setting is off.

Shortcuts: **Ctrl+W / Ctrl+Q** close the window, keep running in the tray · **Ctrl+N** new page · **Ctrl+Shift+N** new folder · **Ctrl+F** search · **F2** rename ·
**Ctrl+B / I / U** bold, italic, underline · **Ctrl+Shift+X** strikethrough ·
**Ctrl+Shift+T / H / J / B / M** title, heading, subheading, body, monostyled ·
**Ctrl+Shift+L** checklist · **Ctrl+Shift+7 / 8 / 9** bulleted, dashed, numbered list ·
**Tab / Shift+Tab** indent in lists · **Ctrl+Shift+V** paste without formatting ·
**Ctrl+Z / Ctrl+Y** undo, redo · **Ctrl+Alt+T** table · in Scribble: **P / M / E** pen, marker, eraser, **Esc** done.

## Where your notes are

Every folder in the menu is a real folder, and every page is a small `.html` file you can open
in any web browser (text, margin notes and drawing included), copy or back up without the app.
Pages from NiSH Notes 1.0 were plain `.txt` files; they open as before and become `.html` the
first time you change them.

- By default they are in **Documents\NiSH Notes**.
- **Portable mode:** make a folder called `Notes` inside the `NiSH Notes` folder (next to `NiSHNotes.exe`) and the app uses that
  instead, handy on a USB stick.
- Or pick any folder with **⋯ → Change notes folder…** (a OneDrive folder works too).

The small file `_nishnotes.json` in the notes folder remembers the order of pages and folders
and the folder colours. Files you add with another program are picked up the next time the app starts
(or with **⋯ → Reload from disk**).

## Requirements

Windows 10 or 11. The window uses Microsoft Edge WebView2, which is already part of Windows.
If it has been removed, the app tells you how to get it back (it installs for your user, no admin needed).

## Building it yourself

GitHub Actions builds the exe on every push to `main` (see `.github/workflows/build.yml`) and runs
the notebook tests plus a GUI smoke test that opens the window and clicks through everything.
A new release is published when `VERSION` changes.

Locally on Windows:

```
pip install -r requirements.txt pyinstaller
python app.py                      # run it
python tests/test_store.py         # tests
pyinstaller NiSHNotes.spec         # build dist\NiSH Notes\NiSHNotes.exe (put the Kalam font in web\fonts first)
```

The handwriting font is [Kalam](https://fonts.google.com/specimen/Kalam) by the Indian Type Foundry,
under the SIL Open Font License.
