# Username enumeration via account lock

**Solved:** December 25, 2026  

**Lab:** PortSwigger Web Security Academy, *Username enumeration via account lock* (Practitioner)  
**Category:** Authentication  
**Attack surface:** the login form (`POST /login`)  
**Goal:** enumerate a valid username, then brute-force its password and log in.  

> Authorized PortSwigger training lab. The lab instance URL and the session
> cookies are randomized per session and expire, so none of it is a real secret.

---

## What's actually going on here

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/account-lock-flow-dark.svg">
  <img alt="Two panels showing how the account lock backfires. Panel one, enumeration: the same username is tried a handful of times. An invalid username keeps returning the normal invalid-login error, while a valid username trips a lockout message after a few attempts, so the lock announces which accounts are real. Panel two, brute force: a password sweep comes back as three kinds of response, the normal invalid-login error, the account-lock message, and one response with no error at all. That no-error response is the correct password. It is not a completed login, just a 200 page with no error, but it reveals the password, which is used to log in once the lock resets." src="images/account-lock-flow-light.svg">
</picture>

Locking an account after a few failed logins feels like the right call. It slows down
someone hammering a single account. The catch is that the lock has two side effects that
help an attacker instead.

The first is enumeration. Only a real account can be locked. A username that doesn't exist
has nothing to lock, so it just keeps returning the normal error. Send a handful of bad
logins at each candidate username and the valid one answers differently: it locks. The lock
message tells you the account is real.

The second is that the lock doesn't stop a brute force. When you sweep a password list
against the valid account, the results come back as three kinds of response: the normal
invalid-login error, the account-lock message, and one response that carries no error at
all. That no-error response is the correct password. It isn't a completed login. It comes
back `200` with no error, not a `302` redirect to the account, because the lock is still
holding. A wrong password shows the invalid-login error, a locked attempt shows the lockout
message, and the right password shows neither. That absence is the tell. You still wait for
the lock to clear and log in for real, but the sweep has already handed you the password.
The lock slows the attack down. It doesn't stop it.

---

## Step 1. Check how the lock reacts to a bad username

I logged in a few times with a username I was sure didn't exist, `test`, wrong password
each time. After six tries, no lock. The response stayed the same "Invalid username or
password" every time.

That told me the lock is tied to a real account, not to my session or my IP. A username
with no account behind it never locks. So the lock itself is an oracle: if a username can be
locked, the account exists.

---

## Step 2. Enumerate the username

I took a list of candidate usernames and repeated each one four times back to back, so each
account would get enough failed attempts to trip its lock. Quick way to build that list in
VS Code with regex find and replace:

- Find: `^(.+)$`
- Replace: `$1\n$1\n$1\n$1`

Then a Burp Intruder **Sniper** attack on `POST /login`, payload position on `username`,
password left as a fixed wrong value.

I sorted the results by response length. One username came back a different size from all
the others, and its response was the lockout message, "You have made too many incorrect
login attempts." That was `adm`. Every other username kept returning the plain invalid-login
error.

![Burp Intruder results sorted by length. The username adm stands out with a different response length, and its response is the account-lock message. Every other candidate username returns the normal invalid-login error.](images/account-lock-enum-results.png)

---

## Step 3. Brute-force the password past the lock

Now I had the username and needed its password, but the account locks after three failed
attempts. My first instinct was to get around that, and it was wrong. It's in the Mistakes
section below.

What actually worked was simpler than a bypass. I pointed a **Sniper** attack at the
`password` field with `adm` fixed as the username and a password list, and let it run. The
results came back as three kinds of response: the normal invalid-login error, the
account-lock message, and one response that carried no error at all. That one was the
correct password, a common number from the candidate list.

It wasn't a successful login. The winning request came back `200` with no error, not a
`302` redirect to the account, so it didn't log me in. A wrong password shows the
invalid-login error, a locked attempt shows the lockout message, and the right password
shows neither. The clean, error-free page is what gives it away.

I surfaced it by sorting on response length, since that no-error page is a different size
from both the invalid-login error and the lockout message.

![Burp Intruder results for the password attack, sorted by length. One response is a different length from the rest and contains no error message. That no-error row is the correct password, a 200 page rather than a completed login; the surrounding responses are either the normal invalid-login error or the account-lock message.](images/account-lock-password-results.png)

PortSwigger's own route is a Grep Extract rule on the error message instead, then look for
the one row with no error text. Same request either way.

---

## Step 4. Log in

The lock was still cooling down, so I waited about a minute, logged in through the browser as
`adm` with that password, and the lab flipped to solved.

![The solved lab banner reading "Congratulations, you solved the lab!" above adm's account page.](images/account-lock-solved.png)

---

## Mistakes I actually made

**I assumed I had to beat the lock the way I beat the last one.** In the response-timing lab
the lockout keyed on my IP, and I got past it by spoofing `X-Forwarded-For` so every request
looked like a new client. So here I reached for the same move: rotate the forwarded IP and
brute-force freely. It didn't work. The lockout messages kept coming right through the run.
This lock is tied to the account, not to the client IP, so pretending to be a new IP changes
nothing. I'd pattern-matched to the previous lab instead of checking what this lock actually
keys on, which I'd already seen in Step 1 when a bad username never locked.

The thing that got me unstuck was realizing I didn't need to defeat the lock at all. The
correct password shows up in the brute-force results as the one response with no error, even
though the lock still stops that request from logging in. I read the password off that row
and logged in for real once the lock reset. The lock slowed the attack down. It didn't stop
it.

---

## How you defend against it

- **Don't let the lock confirm which accounts are real.** The valid username locked while a
  fake one never did, and that difference is what tells real accounts from fake. Return the same response
  whether or not the account exists, and don't surface a lock state that only a real account
  can reach.
- **Rate-limit in a way a timer reset doesn't undo.** A lock that clears after a minute just
  slows the attack down. Pair it with controls that track the attacker across the reset, like
  increasing delays, CAPTCHA after repeated failures, or blocking the source rather than the
  account.
- **Lock on the attacker, not the victim.** Account locking lets anyone lock a real user out
  by failing their login on purpose. Watching the source of the attempts, instead of punishing
  the account being guessed, avoids both that denial-of-service and this brute-force window.
