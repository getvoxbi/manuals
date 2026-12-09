---
title: Find colleagues
manual: voxbi-desktop
section: voxbi
roles: [user]
applies_to: { app: Voxbi Desktop, platforms: [web, macos], min_version: "" }
index: [find a colleague, search colleagues, colleague list, team page, filter by status, filter by availability, sort colleagues, big cards small cards]
legal: []
locale: en
---

## Search the list by name or extension

1. In the sidebar menu, select **Voxbi**, the first item. By default, this page opens after you sign in.
2. Select the search field, **Filter extensions...**.
3. Type part of a name or extension number, for example `an` or `105`. The list keeps only matching colleagues.
4. Optional: Select the x in the search field to clear the search.

Search ignores capitals and accents, and finds a full name typed first name first, for example `anna bec`. With a group picked and everyone visible to you, the search also lists colleagues in other groups under **Additional results from other groups**.

Related: [Filter by availability, status, group or location](#filter-by-availability-status-group-or-location), [Search for a colleague, contact or call](../main-interface/search-and-assistant.md#search-for-a-colleague-contact-or-call).

## Filter by availability, status, group or location

1. On the **Voxbi** page, select a filter menu in the toolbar: availability (clock icon), status (funnel icon) or location (map pin). Each menu reads **All** until you pick a value.
2. If the toolbar shows **Filters** instead, select it. It holds the same lists.
3. Select one or more values. The list keeps only matching colleagues, and the menu stays open.
4. Optional: Select a picked value again to remove it.
5. Optional: Select **All** to clear the menu.
6. Optional: To show only a group your administrator set up, pick it in the company group menu (people icon).
7. Optional: To show only a group you created, pick it in **Personal groups** (person icon). This clears the company group.

| Filter | Keeps colleagues |
|---|---|
| Availability | whose status belongs to the availability you pick: Available, Meeting, Busy, Away, Unavailable or Other. A colleague with no status counts as Other. |
| Status | with the status you pick. Statuses are listed under their availability. A colleague with no status never matches. |
| Location | with the location you pick. The menu appears only when your company uses locations. |
| Group | in the group you pick. The company group menu appears only when you have two or more choices. **Create group** (person icon with a plus) shows in place of **Personal groups** until you create a group. |

A colleague must match the search and every availability, status and location filter. The number on **Filters** (1) counts your picks in **Filter by availability** (2), **Filter by status** (3) and **Filter by location** (4).

![The Filters panel with Available, Meeting and Home office picked, numbered 1 to 4: the Filters button showing 3 and the three filter lists](images/find-colleagues-filters-panel.svg)

Related: [Sort the list](#sort-the-list), [Create a group](personal-groups.md#create-a-group), [Show only a group's colleagues](personal-groups.md#show-only-a-groups-colleagues), [Set your location](../main-interface/status-and-do-not-disturb.md#set-your-location).

## Sort the list

1. In the sidebar, select **Voxbi**.
2. In the toolbar, select the sort menu (up and down arrows, **Status** by default).
3. Select an order. The menu closes and the list is sorted again.
4. Optional: To change the order of statuses, open the sort menu and select the pencil at the right of **Status**.

| Order | Lists colleagues |
|---|---|
| **Status** (default) | Available first, then Meeting, Busy, Away, Unavailable and Other. Within each availability, statuses follow your status order, then first names A to Z. Colleagues with no status come last. |
| **First name** | A to Z by first name. Cards show the first name first. |
| **Last name** | A to Z by last name. Cards show the last name first. |
| **Extension** | Lowest number first. |

Voxbi saves the order to your account, and it changes only your view.

Related: [Change how the list is displayed](#change-how-the-list-is-displayed), [Change the order of statuses](status-order.md#change-the-order-of-statuses).

## Change how the list is displayed

1. In the sidebar, select **Voxbi**. Each card takes the color of the colleague's status, and is gray when they have no status.
2. Select the two-bars button (1) next to the sort menu for big cards, or the list button (3) for small cards. Small cards show the status icon and name on one line.
3. Optional: With big cards on, select the round person icon with a slash (2) to hide photos. Select the person icon there again to show them.

In a narrow window, the buttons show only icons: big cards (1), hide photos (2) and small cards (3).

![The narrow-window toolbar with icon-only Big cards, Hide avatars and Small cards buttons numbered 1 to 3 above four big colleague cards](images/find-colleagues-display-controls.svg)

Big cards show the photo, extension number, status icon and name, plus the return time or location if set.

Related: [Sort the list](#sort-the-list), [Call a colleague](colleague-actions.md#call-a-colleague).

## Troubleshooting

### A colleague is missing or the list is blank

You never appear in your own list.

1. Select the x in the search field to clear it.
2. If you search for a full name, type the first name first.
3. Select **All** in each filter menu. With **Filters**, select **All** in each of its lists.
4. In the company group menu (people icon), select **All**. If it has no **All**, select your colleague's group.
5. If you picked a personal group, open the person-icon menu and select each picked group again to remove it.
6. If the colleague is new and you use a browser, refresh the page. Voxbi checks for new colleagues at most every 15 minutes.
7. If the colleague is new and you use the Mac app, quit and reopen it.

If they still do not appear, ask your administrator to check their account and extension.

Related: [Filter by availability, status, group or location](#filter-by-availability-status-group-or-location).
