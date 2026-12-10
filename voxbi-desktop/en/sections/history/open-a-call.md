---
title: Open a call
manual: voxbi-desktop
section: history
roles: [user]
applies_to: { app: Voxbi Desktop, platforms: [web, macos], min_version: "" }
index: [call details, call recording, play a recording, download a recording, transcript, translate a call, call summary, AI summary, call notes, timeline]
legal: []
locale: en
---

## Open the details of a call

Recordings, summaries and transcripts show only after your administrator gives you access to your call recordings.

1. In the sidebar, select **History**. Your calls are listed in the content area.
2. Select the name on the call's row. The call details dialog opens over the list.
3. Read the header: the other person's name or number (or **Unknown**), **Call started at**, **Call duration** and **Direction**. A green direction icon means answered, a red one unanswered.
4. Optional: For the steps of the call, read **Timeline** under the header or in the right column. It shows only when the call has steps.
5. Optional: To call back, select the number in parentheses next to the name, or the number in place of a name. The call starts at once.
6. Optional: If **Save number** shows at the right of the header, select it to [save the number as a contact](../contacts/add-and-edit-contacts.md#save-a-number-as-a-contact).
7. Select the X icon in the dialog's top right corner, press Escape, or click outside the dialog to close it. The list of calls shows again.

Related: [Listen to a recording](#listen-to-a-recording), [Add, edit or delete a call note](#add-edit-or-delete-a-call-note), [Call back from the history](browse-call-history.md#call-back-from-the-history), [Ask the assistant about a call](../main-interface/search-and-assistant.md#ask-the-assistant-about-a-call).

## Listen to a recording

This needs access to your call recordings, and a recorded call.

1. In the sidebar, select **History**. A recorded call shows **Recorded** next to the name.
2. Optional: To listen without opening the call, point at its row and select the play icon left of the green call button. Four moving bars show while it plays, and selecting them stops it.
3. Select the call's row. The call details dialog opens.
4. Find **Recording** in the right column above **Call notes**, or as a bar along the bottom of the dialog.
5. Select the round play button at the left end of the controls. The time starts to count, and a pause icon replaces the play icon.
6. Optional: Once it plays, select a point on the waveform to jump there. The two round arrow buttons right of the play button jump 10 seconds back or forward.
7. Optional: To change the speed, select `1x` right of the time, then a speed from `0.5x` to `2x`.
8. Optional: In a web browser, select the download icon to save `recording.wav`. It sits at the top right of **Recording**, or at the right end of the bar.

Look for the waveform (1), the play button (2), the speed (3) and the download icon (4) in **Recording**.

![The Recording section before playback: waveform, play button, speed 1x and the download icon, numbered 1 to 4, above Call notes](images/open-a-call-recording-player-sidebar.svg)

Related: [Open the details of a call](#open-the-details-of-a-call), [The Recording section is missing](#the-recording-section-is-missing), [Downloading a recording does nothing in the Mac app](#downloading-a-recording-does-nothing-in-the-mac-app).

## Add, edit or delete a call note

You can write one note per call, and only you can change or delete it.

1. [Open the details of the call](#open-the-details-of-a-call).
2. Scroll down to **Call notes**, at the bottom of the dialog or of its right column, above any recording bar.
3. Optional: To see who reads notes, select the info icon right of **Call notes**. A box says colleagues who can open the call read them, and the person you spoke with never does.
4. Choose what to do:

   | To | Do this |
   |---|---|
   | Add a note | Type in the **Add call notes here** box, then select **Save note** below it. Your note shows as a card, and the box disappears. |
   | Change your note | At the bottom right of your note, select **Edit**. Change the text, then select **Save**. |
   | Delete your note | At the bottom right of your note, select **Delete**. The note disappears at once, with no confirmation and no undo. |

Related: [Open the details of a call](#open-the-details-of-a-call), [Your note does not appear](#your-note-does-not-appear).

## Read the AI summary of a call

This needs access to your call recordings, and AI analysis of your company's recorded calls.

1. [Open the details of the call](#open-the-details-of-a-call).
2. Read **Summary** under the header. When the call has a topic, **Topic** under the summary names it.
3. Optional: Scroll down for the satisfaction score, key points, agreements and action items, when the call has them.
4. Optional: To rate a section, select the thumb up or down at the right end of its heading. The thumb turns green or red, and a thumb down opens **What was wrong?** for a comment.

Related: [Read and translate a transcript](#read-and-translate-a-transcript), [There is no summary or transcript](#there-is-no-summary-or-transcript), [Ask the assistant about a call](../main-interface/search-and-assistant.md#ask-the-assistant-about-a-call).

## Read and translate a transcript

This needs access to your call recordings, and AI analysis of your company's recorded calls.

1. [Open the details of the call](#open-the-details-of-a-call).
2. Scroll down to **Transcript** and select **Show transcript**, the wide button under its heading. The conversation opens, with your lines on the right.
3. Optional: If **Translate** shows next to **Hide transcript**, select it to read the translation. **Show original** replaces it and brings back the original.
4. Optional: To fold the conversation, select **Hide transcript** at the right of the **Transcript** heading. **Show transcript** shows again.

With that access, look for **Summary** (1) with its thumbs (2), and in an open transcript, **Translate** (3) and **Hide transcript** (4).

![The Summary about a delivery date with its thumbs, and an open transcript with Translate and Hide transcript, numbered 1 to 4](images/open-a-call-summary-and-transcript-main.svg)

Related: [Read the AI summary of a call](#read-the-ai-summary-of-a-call), [There is no summary or transcript](#there-is-no-summary-or-transcript).

## Troubleshooting

### The Recording section is missing

The call was not recorded, or you have no access to call recordings, and Voxbi Desktop shows no message. Ask your administrator to turn on "Access own call recordings and transcriptions" for you and to check that your calls are recorded.

### There is no summary or transcript

Ask your administrator to check your access to call recordings and the AI analysis of your company's calls.

### Downloading a recording does nothing in the Mac app

The Mac app does not save recordings, and it shows no message.

1. Open Voxbi in a web browser at `voxbi.team` and sign in.
2. Open the call and select the download icon in **Recording**. The browser saves `recording.wav`.

### The recording shows Playback error

**Playback error** under the player, or a notice above the list of calls, means the recording did not load or play.

1. Select **Try again** in the notice. For **Playback error**, close the dialog, open the call again and select the play button.
2. If the message stays, tell your administrator what it says.

### Your note does not appear

The note was not saved, and Voxbi Desktop shows no message. Your text is still in the box.

1. Select **Save note** again, or **Save** for a change to your note.
2. If the note still does not appear, copy your text, close the dialog and open the call again. Paste the text and save it.
