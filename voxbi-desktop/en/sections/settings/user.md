---
title: User
manual: voxbi-desktop
section: settings
roles: [user]
applies_to: { app: Voxbi Desktop, platforms: [web, macos], min_version: "" }
index: [account information, change password, password, date format, right to disconnect, sign in with URL, sign-in link, QR code sign-in, sign in on phone]
legal: []
locale: en
---

## View your account information

1. Select the gear icon at the right end of the top bar. Settings opens on **User** (the person icon), at the top of the Settings menu on the left.
2. In **Account information**, check your picture, **Email**, **First name** and **Family name**.

Look for **User** in the Settings menu (1) and the **Account information** card (2).

![The Settings window open on User, with User in the Settings menu and the Account information card numbered 1 and 2](images/user-settings-orient.svg)

To change these details or your picture, ask your administrator, the person who manages Voxbi in your company.

Related: [Change your password](#change-your-password), [Sign in](../getting-started/sign-in.md#sign-in).

## Change your password

You need your current password. If you do not know it, see [Reset a forgotten password](../getting-started/sign-in.md#reset-a-forgotten-password).

1. Select the gear icon at the right end of the top bar. Settings opens on **User**.
2. In **Change password**, below **Date format**, type your password in **Current password**.
3. In **New password**, type the new one, without spaces or hyphens. Each row under **Your new password needs** gets a check mark when the password meets it.
4. In **Confirm new password**, type the new password again. **Passwords match** appears under the field.
5. Select **Change password**. The three fields clear.
6. Check the change: at the bottom of the Settings menu, select **Sign out** (the red logout icon).
7. Sign in with your email and the new password. If Voxbi opens, it worked.

A new password needs at least 8 characters, one uppercase letter, one lowercase letter and one number. Use only letters, numbers and these symbols: `$ % . : , ; _ < > | { } ( ) [ ] + * !`; another symbol makes a red message appear under **New password**.

To see what you typed, select the eye icon at the end of the field.

The **Change password** button stays gray until all three fields are filled, every rule has a check mark (1), **Passwords match** appears (2) and no red message shows under **New password**.

![The Change password card filled in, with all four rules checked (1), Passwords match shown (2) and the button ready](images/user-change-password-verify.svg)

Related: [Sign out](../getting-started/sign-in.md#sign-out), [You cannot sign in with your new password](#you-cannot-sign-in-with-your-new-password).

## Sign in a phone with a QR code

Use this to sign in to the Voxbi app on your phone without a password. Anyone who scans the QR code while it works signs in as you, so do not leave it on a screen others can see.

1. On your computer, select the gear icon at the right end of the top bar. Settings opens on **User**, with **Mobile sign-in QR code** as the last card.
2. On your phone, open the Voxbi app. On the sign-in page, tap **Scan QR code**.
3. If your phone asks, allow Voxbi to use the camera.
4. Point the camera at the QR code on your computer.

The phone shows "Signing in…", then opens Voxbi.

The QR code stops working after a few minutes but stays on the screen. If the page has been open longer, in the Settings menu, select **Appearance** (the palette icon), then **User**.

Related: [Copy your sign-in link](#copy-your-sign-in-link), [Your phone says the sign-in failed](#your-phone-says-the-sign-in-failed).

## Change your date format

Your choice applies to call history, conferences and the **Calendar**, **Attendance** and **Management** pages. **Attendance** and **Management** show only while **Tempus version** in **Experimental** is `v2`. See [Attendance is missing from the sidebar](../attendance/timepoints-and-corrections.md#attendance-is-missing-from-the-sidebar).

1. Select the gear icon at the right end of the top bar. Settings opens on **User**.
2. In **Date format**, the second card, select a format. Each option shows today's date written that way.
3. Optional: Turn on **Hide the year for dates in the current year**.

Dates in Voxbi change at once.

The last two formats, like `2 December` and `2 Dec`, always leave out the current year. While one is selected, you cannot use the switch.

Related: [Browse call history](../history/browse-call-history.md), [Change the language](appearance.md#change-the-language).

## Turn right to disconnect on or off

Right to disconnect stops your mobile numbers, and Teams if you use it, from ringing with your extension. It acts while your status is one your administrator marked as unavailable. Ask your administrator which statuses those are.

Voxbi on your computer, and your deskphone if you have one, still ring. Unanswered calls follow your extension's no-answer setting, such as voicemail.

1. Select the gear icon at the right end of the top bar. Settings opens on **User**.
2. In **Right to disconnect**, below **Change password**, select the switch. It is on when it is colored, with the knob at the right.

If the switch moves back to where it was, the change was not saved. Select it again.

Related: [Set your status](../main-interface/status-and-do-not-disturb.md#set-your-status), [Ring your mobile with your extension](phone.md#ring-your-mobile-with-your-extension).

## Copy your sign-in link

> [!WARNING]
> Anyone who has this link can sign in as you, without a password, and make calls on your behalf. Do not share it or paste it where others can read it.

1. Select the gear icon at the right end of the top bar. Settings opens on **User**.
2. In **Sign in with URL**, above the QR code, select **Copy** beside your sign-in link. The button reads **Copied**.

Related: [Sign in](../getting-started/sign-in.md#sign-in), [Sign in a phone with a QR code](#sign-in-a-phone-with-a-qr-code).

## Troubleshooting

### The Change password button stays gray {#the-change-password-button-stays-grey}

1. Check that all three fields are filled.
2. Check that every row under **Your new password needs** has a check mark.
3. If a red message appears under **New password**, remove any hyphen and any symbol the message does not list.
4. Type the new password again in **Confirm new password**, until **Passwords match** appears.

### You cannot sign in with your new password

The password was not changed, for example because the current password you typed was wrong.

1. Sign in with your old password.
2. Select the gear icon at the right end of the top bar and change the password again. Select the eye icon in **Current password** to check what you type.

### Your phone says the sign-in failed

The phone could not sign in with that QR code, for example because it expired.

1. On your computer, in the Settings menu, select **Appearance** (the palette icon), then **User**.
2. Scan the new QR code with your phone.

### The QR code card says "Unable to generate QR code."

1. Check that your computer is connected to the internet.
2. In the Settings menu, select **Appearance** (the palette icon), then **User**.
3. If the message comes back, ask your administrator to check that your account has an extension.

### You do not see Right to disconnect

Your administrator has not allowed it for your account. Ask them to turn it on.
