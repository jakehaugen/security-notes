# Username enumeration via response timing

**Solved:** December 21, 2026  

**Lab:** PortSwigger Web Security Academy, *Username enumeration via response timing* (Practitioner)  
**Category:** Authentication  
**Attack surface:** the login form (`POST /login`)  
**Goal:** find a valid username, brute-force that account's password, and reach its account page.  

> Authorized PortSwigger training lab. The lab instance URL, the usernames, and the
> password are randomized per session and expire, so none of it is a real secret.

---

## The flow, and where it breaks

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/timing-flow-dark.svg">
  <img alt="Login flow. The server first checks whether the username is valid. An invalid username returns a fast 200 with no password hashing. A valid username goes on to run the slow password hash, so it returns a slower 200 for a wrong password or a 302 for the right one. The timing gap between the fast and slow 200s is the username oracle. Wrapping all of it, the rate limit is per-IP, so a fresh X-Forwarded-For on every request keeps the lockout from tripping." src="images/timing-flow-light.svg">
</picture>

This is the third enumeration lab in a row, after
[different responses](username-enumeration-via-different-responses.md) and
[subtly different responses](username-enumeration-via-subtly-different-responses.md).
The first two leaked the valid username in the response content: different words, a
different length, a missing period. This one gives you nothing to read. Every failed
login returns the same `200`, the same length, the same message. The only thing that
changes is how long the response takes.

On top of that, the server blocks brute-forcing with a rate limit. So there are two
problems stacked: get past the lockout, then read a timing signal instead of a
message.

---

## Step 1. Hit the wall

I logged in once as `wiener:peter` to see a normal login, then started poking at the
login form to compare a valid username against invalid ones. After a handful of
attempts the form stopped answering and returned:

```
You have made too many incorrect login attempts. Please try again in 30 minute(s).
```

My first instinct was that the block was tied to the account or my session, so I
restarted the lab to get a clean slate. The message came back on the very first
request of the fresh instance. Restarting the lab gives you a new backend, but it
doesn't change your IP, and the block was counting by IP. That is what told me the
lockout was keyed on me as a client, not on the username I was trying.

---

## Step 2. Get past the lockout

If the server counts failed attempts per IP, the question is how it decides what my IP
is, and whether I control that.

Most big sites don't hand your request straight to the app server. It lands first on a
proxy or load balancer at the front, which opens its own connection to the app server
behind it and passes the request along. So the app server sees the connection coming
from the proxy, not from me, and my real IP is no longer on the connection itself.

To get it back, the proxy writes the real client IP into a header before forwarding:

```
Me (real IP) ---> Proxy ---> App server
                  adds: X-Forwarded-For: <my real IP>
```

The app then reads `X-Forwarded-For` to recover who the real client is. The weakness is
that it trusts that header blindly. If I send `X-Forwarded-For` myself, the app believes
it, so I can forge a new client IP on every request.

My browser wasn't sending that header, so I added it in Repeater:

```
X-Forwarded-For: 1.1.1.1
```

![A login request in Burp Repeater with an X-Forwarded-For header added. The response is a plain "Invalid username or password" with no lockout message, confirming the header resets which client the server thinks the request is from.](images/timing-xff-bypass.png)

The lockout message was gone and I was back to a normal `200`. From the server's point
of view this was a brand new client. So if I change `X-Forwarded-For` on every request,
each one looks like a different IP and the per-IP counter never climbs toward the
limit.

---

## Step 3. Enumerate the username by timing

Now the enumeration. The signal here is response time. When the username is invalid,
the server gives up early and answers fast. When the username is valid, it goes on to
check the password, which means running it through a password-hashing function. That
hashing is deliberately slow, so a valid username takes measurably longer to come
back, even when the password is wrong.

I set this up in Intruder as a **Pitchfork** attack, which walks two payload lists in
lockstep (first with first, second with second) instead of trying every combination:

- Position 1: the last octet of `X-Forwarded-For`, payload type Numbers, so each
  request goes out as a different IP and never trips the lockout.
- Position 2: the `username` field, loaded with the candidate username list.

I ran it and sorted by the Response received column.

![Intruder results sorted by response time. Two usernames sit at the top with the longest response times: my own "wiener" and one other candidate, both noticeably slower than the pack below them.](images/timing-results.png)

My own `wiener` row floated near the top, which was the confirmation I wanted, a known
valid account landing in the slow group. Sitting right up there with it was one other
username from the list. That was the valid account to go after.

One honest note on my run: the gap was real but thin. My two slow rows were only a few
milliseconds ahead of the pack, because I left the password short. The clean way to do
this is to set the password to a long string, around 100 characters. A long password
does nothing for invalid usernames, since they never reach the hash, but it drags out
every valid one, because now the slow hash is chewing through 100 characters. That
widens the gap from "a few noisy milliseconds" to an obvious outlier. I got my answer
without it, but the long password is how you make the timing oracle unmistakable, and
it's what I'd reach for first next time.

---

## Step 4. Brute-force the password

Same Pitchfork shape, retargeted:

- Username fixed to the account I just found.
- Position 1: the `X-Forwarded-For` last octet again, Numbers, to keep dodging the
  lockout.
- Position 2: the `password` field, loaded with the candidate password list.

This step doesn't need timing. A wrong password returns a `200` with the login page;
the correct one returns a `302` redirect to `/my-account`. So I sorted by Status code.

![Intruder results for the password attack, sorted by status code. One request returns a 302 while every other guess returns a 200. The winning password in the Payload column is redacted.](images/timing-password-302.png)

Exactly one row came back `302`, with `Location: /my-account?id=` and the username. Its
payload was the password.

---

## Step 5. Log in

I used the username and password in the real login form and landed on the account
page. Lab solved.

![The solved lab. The My Account page is open for the enumerated user and the lab banner reads "Congratulations, you solved the lab!"](images/timing-solved.png)

---

## Mistakes I actually made

**I assumed the lockout was tied to the account, so I restarted the lab.** When the
"too many attempts" message appeared I treated it like an account or session state and
spun up a fresh lab instance to clear it. The message came right back, because a
restart gives you a new server but the same IP, and the block was counting by IP.
Seeing it survive the restart is what pointed me at the IP as the thing being tracked.

**I ran the timing attack with a short password.** It worked, my two valid rows did
rise to the top, but only by a few milliseconds, close enough to the noise that I had
to lean on `wiener` as a known-good anchor to trust the result. The long-password trick
in Step 3 is the fix, and I skipped it the first time through.

---

## How you defend against it

- **Don't let response time leak which check passed.** If a valid username takes longer
  because the app went on to hash a password, that time difference is an oracle even
  when the message is identical. Options are to run the same work in both paths (hash a
  dummy password for unknown users too) or to normalize the response time so both
  cases take the same wall-clock time.
- **Rate limiting has to count the right thing.** This lockout counted per IP and then
  trusted `X-Forwarded-For` to decide the IP, which let me forge a new client on every
  request. Only trust that header if a proxy you control sets it, and strip or ignore
  it otherwise.
- **Watch how the limit resets.** A common variant counts *consecutive* failures and
  resets the counter on a successful login. That sounds reasonable on its own, but it
  means an attacker who owns one account can log into it every couple of guesses and
  keep the counter pinned near zero forever. The bug isn't in either rule, it's in how
  "lock after N failures" and "a success resets the count" behave once they sit next to
  each other. I didn't use this path here, I forged the IP instead, but it's a second
  way the same lockout can fall and worth knowing.
- **Same rule for registration and password reset.** Anywhere the app behaves
  differently for a known versus unknown username, by message, status, length, or
  time, it leaks the same list.

---

## A note from the design side

This last one is a real tension, not just a careless bug. Specific error messages are
good UX. If someone fat-fingers their username, "no account with that name" tells them
what to fix instead of leaving them stuck on a vague "login failed." A password reset
that says "no account with that email" feels helpful for the same reason. But that
helpful signal is the enumeration leak, here and in the
[error-message labs](username-enumeration-via-different-responses.md) before it.

The usual fix is a deliberately vaguer message, like "if an account exists, we've sent a
reset link," which is slightly worse UX on purpose. A small bit of user friction traded
for not handing an attacker a confirmed list of accounts. I spent fifteen years making
flows clearer, so it's funny to now be hunting for the spots where "clearer" quietly
leaked something.
