---
title: Validations
manual: voxbi-desktop
section: tempus
roles: [manager who validates]
applies_to: { app: Voxbi Desktop, platforms: [web, macos], min_version: "" }
index: [approve leave, reject request, approve absence, approve home office, approve correction, validator, pending requests, approval]
legal: []
locale: en
---

## Approve or reject a request

Your company picks your Validations screen. The Details screen has a **Details** button on each request; the Search users screen has a **Search users** box above the cards.

1. In the sidebar, select **Tempus**, then select the **Validations** tab. The number on the tab counts the requests waiting for you.
2. Find the person's card, then the row of the request. An **Absence** row, or one under **Absence requests**, is time off, such as holiday or sick leave.
3. Optional: read the requester's note, next to the speech-bubble icon. On the Search users screen, point to it for the full text.
4. Optional: check whether others must also answer, as in [Check whether it is your turn](#check-whether-it-is-your-turn).
5. At the right end of the row, select **Approve** to accept the request. It is sent at once, with no confirmation.
6. Select **Reject** instead to refuse it. On the Search users screen, it rejects at once and sends no reason.
7. On the Details screen, a dialog opens: optionally type a reason in **Comment (optional)**, then select **Reject** in the dialog. **Cancel** closes it without rejecting.

On the Details screen, a message reads "Request approved" or "Request rejected". If it reads "Your answer was recorded; the request still needs other approvals.", other people must still answer. On the Search users screen, the row leaves the list and no message appears.

This is the Details screen. Find the person's card and pending count (1), the request (2), the calendar icon (its own button) and **Details** (3), and Reject and Approve (4).

![A card for Léa Martin with 2 pending requests, an absence and a correction, each with Details, Reject and Approve, numbered 1 to 4](images/validations-queue-chains.svg)

Related: [Check whether it is your turn](#check-whether-it-is-your-turn), [Review a time correction before you decide](#review-a-time-correction-before-you-decide).

## Approve or reject all home office days of one person

This works only on the Search users screen, in a person's **Home office requests** section. **Approve all** and **Reject all** appear there when it has a **Request** row, asking for days, and a **Removal** row, taking days back. Decide absences and corrections one by one.

1. Open the **Validations** tab and find the person's card.
2. In Home office requests, check both rows.
3. Select Approve all to accept the rows whose turn it is. A row with a clock icon at its right end, in place of **Reject** and **Approve**, waits for someone else and stays pending.
4. Select Reject all instead to refuse the same rows. It acts at once, with no confirmation and no reason sent.

No message appears: the decided rows leave the list.

This is the Search users screen. Find the search box (1), a section title (2), Approve all and Reject all (3), and a row's Reject and Approve (4).

![The Validations tab with the Search users box and Léa Martin's card with Absence requests and Home office requests, numbered 1 to 4](images/validations-queue-rules.svg)

Related: [Approve or reject a request](#approve-or-reject-a-request), [Find requests by person](#find-requests-by-person).

## Check whether it is your turn

1. Open the **Validations** tab and find the request.
2. On the Details screen: select **Details** on the row to open it below the row. Under **Approvals**, each line shows who answered, at which step, when, and any comment; if only you decide it, **Details** shows when it was requested.
3. On the Search users screen: **Reject** and **Approve** on the row mean it is your turn. A clock icon in their place means it is not: point to it to see who must answer first, for example "Waiting for Anna Becker".

On the Details screen, the message after you approve tells you whether others must still answer. Its rows also show a tag such as "Step 1" when the request passes through steps in order. There, "This request is not waiting for your decision yet." means an earlier step is still open.

On the Details screen, a **Supervisor** tag on the row means you follow the request outside its steps: your approval settles it, skipping open steps. "Informed only" means you can follow it but not decide. A rejection from anyone ends the request at once.

Related: [Approve or reject a request](#approve-or-reject-a-request).

## Review a time correction before you decide

1. Open the **Validations** tab and find the correction: a **Correction** row, or a row under **Correction requests**.
2. On the Details screen: select **Details** on the row, then compare **Before** and **After**, the person's clock-ins, clock-outs and status changes for that day. Marks show what is **Removed**, **Changed** or **Added**, and After shows how the day's total time changes.
3. On the Search users screen: select the first clock icon, left of **Reject** and **Approve**, to see that day's clock-ins and clock-outs. When it is not your turn, a second clock replaces those buttons; the first still opens.
4. Select Approve or Reject, as in [Approve or reject a request](#approve-or-reject-a-request).

Related: [Approve or reject a request](#approve-or-reject-a-request), [Check whether it is your turn](#check-whether-it-is-your-turn).

## Open a request in the calendar

1. Open the **Validations** tab.
2. On an absence or home office row, select the calendar icon at the row's right end, its own button, not part of Details. Correction rows have none.
3. In the calendar, compare the outlined requested days with the days of the person's department.
4. Select the cross after "Deciding Léa Martin's request" to return to your own calendar. That line is in the panel at the calendar's left, or above the calendar when the window is narrow or the panel is closed.
5. Go back to **Tempus** > **Validations** to decide.

Related: [Approve or reject a request](#approve-or-reject-a-request), [Ask for time off](request-time-off.md#ask-for-time-off).

## Find requests by person

1. Open the **Validations** tab.
2. On the Search users screen: in **Search users**, type part of the person's name or their extension number. Only matching cards stay on the page.
3. On the Details screen: there is no search. One person's requests can continue on the next page: use the previous and next arrows beside "Page 1 of 2" below the list.

Related: [Approve or reject all home office days of one person](#approve-or-reject-all-home-office-days-of-one-person).

## Troubleshooting

### Tempus has no Validations tab, or the page reads "No approvals assigned to you"

You are not set up to approve requests for your account. Ask HR to add you.

### The page reads "Validations are unavailable" or "Could not load the approval queue"

1. Select **Try again**.
2. If the message stays, tell HR.

### A row reads "The result of this decision is unknown. Refresh before deciding again."

Voxbi Desktop could not tell whether your answer was saved, so Reject and Approve on that row are off.

1. Select another Tempus tab, then select **Validations** again. The list reloads.
2. If the request is still in the list, decide it again.

### A message reads "Could not save your decision"

On the Details screen, the line under the message says why:

| The message adds | What to do |
|---|---|
| "This request changed in the meantime, so the list was refreshed." | Find the request in the list and check it before you decide again. |
| "This request is no longer available." | Nothing. The request was decided or changed elsewhere. |
| "You cannot decide this request." | Ask HR. |
| "Please check your comment and try again." | Edit your comment, then select **Reject** again. |

On the Search users screen, select Approve or Reject again after a moment. If the message stays, tell HR.
