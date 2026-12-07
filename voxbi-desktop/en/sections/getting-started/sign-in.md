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

Your administrator, the person who manages Voxbi in your company, invites you by email or by text message.

1. Open the invitation: an email titled "Welcome to Voxbi", or a text message with a link.
2. In the email, select **Accept invitation**. In a text message, select the link.

On a computer, the link signs you in to Voxbi in your web browser. It does not open the Mac app or set a password. To sign in to the Mac app, or again later, use a verification code: a six-digit number sent to your email.

If the link no longer works, or no invitation came, ask your administrator to send a new one. They need your email address or your mobile number to send it.

Related: [Sign in with a verification code](#sign-in-with-a-verification-code), [Reset a forgotten password](#reset-a-forgotten-password).

## Sign in

1. Open the Mac app, or go to `https://voxbi.team` in your web browser. When you are signed out, the sign-in page opens.
2. In **Email or account**, type your work email address, for example `lea.martin@northwind.example`, and select **Continue**.
3. In **Password**, type your password. If you have none, select **Email me a verification code** to sign in now, or **Forgot password?** under the field to set a new one.
4. Select **Sign in**. Voxbi opens, signed in.

After **Continue**, use the password field (1), where the eye icon at the end shows what you type, and **Forgot password?** (2). Below them are other ways to sign in, such as **Microsoft** (3) and **Email me a verification code** (4).

![The sign-in page after Continue, with the password field and the other sign-in options, numbered 1 to 4](images/sign-in-password-screen.svg)

Related: [Sign in with Microsoft](#sign-in-with-microsoft), [Sign out](#sign-out), [Permissions](permissions.md).

## Reset a forgotten password

1. On the sign-in page, type your email address and select **Continue**.
2. Under **Password**, select **Forgot password?**.
3. On the page that opens, your email address is filled in. Below it, select **Request**, and the page says a message will be sent to that address.
4. In the email, select **Reset password**; if none comes, check your spam folder, then ask your administrator. On the page that opens, **Account** and **Extension number** are filled in and locked.
5. In **Password** and **Confirm password**, type your new password: at least 8 characters, with one uppercase letter, one lowercase letter and one number.
6. Select **Confirm**. You can select it only when the password meets these rules and both fields match.

The page signs you in to Voxbi in your web browser. In the Mac app, sign in with your new password.

Related: [Sign in with a verification code](#sign-in-with-a-verification-code), [Change your password](../settings/user.md#change-your-password).

## Sign in with a verification code

Use this when you need to sign in now and do not know your password.

1. On the sign-in page, type your email address and select **Continue**.
2. Select **Email me a verification code**.
3. Open the email you receive and find the six-digit number.
4. In **Verification code**, type the number and select **Sign in**. Voxbi opens, signed in.

If no email arrives, or the page says "That code has expired.", select **Send a new code** below **Sign in**, then type the newest number.

Related: [Reset a forgotten password](#reset-a-forgotten-password), [No verification email arrives](#no-verification-email-arrives).

## Sign in with Microsoft

1. On the sign-in page, type your work email address and select **Continue**.
2. Select **Microsoft**.
3. Sign in on the Microsoft page. In the Mac app, it opens in your web browser, and the Voxbi window comes back to the front when you finish.

When Microsoft accepts your account, Voxbi opens, signed in.

**Microsoft** appears only when your company turned on Microsoft sign-in. If it is missing, sign in with your password or a verification code, or ask your administrator.

Related: [Sign in](#sign-in), [Sign-in with Microsoft fails](#sign-in-with-microsoft-fails).

## Sign out

Closing Voxbi keeps you signed in. On a shared computer, use these steps before you leave.

1. Select the gear icon at the right end of the top bar. The Settings window opens.
2. Select **Sign out** (1), below the line at the end of the settings list. In a narrow window, the list shows icons only: select the red door icon at the bottom of the strip.

Voxbi does not ask you to confirm. It signs you out and the sign-in page opens.

![The Sign out button at the bottom of the Settings list](images/sign-in-sign-out.svg)

Related: [Sign in](#sign-in), [Voxbi signed you out](#voxbi-signed-you-out).

## Troubleshooting

### The page says "Invalid credentials"

The email address or the password is wrong.

1. Check the email address shown above the password field. To change it, select **Use a different account**, the link below the buttons.
2. Type your password again.
3. If it still fails, reset your password. If the reset fails too, ask your administrator.

### The page says "That code is not valid or has expired"

1. Check that you typed the number from the newest email.
2. If it still fails, select **Send a new code**.

### No verification email arrives

1. Check the email address shown on the page.
2. Check your spam or junk folder.
3. Select **Send a new code**.
4. If nothing arrives, ask your administrator.

### The page says "Load failed", "Failed to fetch" or "Login temporarily unavailable"

Voxbi could not reach its sign-in service. "Could not send a code right now" has the same cause.

1. Check that your computer is connected to the internet.
2. Wait 1 minute, then try again.
3. If the message comes back, ask your administrator.

### The page says "Sign-in failed (429)"

Wait 1 minute, then try once.

### Sign-in with Microsoft fails

The page says "Single sign-on failed or was cancelled." Single sign-on here means the Microsoft sign-in.

1. Type your email address, select **Continue**, then select **Microsoft** again.
2. If the message comes back, ask your administrator.

### The page asks for an account and an extension

What you typed is not a full email address.

1. Select **Use a different account**, the link below the buttons.
2. Type your full work email address and select **Continue**.

### Voxbi signed you out

The sign-in page opens without a message.

1. Sign in again.
2. If it happens often, tell your administrator.
