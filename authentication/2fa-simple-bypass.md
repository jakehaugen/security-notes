# 2FA simple bypass

**Solved:** December 24, 2026  

**Lab:** PortSwigger Web Security Academy, *2FA simple bypass* (Apprentice)  
**Category:** Authentication  
**Attack surface:** the login flow (`POST /login` → `POST /login2`)  
**Goal:** log in to the victim's account without their 2FA code.  

> Authorized PortSwigger training lab. The lab instance URL and the session
> cookies are randomized per session and expire, so none of it is a real secret.

---

## What's actually going on here

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/2fa-bypass-flow-dark.svg">
  <img alt="Two columns comparing the intended two-step login against the bypass. The intended flow is username and password as step one, the emailed 2FA code as step two, then the account page. The bypass does step one as carlos, which mints a logged-in session, then skips the 2FA page entirely and requests the account page directly, which is served. The account page only checks that you are logged in, not that you finished the second step." src="images/2fa-bypass-flow-light.svg">
</picture>

The login here is two steps. First you post a username and password to `/login`. If
they're right, the server logs you in and sends you to `/login2`, the second screen,
which asks for a 4-digit code emailed to the account. Post the right code and you land on
`/my-account`.

I have `carlos`'s username and password but not his email, so I can't read his code. The
flaw isn't in the code itself. It's that the account page never checks whether you
finished the second step. Once step one logs you in, the session is already good enough
to reach `/my-account`. The 2FA screen is a page the app sends you to, not a gate it
enforces on the way to the account.

This is the first lab I came into completely cold, no reading first. I had a lot of ideas
and most of them were wrong, which is in the Mistakes section below. This is the path that
worked.

---

## Step 1. Walk my own login and watch the requests

I logged in with my own credentials, `wiener:peter`, with Burp intercepting, and read the
sequence request by request.

- `POST /login` with `username=wiener&password=peter` returned a `302` to `/login2` and
  set a fresh session cookie. So I'm already logged in after step one, before any code.
- The lab has an email client, and a "Your security code is ..." email showed up there.
- Entering the code posted `POST /login2` with `mfa-code=1459`, which returned a `302` to
  `/my-account?id=wiener`.

Two things stood out. I hold a session the moment step one succeeds, and the thing that
actually lands me on the account page is just a request to `/my-account`.

---

## Step 2. Confirm the account page doesn't check the second step

If step one already mints a working session, then the question is whether `/my-account`
cares that I finished step two. I didn't have to break the code, I had to see if the page
would serve me without one.

So I logged in as `carlos` to mint his session. `POST /login` with
`username=carlos&password=montoya` returned the same `302` to `/login2` and handed back a
fresh session cookie. That cookie is the "passed step one, pending 2FA" state.

![Burp Repeater. POST /login with carlos's username and password returns a 302 to /login2 and sets a fresh session cookie. This is the stage-1 session: logged in, but before the 2FA step.](images/2fa-bypass-stage1-cookie.png)

Then, instead of touching `/login2`, I took that cookie and requested the account page
directly: `GET /my-account?id=carlos`.

It returned `carlos`'s account page. Username `carlos`, his email address, his change-email
form. No code entered, the second step skipped entirely.

![Burp Repeater. A request to /my-account carrying carlos's step-1 session cookie returns his account page, showing "Your username is: carlos" and his email address. No 2FA code was ever submitted.](images/2fa-bypass-carlos-account.png)

---

## Step 3. Trigger the solve

The lab checks server-side whether `carlos`'s account page was accessed, so the Repeater
request above already flipped it to solved. The same move works straight from the browser:
log in as `carlos`, and when the 2FA screen loads, change the URL to `/my-account` and go.
You land on his account.

![The solved lab banner reading "Congratulations, you solved the lab!"](images/2fa-bypass-solved.png)

---

## Mistakes I actually made

I spent most of this lab trying to defeat the 2FA step head-on instead of asking whether
it was enforced at all. Two things I actually tried, and one I talked myself out of:

**I tried forging the `Referer`.** I noticed the account-step request carried
`Referer: .../login2` while the first step carried `Referer: .../login`, and guessed the
app used that header to tell "has done 2FA." I changed it on a `carlos` login and it did
nothing, the response still sent me to `/login2`. A client-controlled header isn't what
authorizes you, so spoofing it changes nothing.

**I tried submitting `/login2` with a made-up code.** I posted `mfa-code=1111` on
`carlos`'s session, thinking any value might slip through. It came back `400 Bad Request`,
and a blank submission returned "Missing parameter 'mfa-code'". So the server does validate
the code on that endpoint. Forging the code isn't the path, which is a hint that the path
is somewhere else.

**I considered brute-forcing the 4-digit code, but didn't.** Only 10,000 guesses, so it
crossed my mind. But an Apprentice lab called "simple bypass" didn't feel like it wanted a
10,000-request attack, so I set it aside and kept looking. That instinct was right, for the
wrong reason: brute-forcing a 2FA code is a real technique, it just belongs to a different,
harder lab. Here the code is never required to reach the account at all.

The move that worked was to stop attacking the second step and look at what happens after
the first one. The session minted at step one was already enough.

---

## How you defend against it

- **Enforce the second factor on the protected pages, not just at the 2FA screen.** The
  real check is: is this session fully authenticated, 2FA included? Put that check on
  `/my-account` and every page behind the login, not only on the step that collects the
  code.
- **Track the session's authentication level.** After step one the session should be
  marked "pending 2FA" and treated as not-yet-logged-in. Only after a valid code should it
  flip to fully authenticated. Here the step-one session was already trusted, which is the
  flaw.
- **Don't rely on the flow to enforce the flow.** Sending the user to `/login2` isn't the
  same as requiring `/login2`. A user can skip a redirect and request the next page
  directly, so the gate has to live on the destination, not on the hand-off.

---

## A note from the design side

The two-step login looks complete when you click through it. Password, then code, then the
account. Each screen hands you to the next, so the flow reads as if every step is required.
The gap is that the hand-off between screens isn't a lock. The app points you at step two
but doesn't insist you came through it before serving step three.

That's the same seam I keep running into: a flow that's correct when you follow it in order,
and open when you skip a step. The 2FA page assumes you'll only arrive at the account by
passing through it, the same way the earlier labs assumed you'd only reach a result by going
through a specific screen. After fifteen years designing the steps between screens, the part
I notice first is what happens when someone doesn't take them in order.
