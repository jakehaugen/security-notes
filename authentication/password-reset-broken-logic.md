# Password reset broken logic

**Solved:** December 27, 2026  
**Lab:** PortSwigger Web Security Academy, *Password reset broken logic* (Apprentice)  
**Category:** Authentication  
**Attack surface:** the password reset flow (`POST /forgot-password`)  
**Goal:** reset Carlos's password, then log in and reach his account page.  

> Authorized PortSwigger training lab. The lab instance URL, the session cookie, and the
> emailed reset token are randomized per session and expire, so none of them are real
> secrets.

---

## What's actually going on here

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/password-reset-broken-logic-flow-dark.svg">
  <img alt="Two columns comparing how the reset should work against the flaw. On the left, the token is what decides whose account gets changed: you request a reset, the token is emailed to you, and only your password changes. On the right, the username in the submitted form is what decides: I request a reset for my own account to get any valid token, submit the form with username set to carlos, the server never checks that the token belongs to carlos, and his password changes instead." src="images/password-reset-broken-logic-flow-light.svg">
</picture>

A password reset usually works in two parts. You ask for a reset, the site emails you a
one-time token tied to your account, and you follow the link to set a new password. The
token is the thing that proves it's really you, because only you can read your own inbox.

Here the token is handed out fine, but the form that sets the new password also carries a
`username` field, and that field is what the server trusts to decide whose password to
change. The token is checked for being valid, not for belonging to the account named in the
request. So a valid token from my own inbox, plus `username=carlos`, resets Carlos.

---

## Step 1. Walk my own reset and read the request

I ran the reset on my own account first, with Burp intercepting, to see the shape of it.

- On the login page I used "Forgot password?" and entered `wiener`. The site sent an
  "Account recovery" email to the lab's email client.
- The email held a link to `/forgot-password?temp-forgot-password-token=...`. Opening it
  showed a "New password" / "Confirm new password" form. Nothing odd in the URL on its own,
  just the token.

![The account-recovery email in the lab's email client, with a reset link containing a temp-forgot-password-token.](images/password-reset-broken-logic-email-token.png)

Then I filled in a new password and submitted, catching the request. That's where the
interesting part was:

```
POST /forgot-password?temp-forgot-password-token=<token> HTTP/2
Host: <lab>.web-security-academy.net
Content-Type: application/x-www-form-urlencoded

temp-forgot-password-token=<token>&username=wiener&new-password-1=<new>&new-password-2=<new>
```

The token is in the URL and again in the body, which is expected. The part that stood out
is `username=wiener` sitting right there in the body. The form is telling the server which
account to reset, instead of the server deriving that from the token.

---

## Step 2. Ask who the server actually trusts

If the token were bound to the account, the `username` field would be redundant, or the
server would reject a mismatch. The question was whether it checks that at all.

So I requested a fresh reset for my own account to get a valid, unused token, sent that
request to Repeater, and changed one thing: `username` from `wiener` to `carlos`. I left my
own token in place and set both password fields to a value of my choosing.

```
temp-forgot-password-token=<my token>&username=carlos&new-password-1=<new>&new-password-2=<new>
```

It came back `302 Found` with `Location: /`, the same success response my own reset gave.
The server accepted my token and changed Carlos's password, because it never checked that
the token was issued for Carlos.

![Burp Repeater. The reset request with my own valid token but username changed to carlos returns a 302 Found, the same success response as resetting my own account.](images/password-reset-broken-logic-request-302.png)

---

## Step 3. Log in as Carlos

With his password now set to the value I chose, I went to the login page and signed in as
`carlos`. That dropped me on `/my-account?id=carlos`, and the lab flipped to solved.

![The solved lab banner above Carlos's "My Account" page, showing "Your username is: carlos".](images/password-reset-broken-logic-solved.png)

---

## Mistakes I actually made

I started out assuming I'd need Carlos's own token, and spent a minute looking at mine
trying to work out how I'd ever get his. That was the wrong frame. The token isn't what
names the account in this request, the `username` field is, and the server doesn't tie the
two together. Once I stopped treating the token as the thing I had to steal and tried my own
valid token with his username, it worked on the first send.

---

## How you defend against it

- **Bind the token to the account and reset only that account.** The token should map to
  one specific user on the server side, and the reset should change that user's password.
  Derive the account from the token, don't take it from a `username` field the client
  controls.
- **Drop the user-supplied identity from the request.** If the account is already fixed by
  the token, the form doesn't need a `username` at all. A field the client can set is a
  field an attacker can change.
- **Expire and single-use the token.** It should be valid once, for a short window, and tied
  to the request that generated it, so a leftover or reused token can't be pointed at
  someone else.
