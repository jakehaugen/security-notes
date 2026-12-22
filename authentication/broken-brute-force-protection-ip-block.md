# Broken brute-force protection, IP block

**Solved:** December 21, 2026  

**Lab:** PortSwigger Web Security Academy, *Broken brute-force protection, IP block* (Practitioner)  
**Category:** Authentication  
**Attack surface:** the login form (`POST /login`)  
**Goal:** brute-force the victim's password, log in, and reach their account page.  

> Authorized PortSwigger training lab. The lab instance URL and the password are
> randomized per session and expire, so none of it is a real secret.

---

## The flow, and where it breaks

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/ip-block-flow-dark.svg">
  <img alt="Two columns comparing attacks on a login that locks an IP after three straight failed logins and resets the counter to zero on any successful login. On the left, guessing the victim carlos straight through: three failures in a row take the counter to the limit and the IP is locked for a minute. On the right, weaving a valid wiener:peter login between the guesses: every success resets the counter to zero, so it never climbs past one failure, the lock never trips, and the guessing can run until the right password returns a 302." src="images/ip-block-flow-light.svg">
</picture>

The three labs before this one were all username enumeration:
[different responses](username-enumeration-via-different-responses.md),
[subtly different responses](username-enumeration-via-subtly-different-responses.md),
and [response timing](username-enumeration-via-response-timing.md). This one hands me
the victim's username outright, `carlos`, so there is nothing to enumerate. The target
is the brute-force protection itself, and the lab tells me up front that it has a logic
flaw.

The protection is a lockout. Fail the login a few times in a row and the form stops
answering:

```
You have made too many incorrect login attempts. Please try again in 1 minute(s).
```

The flaw is in how the lockout resets. A successful login clears the counter. So if I
own one working account and slip a valid login in between my guesses, I keep resetting
the counter before it ever reaches the limit. That is why the lab gives me my own
credentials, `wiener:peter`, alongside the victim's username. They aren't for logging in
as the victim, they're the reset button.

---

## Step 1. Find the protection

I went straight at the lockout, throwing wrong passwords at `carlos` to see what the form
did. The first three wrong guesses each returned "incorrect password." The fourth attempt
was the first to return the lockout message, with a one-minute timer. So three failures
in a row lock the IP, and the fourth request is blocked before it's even checked.

To confirm the counter resets on a success, I ran a small test. Starting from a clean
count (I reset the lab rather than wait out the minute), I made two wrong `carlos`
logins, then logged in correctly as `wiener:peter`, logged out, and went back to failing
`carlos` logins while counting. It took a full three failures to lock me again, not one.
If the successful login hadn't cleared the count, the two earlier failures would have
left me one away from the lock. It took the full three, so the success had wiped the
count. That was the flaw confirmed: a successful login resets the counter.

---

## Step 2. Build the alternating attack

The plan is a single Intruder run that alternates a valid login with each guess:
`wiener:peter`, `carlos:guess1`, `wiener:peter`, `carlos:guess2`, and so on. Every
other request is a success that resets the counter, so the `carlos` failures never
stack up.

The attack type for walking two lists in lockstep is **Pitchfork**: it pairs the first
username with the first password, the second with the second, instead of trying every
combination. So I put a payload position on both the `username` and `password` fields
and built two lists that line up row by row:

- **Usernames:** `wiener`, `carlos`, `wiener`, `carlos`, ... all the way down.
- **Passwords:** `peter`, `guess1`, `peter`, `guess2`, ...

For the password list I started from the candidate password file and used a regex
find-and-replace in my editor to drop a `peter` line in front of every candidate: find
`^`, replace with `peter\n`. The username list is just `wiener` and `carlos` repeated
to the same length. Both lists have to be the same length and aligned, so row one is
`wiener:peter`, row two is `carlos:guess1`, and the pairing holds the whole way down.

---

## Step 3. Keep the requests in order

My first run still locked me out. Even the `wiener:peter` rows started coming back with
the "too many incorrect attempts" message, which made no sense if a valid login is
supposed to reset the counter.

The alternation was right, but it only works if the requests reach the server **in
order**. By default Burp sends several at once, over multiple connections, so they don't
arrive in my neat valid, invalid, valid, invalid sequence. A clump of `carlos` failures
can land back to back before any `wiener` reset gets in, the counter hits the limit, and
the IP locks. By the time a `wiener` row arrives, it meets a lock that's already on.

The fix is to send one request at a time, strictly in sequence. In the attack's Resource
pool I made a new pool with **Maximum concurrent requests** set to 1:

![Burp Intruder Resource pool tab, creating a new pool with maximum concurrent requests set to 1, so requests are sent strictly one at a time and in order.](images/ip-block-resource-pool.png)

It runs slower, one request at a time, but the order holds, and that is what makes the
reset trick work.

---

## Step 4. Run it

With the pool set to one request at a time, I started the attack and sorted the results
by status code. Every wrong `carlos` guess returned a `200` with the login page. Exactly
one `carlos` row returned a `302`, redirecting to `/my-account?id=carlos`. Its payload
was the password.

![Burp Intruder results sorted by status code. Every carlos guess returns a 200 except one, which returns a 302 with Location /my-account?id=carlos. The winning password in the Payload 2 column is redacted.](images/ip-block-results.png)

The winning password was a common word from the candidate list, masked here.

---

## Step 5. Log in

I used `carlos` and that password in the real login form and landed on the account page.
Lab solved.

![The solved lab. The My Account page is open for carlos and the lab banner reads "Congratulations, you solved the lab!"](images/ip-block-solved.png)

---

## Mistakes I actually made

**I thought the alternation alone was enough.** The logic was right: weave a valid login
between the guesses to keep resetting the counter. What I missed is that Burp fires
requests concurrently by default, so they don't hit the server in the order I laid them
out. The guesses clumped together and tripped the lockout anyway. The failure didn't
look like a timing or ordering problem at first, it looked like the reset trick wasn't
working at all, because even the valid logins came back locked. Forcing one request at a
time in the Resource pool was the fix. The lesson that stuck: when an attack depends on a
server seeing requests in a specific order, concurrency will quietly break it unless you
throttle to a single connection.

**I reset more often than I needed to.** I logged in on every other request, one valid
login per guess. The lock trips on three straight failures, so there was room for two
guesses between resets, not one. It won't stretch past that: a third straight failure
trips the lock, and once the IP is locked it blocks everything, a valid login included,
so a reset has to land while the count is still under three. Two guesses per reset is the
ceiling. I ran one, which is safe but about twice the requests I needed.

---

## How you defend against it

- **Don't reset the lockout on a successful login.** This is the core flaw. A success
  from one account should not clear the failed-attempt count that's protecting a
  different account. Count failures per target account and clear them only when that
  account logs in successfully, not when any login does.
- **Lock the account, not just the IP.** Here the counter was tied to the client, which
  also let the trick work by keeping one client looking "mostly successful." Tracking
  failures against the account being targeted closes that path.
- **Use backoff or a second factor instead of a flat counter.** Increasing delays after
  each failure, a CAPTCHA, or multi-factor authentication all raise the cost of
  guessing without a single on/off counter that one success can wipe.
- **Rate-limit per IP carefully.** If the limit is per IP, make sure the IP can't be
  forged (a trusted `X-Forwarded-For`, as in the
  [timing lab](username-enumeration-via-response-timing.md)), and that a success on one
  account can't reset it for all of them.

---

## A note from the design side

Neither rule here is wrong on its own. "Lock an account out after a few failed logins"
is good. "Clear the lockout once the user logs in successfully" sounds reasonable too,
it stops a legitimate user from staying locked out after they finally get it right. The
flaw lives in the seam between them: once a success can reset the counter and the counter
is shared across logins, an attacker with any valid account can hold it near zero and
guess forever.

I noted this exact pattern in the [timing lab](username-enumeration-via-response-timing.md)'s
defense notes, as a second way that lockout could fall. This is the lab that actually runs
it. It's the same shape as the business-logic bugs I keep coming back to: no single rule
is broken, the gap is in how two correct-looking rules behave once they sit next to each
other. After fifteen years designing the flows between steps, that seam is the part I
notice first.

It also reframed CAPTCHAs for me. As a designer I've always filed them under annoying
friction. But a CAPTCHA after a few failed logins is aimed at exactly this attack: it
drops a step automation can't clear into the middle of the loop, so a scripted run like
mine stalls. Annoying, sure, but your UX is a lot worse if the account gets taken over.
It's a fair trade, especially when you only trigger it on repeat failures, so a normal
user rarely sees one.

One smaller UX note, since the design eye doesn't switch off: in Burp Intruder, the payload
positions and the loaded wordlists live with the tab, not with the request. Move a request
to a fresh tab and the `§` markers and the lists don't come along, so you set them up
again from scratch. The configuration that makes it an attack isn't part of what you
copied. It would be nice if copying a request with payloads carried its full
setup, not just the request text.
