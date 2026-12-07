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

1. In the sidebar, select **Voxbi**.
2. Select the search field, **Filter extensions...**.
3. Type part of a first name, last name or extension number, for example `an` or `105`.
4. Select the x in the search field to clear the search.

The search finds the text anywhere in a name or number, and ignores capitals and accents: `an` finds Anna Becker and Jan de Vries. Type the first name before the last name: `anna bec` finds Anna Becker, `becker anna` finds nobody.

Related: [Filter by availability, status, group or location](#filter-by-availability-status-group-or-location), [Search for a colleague, contact or call](../main-interface/search-and-assistant.md#search-for-a-colleague-contact-or-call).

## Filter by availability, status, group or location

Each status belongs to one availability: Available, Meeting, Busy, Away, Unavailable or Other. To keep everyone whose status is under Available, pick Available in the availability menu.

1. On the **Voxbi** page, in the toolbar, select a filter menu: availability (clock icon), status (funnel icon) or location (map pin). Each shows **All** until you pick a value.
2. If the toolbar shows a button with the word **Filters** instead, select it. It holds the same menus.
3. Select one or more values. The list keeps only matching colleagues, and the menu stays open while you pick.
4. Select a picked value again to remove it, or select **All** to clear the menu.
5. Optional: To show one group your administrator set up, choose it in the company group menu (people icon, next to the search field). For a group you created, use **Personal groups** (person icon).

| Filter | Keeps colleagues |
|---|---|
| Availability | whose status belongs to the availability you pick. A colleague with no status counts as Other. |
| Status | with the status you pick. Statuses are listed under their availability. |
| Location | who chose the location you pick. Colleagues choose a location when they set their status. The menu appears only when your company uses locations. |
| Group | in the group. The company group menu appears only when you have more than one choice. |

A colleague must match the search and every availability, status and location filter.

The number on **Filters** (1) counts the values you picked. The panel lists availability (2), status (3) and location (4).

![The Filters panel with Available, Meeting and Home office picked, numbered 1 to 4: the Filters button showing 3 and the three filter lists](images/find-colleagues-filters-panel.svg)

Related: [Sort the list](#sort-the-list), [Create a group](personal-groups.md#create-a-group), [Set your location](../main-interface/status-and-do-not-disturb.md#set-your-location).

## Sort the list

1. In the sidebar, select **Voxbi**.
2. In the toolbar, select the sort menu: the up and down arrows next to the current order, **Status** by default.
3. Select an order. The menu closes, the button shows your choice, and the list is sorted again.
4. Optional: To change the order of statuses, open the menu and select the pencil at the right of the **Status** row.

| Order | Lists colleagues |
|---|---|
| **Status** (default) | Available first, then Meeting, Busy, Away, Unavailable and Other. Colleagues with the same status are listed by first name. |
| **First name** | A to Z by first name. |
| **Last name** | A to Z by last name. |
| **Extension** | Lowest number first. |

With **Last name**, the cards show the last name first.

Related: [Change how the list is displayed](#change-how-the-list-is-displayed), [Change the order of statuses](status-order.md#change-the-order-of-statuses).

## Change how the list is displayed

1. In the sidebar, select **Voxbi**.
2. At the toolbar's right end, select the left button (two stacked bars) for big cards or the right one (list icon) for small cards. In a wide window they read **Big cards** and **Small cards**.
3. Optional: With big cards on, select the round person icon with a slash, between the two buttons, to hide photos. Select the person icon there again to bring them back.

Big cards show the photo, extension number, status icon, name and location. Small cards show the status icon and name on one line, so more colleagues fit on screen.

Related: [Sort the list](#sort-the-list), [Call a colleague](colleague-actions.md#call-a-colleague).

## Troubleshooting

### A colleague is missing or the list is blank

Usually a search, filter or group is hiding them. Voxbi shows no message when nothing matches. You never appear in your own list.

1. Select the x in the search field, or type the first name before the last name.
2. Set each filter menu to **All**.
3. In the company group menu, select **All**, or your colleague's group if there is no **All**. With no group menu, ask your administrator which colleagues you can see.
4. If you picked a personal group, open the person-icon menu and select the group again to remove it.
5. If the colleague joined in the last 15 minutes, close and restart Voxbi.

If they still do not appear, ask your administrator to check that they have an extension.

Related: [Filter by availability, status, group or location](#filter-by-availability-status-group-or-location).
