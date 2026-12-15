---
title: Read and edit memos
manual: voxbi-desktop
section: memos
roles: [user]
applies_to: { app: Voxbi Desktop, platforms: [web, macos], min_version: "" }
index: [memos, voice memos, read a memo, edit a memo, markdown, memo history, restore a version, rename a memo, copy a memo, memo color, pile, tidy up, search memos, delete a memo]
legal: []
locale: en
---

> [!NOTE]
> Your administrator turns voice memos on for your company. If **Memos** is missing, see [Memos is missing from the sidebar](#memos-is-missing-from-the-sidebar).

## Read a memo

1. In the sidebar, below **History**, select **Memos**. Your memos show as notes, newest first, or the page reads **No voice memos yet**.
2. Select a note. The memo opens over the board, with its text under the title.
3. Select the X at the right of the title, or press Escape, to close the memo. The board shows again.

The AI writes each memo as one text. While the AI works, the note shows a step such as **Transcribing** or **Writing the memo** in place of the text.

![The Memos board with four yellow notes, newest first: the newest reads Transcribing, and each note has a three-dot icon in its top right corner.](images/read-and-edit-memos-board.svg)

Related: [Record a memo](record-a-memo.md#record-from-the-memos-page), [Edit a memo](#edit-a-memo).

## Edit a memo

1. Open the memo, as in [Read a memo](#read-a-memo).
2. Select the text and type. The toolbar above the text has **Text** for headings, then icons for bold, italic, bulleted list, numbered list and checklist.
3. Optional: To edit the text in a plain text box with its format marks, select **Markdown** at the right end of the toolbar. Select it again to see the formatted text.
4. Stop typing. 5 seconds later, **Saving…** at the right of the title turns to **Saved**.

Closing the memo saves your edit at once. If the memo reads **Not saved**, select **Try again** next to it.

Related: [Go back to an earlier version](#go-back-to-an-earlier-version).

## Go back to an earlier version

1. In the open memo, select **History**, under the title at the right. The button shows when the memo has an edit or a newer AI version.
2. Select a version in the **Versions** list. Each version is marked **You** or **AI**, newest first, and opens its text.
3. Select **Restore this version**. The memo shows that text again.

To leave the list, select **Back to the memo**.

Related: [Edit a memo](#edit-a-memo).

## Rename a memo

1. On the board, select the memo's title on its note. The title turns into a text field.
2. Type a name of up to 80 characters.
3. Press Enter to save, or Escape to cancel. The note shows your name.

In an open memo, the title is a text field too, and it saves like the text.

Related: [Read a memo](#read-a-memo).

## Copy a memo

1. Open the memo, as in [Read a memo](#read-a-memo).
2. Select **Copy** (1), under the title at the right. A check mark replaces the copy icon for 2 seconds.

**Copy** takes the title, the date, the pile and the chapter if the memo has them, and the text. The AI files some memos into a chapter, whose name shows under the memo's title.

**Copy** (1), **Colour** (2) and the three-dot icon (3) sit under the title at the right.

![An open memo with title, date, Copy (1), Colour (2) and the three-dot icon (3) under the title at the right, and the formatting toolbar above the text.](images/read-and-edit-memos-open-memo.svg)

Related: [Read a memo](#read-a-memo).

## Color a memo

1. Open the memo and select **Colour** (2) (the palette icon), under the title at the right.
2. Select a color square. A check mark shows on it, and the memo takes the color.
3. Select outside the color panel to close it.

Every memo is yellow until you pick a color. On the board, the three-dot menu of a note also has **Colour**.

Related: [Group memos in a pile](#group-memos-in-a-pile).

## Group memos in a pile

1. Select the three-dot icon in a note's top right corner. You need two or more memos on the board.
2. Select **Make a pile with…**, then the title of another memo. The two notes become one pile, with a name field open.
3. Type a name and press Enter. A pile without a name reads **Pile**.
4. Optional: To add a memo, select **Add to pile…** in its three-dot menu, then the pile.
5. Select the pile. A panel opens with the pile's notes, and a click on a note opens the memo.

You can also drag one note onto another. **Unstack** in the pile's three-dot menu puts its notes back on the board.

Related: [Arrange your memos](#arrange-your-memos).

## Arrange your memos

1. Drag a note to any spot on the board. It stays where you drop it.
2. Optional: To put every note back in the grid, select **Tidy up** in the toolbar above the board. The notes line up again, newest first.

Notes do not move while a search hides memos, or while the board is under 640 pixels wide and notes stretch to fill each row. To move notes, clear the search or widen the window.

Related: [Group memos in a pile](#group-memos-in-a-pile), [Search memos](#search-memos).

## Search memos

1. At the top of the page, select **Search memos…** and type a word. The board shows only the memos that match.
2. Delete the text. The board shows your memos again.

Search reads each memo's title, text, chapter, date and pile name.

Related: [Arrange your memos](#arrange-your-memos).

## Delete a memo

1. Select the three-dot icon in the note's top right corner, or at the right end of the open memo's buttons (3).
2. Select **Delete**. The note leaves the board, and the toolbar at the top of the page shows **Memo deleted** with **Undo**.
3. Optional: To keep the memo, select **Undo** within 6 seconds.

After 6 seconds, or when you leave Memos, Voxbi Desktop deletes the memo for good. If the toolbar shows **Removed (1)**, it lists memos that an earlier version took off the board, each with **Put back**.

Related: [Search memos](#search-memos).

## Troubleshooting

### Memos is missing from the sidebar

1. Select the gear icon at the right end of the top bar.
2. In the Settings window, select **Experimental**.
3. Turn on **Voice memos**. **Memos** shows in the sidebar.

If **Experimental** has no **Voice memos**, Memos is not available for your account. Ask your administrator.

### The memo has no text yet

While a note shows a step such as **Transcribing**, the Memos page checks for its text every 20 seconds for 3 minutes, then every minute. If the AI fails, the memo leaves the board.

### The board reads Voice memos could not load

1. Check your network connection.
2. Select **Try again** on the board. Your memos show on the board.

When the board says your session expired, it has no **Try again** button.

Related: [Record a memo](record-a-memo.md#record-from-the-memos-page).
