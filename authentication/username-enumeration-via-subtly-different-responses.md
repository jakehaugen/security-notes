# Username enumeration via subtly different responses

**Solved:** December 21, 2026  

**Lab:** PortSwigger Web Security Academy, *Username enumeration via subtly different responses* (Practitioner)  
**Category:** Authentication  
**Attack surface:** the login form (`POST /login`)  
**Goal:** find a valid username, brute-force that account's password, and reach its account page.  

> Authorized PortSwigger training lab. The lab instance URL, the username, and the
> password are randomized per session and expire, so none of it is a real secret.

---

## The flow, and where it breaks

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/subtly-different-flow-dark.svg">
  <img alt="Login flow. A request with a username and password hits two checks in order. Both failures return a 200 with the same length and the same timing, so there is nothing to sort on. The only difference is that a valid username with a wrong password returns the error message without a trailing period, while an invalid username returns it with the period. A correct pair returns a 302 to the account page." src="images/subtly-different-flow-light.svg">
</picture>

This is the harder sibling of the last Authentication lab,
[username enumeration via different responses](username-enumeration-via-different-responses.md).
Same idea: the login checks two things, is this a real username and does the
password match, and it leaks which check failed. The difference is that last time
the leak was obvious. The two failure messages were different words, and the
response lengths were different, so sorting by length handed me the valid username.

Here the two failure responses are the same status code, the same length, and the
same timing. The only thing that changes is one trailing period in the error
message.

---

## Step 1. Rule out the easy signals

My first move was to rule out timing. I sent one login to Repeater, saw a plain `200`
with "Invalid username or password" and a response time around 170ms, then loaded the
request into Intruder as a Sniper attack on the `username` position with the candidate
username list.

I sorted by response time and nothing stood out. The times came in tight clusters, a
handful of names within a few milliseconds of each other at the top and the same
bunching at the bottom. To check whether that meant anything I reran the attack. The
order shuffled, and my own baseline "test" row came back as one of the slowest. That
is noise, not a signal, so timing was out.

Status code was identical across every row. Length had no outlier either. On this lab
the usual columns told me nothing.

---

## Step 2. Read the response body

The lab title says "subtly different responses," so the difference had to be in the
content, not in any column Intruder was showing me. I started comparing the actual
HTML of a few responses against each other.

The thing that changes is the login error message. For almost every username the body
says:

```
Invalid username or password.
```

For the valid username it says:

```
Invalid username or password
```

No trailing period. One character, buried in the page body, identical in every other
respect.

---

## Step 3. Make Intruder surface it

Eyeballing full responses one at a time does not scale to a hundred rows. The clean
way to pull a single detail out of every response is **Grep - Extract**.

In the Intruder attack's Settings tab, under Grep - Extract, I added an item and
selected the "Invalid username or password" message in the sample response. Burp
captures that text for every row and adds it as its own column.

![Intruder results with a Grep - Extract column holding the login error message. Every row reads "Invalid username or password." with a trailing period except one, request 43 for the username "ag", which reads "Invalid username or password" with no period. That row is the valid username.](images/subtly-username-extract.png)

Then I sorted by that new column. All the identical "...password." rows stacked
together, and the single row whose message was missing the period dropped out of the
group. That row's payload was the valid username.

There are a couple of ways to get here with less work, worth knowing for next time.
**Grep - Match** on the full string with the period, "Invalid username or password.",
leaves the valid row as the only one unchecked, since it's the one response that does
not contain that exact text. And **Burp Comparer** is the dedicated tool for "these two
responses look identical but something changed": send a valid and an invalid response to
it and diff by bytes, and it highlights the single character that moved. The missing
period also makes that response exactly one byte shorter, so a precise sort by Length
would isolate it too. A one-byte gap is just very easy to miss by eye, which is what
makes this the harder version of the lab.

---

## Step 4. Brute-force the password

This half is the easy one. A wrong password returns a `200` with the login page; the
correct password returns a `302` redirect to `/my-account`. That is a plain
status-code difference, so sorting by Status code is enough.

New Sniper attack, username fixed to the account I just found, `password` marked as the
payload position, candidate password list loaded.

![Intruder results for the password attack, sorted by status code. One row returns a 302 and sits at the top; every other guess returns a 200. The winning password in the Payload column is redacted.](images/subtly-password-302.png)

Sorted by Status code, exactly one row is a `302`, and its response is a redirect to
`/my-account?id=ag`. That row's payload is the password.

---

## Step 5. Log in

I entered the username and password in the real login form and landed on the account
page. Lab solved.

![The solved lab. The My Account page is open for the enumerated user and the lab banner reads "Congratulations, you solved the lab!"](images/subtly-solved.png)

---

## Mistakes I actually made

**I read the timing noise as a result.** When I first sorted by response time I saw a
few rows a little slower than the rest and started to treat them as candidates. They
were just the top of a noisy spread. Rerunning the attack and watching the order
shuffle is what told me there was no timing signal. A timing oracle, when it is real,
survives a rerun. This one did not.

**I had to learn Grep Extract on the fly, and found the faster paths only after.** I
didn't know how to pull one line out of a hundred responses, so working out Grep
Extract was part of solving this lab. It got me there. Afterward I learned the lighter
routes for spotting a one-character difference, the Grep Match, Comparer, and
precise-Length-sort options noted in Step 3. Those are the ones to reach for first next
time.

---

## How you defend against it

The fix is the same as the easier lab, it just has to be more careful.

- **One identical failure response for both cases.** Same message, same status, same
  length, down to the punctuation. The missing period here was almost certainly a copy
  of the message with a typo in one of the two code paths, and that was enough to leak
  the username. The two failure paths have to be byte-for-byte the same.
- **Watch the side channels.** Status code, response length, and response time can each
  leak which check failed even when the message is identical. If a valid username takes
  longer because the app went on to check the password hash, that timing gap is its own
  oracle. The failure paths should look the same from the outside on every axis.
- **Rate limiting and lockout.** None of this scales if the server throttles, blocks, or
  locks the account after a few failed attempts. This lab has no limit, so Intruder runs
  free. Real logins should not.
- **The same rule covers registration and password reset.** Anywhere the app says "that
  username is taken" or "no account with that email," it is leaking the same list.

---

## A note from the design side

This one is a quieter design lesson than its sibling. Here the two error messages were
meant to be identical, and almost were. A single trailing period, left on one of the
two code paths, was enough to leak the valid username. Microcopy is a design
responsibility, and "make both errors say the same thing" has to mean byte-for-byte the
same, down to punctuation.

The moment that same message gets written or rendered in two separate places, the two
copies can drift, and a one-character drift is a working oracle. The safer pattern is
one shared string for the failure, rendered from a single source, so there is no second
copy to fall out of sync.
