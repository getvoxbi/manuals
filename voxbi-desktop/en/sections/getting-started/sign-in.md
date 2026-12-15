---
title: Sign in
manual: voxbi-desktop
section: getting-started
roles: [user]
applies_to: { app: Voxbi Desktop, platforms: [web, macos], min_version: "" }
index: [sign in, log in, forgot password, reset password, verification code, Microsoft sign-in, invitation, sign out]
legal: []
locale: en
---

## Sign in the first time

Your administrator, the person who manages Voxbi in your company, invites you by email or by text message. The link works for at most 5 minutes.

1. Open the invitation: an email titled "Welcome to Voxbi", or a text message with a link.
2. On the computer where you use Voxbi, select **Accept invitation** in the email, or type the link from the text message into the browser. Voxbi opens in your web browser, also on a Mac.
3. If the link has expired, the sign-in page opens with no message. Ask your administrator for a new invitation, or follow [Sign in with a verification code](#sign-in-with-a-verification-code).

Related: [Sign in](#sign-in), [Sign in with a verification code](#sign-in-with-a-verification-code).

## Sign in

Voxbi does not send a password for a new account.

![The password step with a password typed: password field, Forgot password?, Sign in and Email me a verification code, numbered 1 to 4](images/sign-in-password-screen.svg)

1. Open the Mac app, or go to `https://voxbi.team` in your web browser.
2. In **Email or account**, type your work email address, for example `lea.martin@northwind.example`.
3. Select **Continue**.
4. If you have no password yet, select **Email me a verification code** (4) and continue at step 3 of [Sign in with a verification code](#sign-in-with-a-verification-code). To set a password instead, select the **Forgot password?** link (2) and continue at step 3 of [Reset a forgotten password](#reset-a-forgotten-password).
5. Type your password in **Password** (1).
6. Select **Sign in** (3). Voxbi opens.

Related: [Reset a forgotten password](#reset-a-forgotten-password), [Sign in with a verification code](#sign-in-with-a-verification-code), [Sign in with Microsoft](#sign-in-with-microsoft), [Permissions](permissions.md#microphone).

## Reset a forgotten password

1. On the sign-in page, type your email address and select **Continue**.
2. Select **Forgot password?** below the password field.
3. On the page that opens, your email address is filled in. Select **Request**.
4. In the email you receive, select **Reset password**.
5. In **Password** and **Confirm password**, type a new password of at least 8 characters, with an uppercase letter, a lowercase letter and a number. Besides letters and numbers, use only `$ % . : , ; _ - < > | { } ( ) [ ] + * !`.
6. Select **Confirm**. The page signs you in.

In the Mac app, sign in with your new password.

Related: [Sign in with a verification code](#sign-in-with-a-verification-code), [Change your password](../settings/account.md#change-your-password), [No email arrives](#no-email-arrives).

## Sign in with a verification code

1. On the sign-in page, type your email address and select **Continue**.
2. Select **Email me a verification code**.
3. Open the email you receive and find the 6-digit number.
4. In **Verification code** (1), type the number.
5. Select **Sign in**. Voxbi opens.

Below the field are a countdown from 5:00 (2) and **Send a new code** (3).

![The verification code step: code field, countdown and Send a new code, numbered 1 to 3](images/sign-in-code-screen.svg)

Related: [Reset a forgotten password](#reset-a-forgotten-password), [No email arrives](#no-email-arrives).

## Sign in with Microsoft

The Microsoft button shows only if your company turned it on.

1. On the sign-in page, type your work email address and select **Continue**.
2. Select **Microsoft**, below the sign-in button.
3. Sign in on the Microsoft page. In the Mac app, this page opens in your web browser, and Voxbi comes back to the front when you finish.

Related: [Sign in](#sign-in), [Sign-in with Microsoft fails](#sign-in-with-microsoft-fails).

## Sign out

Closing Voxbi keeps you signed in, so follow these steps on a shared computer.

1. In the top bar, select **Settings** (the gear icon at the right end).
2. At the bottom of the list on the left, select **Sign out** (1). In a narrow window, it is the red icon.

The sign-in page opens, with no question to confirm.

![The Settings list with Sign out at the bottom, numbered 1](images/sign-in-settings-sign-out.svg)

Related: [Sign in](#sign-in), [Voxbi signed you out](#voxbi-signed-you-out).

## Troubleshooting

### The page says "Invalid credentials"

1. Check the address shown above the password field. To change it, select **Use a different account**.
2. Type your password again.
3. If it still fails, [reset your password](#reset-a-forgotten-password).
4. If the reset fails too, ask your administrator.

### The page asks for an account and an extension

What you typed is not a full email address.

1. Select **Use a different account**.
2. Type your full work email address and select **Continue**.

### The page says "That code is not valid or has expired"

1. Check that you typed the number from the newest email.
2. If it still fails, select **Send a new code**.

### No email arrives

1. If you wait for a verification code, check the email address on the verification code page. Select **Send a new code**.
2. If you wait for a reset email, repeat steps 1 to 3 of [Reset a forgotten password](#reset-a-forgotten-password) and check the address you type.

### The page says "Sign-in failed (429)"

Too many sign-in attempts came from your office network in 1 minute. Wait 1 minute, then try again.

### Sign-in with Microsoft fails

The page says "Single sign-on failed or was cancelled."

1. Type your email address and select **Continue**.
2. Select **Microsoft** again.

### The Mac app shows "No internet connection"

1. Check that your computer is connected to the internet.
2. Select **Retry**.

### Voxbi signed you out

Sign in again.
