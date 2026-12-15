---
title: Get around
manual: voxbi-desktop
section: main-interface
roles: [user]
applies_to: { app: Voxbi Desktop, platforms: [web, macos], min_version: "" }
index: [sidebar, collapse sidebar, missing page, back and forward, user guide, help, tutorial, dashboard]
legal: []
locale: en
---

## Open a page from the sidebar

When you sign in, Voxbi opens on the **Voxbi** page.

1. In the sidebar on the left, select a page name, such as **History**. The page opens, and its name in the sidebar has a colored background.

Your sidebar lists only the pages your account has, in this order:

| Page | In your sidebar when |
|---|---|
| **Dashboard** | You turn it on in **Settings** > **Experimental**. It is off at first. |
| **Voxbi** | Always. |
| **Contacts** and **History** | Calls are on for your account. They are on for a new account. |
| **Memos**, marked **Beta** | Calls and voice memos are on for your account, and **Voice memos** is on in **Settings** > **Experimental**. It is on at first. |
| **Queues**, marked **Beta** | Calls are on for your account, and your administrator makes you a queue agent or a queue manager. |
| **Calendar** | You use the Mac app, your account records working time in Voxbi, your company connected Microsoft Teams, or your company's Voxbi offers calendar links. |
| **Tempus** | Your account records working time in Voxbi, and **Tempus version** is `v1` in **Settings** > **Experimental**. It is `v1` at first, and **Tempus** takes the place of **Management** and **Attendance**. |
| **Management** | Your account records working time in Voxbi, you are a validator, and **Tempus version** is `v2` in **Settings** > **Experimental**. |
| **Attendance** | Your account records working time in Voxbi, and **Tempus version** is `v2` in **Settings** > **Experimental**. |
| **Conference** | Always. |
| **Threads**, marked **Beta** | Your company turned it on. |

Related: [Collapse or expand the sidebar](#collapse-or-expand-the-sidebar), [A page is missing from the sidebar](#a-page-is-missing-from-the-sidebar), [Attendance is missing from the sidebar](../attendance/timepoints-and-corrections.md#attendance-is-missing-from-the-sidebar), [There is no Management in the sidebar](../management/team.md#there-is-no-management-in-the-sidebar).

## Collapse or expand the sidebar

1. Right-click the empty space in the sidebar, below the page list.
2. Select **Collapse sidebar**. The sidebar shows icons only, and pointing to an icon shows its page name.
3. Right-click the empty space below the icons and select **Expand sidebar** to show the names again.

Right-click the empty space (2) below the page list (1), shown with no page selected. Collapsed, the keypad button (3) opens the keypad and the status icon (4) opens your status changer.

![The sidebar expanded and collapsed side by side, with no page selected: page list, empty space, keypad button and status icon, numbered 1 to 4](images/get-around-sidebar-two-states.svg)

Related: [Use the keypad](make-calls.md#use-the-keypad), [Set your status](status-and-do-not-disturb.md#set-your-status).

## Go back and forward

1. In the top bar, left of the search field, select **Go back** (the left chevron). The page you opened before shows again.
2. Select **Go forward** (the right chevron, next to **Go back**) to return. The page you left shows again.

A dimmed chevron in the pair (1) has no page to go to. Here you opened a second page, so only **Go forward** is dimmed.

![The top bar with the Go back and Go forward chevrons left of the search field, Go forward dimmed, numbered 1](images/get-around-top-bar-arrows.svg)

Related: [Open a page from the sidebar](#open-a-page-from-the-sidebar), [The back and forward arrows are missing](#the-back-and-forward-arrows-are-missing).

## Open the user guide

1. In the search field in the middle of the top bar, type `guide`.
2. In the list that opens, under **Actions**, select **User guide**. The guide opens at the right of the page, with its sections collapsed.
3. Select a section to show its topics, or type a word in **Search the guide** at the top of the guide.
4. Select **Close the user guide** (the X at its top right), or press Escape. The guide closes.

Type in the search field (1) to find a topic, and select the X (2) to close the guide. You can also open it from **Settings** > **Help and feedback** > **Open the user guide**.

![The open user guide with its search field and close button, numbered 1 and 2](images/get-around-guide-panel.svg)

Related: [Open a page, a setting or an action from search](search-and-assistant.md#open-a-page-a-setting-or-an-action-from-search), [Replay the tutorial](#replay-the-tutorial).

## Replay the tutorial

1. At the right end of the top bar, select **Settings** (the gear icon).
2. Near the bottom of the list on the left of Settings, select **Help and feedback**. If the list shows only icons, select the question mark icon.
3. In the **Guided tutorial** row, select **Replay tutorial**, which also starts your first tour. Settings closes, and the first card of the tour shows over the dimmed window.
4. Select **Next**, or press the Right arrow key, to go to the next card. **Back**, or the Left arrow key, goes back one card.
5. On the last card, select **Done**. The tour closes, and the **Voxbi** page shows without the dimmed layer.

To leave early, select **Skip tour** or press Escape. If a call comes in, the tour closes so you can answer it.

Related: [Open the user guide](#open-the-user-guide), [Check your version and updates](../settings/help-and-feedback.md#check-your-version-and-updates).

## Troubleshooting

### Dashboard is missing from the sidebar

**Dashboard** is off for a new account.

1. At the right end of the top bar, select **Settings** (the gear icon).
2. Near the bottom of the list on the left of Settings, select **Experimental**.
3. Turn on the **Dashboard** switch. **Dashboard** shows at the top of the sidebar, above **Voxbi**.

### A page is missing from the sidebar

1. For **Contacts**, **History**, **Queues** or **Threads**, ask your administrator.
2. For **Memos**, ask your administrator to turn on voice memos for you, and check **Voice memos** in **Settings** > **Experimental**.
3. For **Calendar**, see [There is no Calendar in your sidebar](../calendar/view-your-calendar.md#there-is-no-calendar-in-your-sidebar).
4. For **Attendance**, ask your administrator to set you up for time and attendance, and set **Tempus version** to `v2` in **Settings** > **Experimental**. For **Management**, ask also to be made a validator.

### You cannot expand the sidebar

In a window narrower than 900 px, the sidebar stays collapsed and its menu has no **Expand sidebar**.

1. Make the window wider, to 900 px or more. The sidebar shows the page names again.
2. If it still shows icons only, right-click the empty space below the icons and select **Expand sidebar**.

### The back and forward arrows are missing

The top bar hides them only in a narrow window. Make the window wider than 1000 px, and they show again left of the search field.

### The guide search finds nothing

The guide shows `No topic matches “...”.` when no section or topic has your words. Clear or change the text in **Search the guide**, and the sections show again.
