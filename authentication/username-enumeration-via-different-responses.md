# Username enumeration via different responses

**Solved:** December 21, 2026  

**Lab:** PortSwigger Web Security Academy, *Username enumeration via different responses* (Apprentice)  
**Category:** Authentication  
**Attack surface:** the login form (`POST /login`)  
**Goal:** find a valid username, brute-force that account's password, and reach its account page.  

> Authorized PortSwigger training lab. The lab instance URL, the username, and the
> password are randomized per session and expire, so none of it is a real secret.

---

## The flow, and where it breaks

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/username-enum-flow-dark.svg">
  <img alt="Login flow. A request with a username and password hits two checks in order. An invalid username returns a 200 with one response length; a valid username with a wrong password returns a 200 with a different length; a correct pair returns a 302 to the account page. The two failure responses differ, which is the leak." src="images/username-enum-flow-light.svg">
</picture>

A login form has to check two things: is this a real username, and does the password
match it. The problem here is that the form answers those two questions with two
different responses.

- Wrong username: the page comes back with "Invalid username".
- Right username, wrong password: the page comes back with "Incorrect password".

Those are two different answers, and I can see the difference without ever knowing a
real password. That is the leak. It lets me confirm a username on its own, before I
touch the password at all. Once I have a confirmed username, the correct password is
the one guess that returns a `302` redirect into the account instead of a `200` with
the login page again.

The reason this matters: guessing a username and a password together is the full
username list times the full password list. Confirming the username first drops it to
the username list plus the password list. I turned a multiplication into an addition.

---

## Step 1. Watch one login and find the tell

With Burp intercepting, I submitted the login once with a made-up username and
password. The request is a plain `POST /login` with `username` and `password` in the
body. I sent it to Repeater and looked at the response. Scrolling down, there was an
error in a `warning` class: **Invalid username**.

If the app tells me when the username is wrong, it is also telling me when the username
is right.

---

## Step 2. Enumerate the username

I sent the login request to Intruder and marked the `username` value as the one payload
position. Attack type **Sniper**, because I only want to vary one field at a time. I
pasted PortSwigger's candidate username list in as a simple list and started the attack.

I sorted the results by response **Length**. Almost every row was identical. One row
was a few bytes different, 3354 against 3352 for the rest. I opened that response and it
said **Incorrect password** instead of **Invalid username**. That is the valid account:
the app stopped complaining about the username and started complaining about the
password.

---

## Step 3. Brute-force the password

New Sniper attack. This time I set the `username` to the account I just confirmed and
marked the `password` value as the payload position, with the candidate password list.

![Intruder results for the password attack. The matching password returns a 302 with a short response length; every other guess returns a 200 at length 3354. The password value is redacted.](images/username-enum-intruder.png)

Sorting by length again, one row stood out hard: a much shorter response, status **302
Found**, while every wrong guess was a **200** at length 3354. The 302 redirects to
`/my-account`, which only happens once you are actually logged in. That row's payload
was the password.

---

## Step 4. Log in

I entered the username and password in the real login form and landed on the account
page. Lab solved.

![The solved lab. The My Account page is open for the enumerated user and the lab banner reads "Congratulations, you solved the lab!"](images/username-enum-solved.png)

---

## Mistakes I actually made

**Learning the Intruder attack types.** I first set the password attack up as Cluster
bomb, then saw it expects more than one payload position. Cluster bomb runs every
payload in one set against every payload in another, which is for hitting two fields at
once. I only had one position here, the password, so Sniper is the right mode. Quick
switch, and a good reminder of what each attack type is actually for.

---

## How you defend against it

The fix is to stop answering the two questions differently.

- **One generic error for both cases.** "Invalid username or password" for a wrong
  username and for a wrong password, so there is nothing to sort on. Same message, same
  status code, same response length.
- **Watch the side channels too.** Response time and status code can leak the same thing
  a message does. If a valid username takes longer because the app went on to check the
  password hash, that timing difference is its own oracle. The failure paths should look
  the same from the outside.
- **Rate limiting and lockout.** None of this works at scale if the server slows down,
  blocks, or locks the account after a handful of failed attempts. This lab has no limit,
  so Intruder runs free. Real logins should not.
- **The same rule covers registration and password reset.** Anywhere the app says
  "that username is taken" or "no account with that email", it is leaking the same list.

---

## A note from the design side

There's a real design tension buried in this one. Two specific error messages,
"Invalid username" and "Incorrect password," are good UX. They tell the user exactly
what to fix instead of leaving them stuck on a vague "login failed," and I've shipped
that pattern plenty of times for that reason. But those two precise messages are also
what let me confirm which usernames are real. The app answers "does this account
exist" out loud.

The security fix is one deliberately vaguer message for both cases, "invalid username
or password," which is slightly worse UX on purpose. A small bit of friction for the
honest user, traded for not handing an attacker a confirmed list of accounts.
