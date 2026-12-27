# 2FA broken logic

**Solved:** December 27, 2026  

**Lab:** PortSwigger Web Security Academy, *2FA broken logic* (Practitioner)  
**Category:** Authentication  
**Attack surface:** the two-step login (`POST /login` → `GET /login2` → `POST /login2`)  
**Goal:** access another user's account by defeating their 2FA, without their code.  

> Authorized PortSwigger training lab. The lab instance URL, the session cookies
> and the 2FA code are randomized per session and expire, so none of it is a real
> secret.

---

## What's actually going on here

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/2fa-logic-flow-dark.svg">
  <img alt="Two columns. The intended flow: log in as yourself, the server reads the verify cookie set to your own username, generates a code for you and emails it, you submit the code and reach your account. The attack: log in as yourself to get a valid session, then send a GET /login2 with the verify cookie changed to carlos, which makes the server generate and store a code for carlos, then brute-force the 4-digit code on POST /login2 with verify still set to carlos, land the 302, and use carlos's session to load his account." src="images/2fa-logic-flow-light.svg">
</picture>

The login is two steps. You post a username and password to `/login`, and if they're
right the server logs you in and sends you to `/login2`, which asks for a 4-digit code
emailed to the account. Post the right code and you reach `/my-account`.

The request that checks the code carries a `verify` cookie, set to your username. That
cookie is what tells the server whose code to check and whose account you end up in. It's
client-controlled, so I can change it to `carlos`.

That alone isn't enough, because I'll never see carlos's emailed code. Two things make it
work. First, the code is only 4 digits, so I can brute-force it. Second, and this is the
part I missed for a while, carlos has no code sitting on the server until a login flow for
carlos actually reaches the 2FA step. Requesting `GET /login2` with `verify=carlos` is what
makes the server generate and store a code for him. Once it exists, I sweep all 10,000
values against it.

---

## Step 1. Walk my own login and find the lever

I logged in as `wiener:peter` with Burp intercepting and read the flow request by request.

- `POST /login` returned a `302` to `/login2` and set a fresh session cookie. I'm logged in
  after step one.
- The browser then made a `GET /login2` to load the code page, and a "Your security code
  is ..." email arrived in the lab's email client.
- Submitting the code posted `POST /login2` with `mfa-code=...`, carrying a
  `Cookie: verify=wiener; session=...`, and returned a `302` to `/my-account?id=wiener`.

The `verify=wiener` cookie is the tell. The server uses it to decide whose code is being
entered and whose account you land in, and it's sitting in a cookie I control. If I set it
to `carlos`, every one of these requests is aimed at carlos's account instead of mine.

---

## Step 2. Generate carlos's code

A quick wrong turn first (full detail in Mistakes): I set `verify=carlos` and went straight
to brute-forcing the code, and every single guess came back "incorrect." The reason is that
carlos had no code to match against yet. The code isn't permanently sitting there, it gets
created when a login flow for carlos reaches the 2FA step.

So I primed it. In Repeater I took a `GET /login2`, kept my valid session cookie, and
changed `verify=wiener` to `verify=carlos`:

```
GET /login2 HTTP/2
Host: <lab>
Cookie: verify=carlos; session=<my valid session>
```

Nothing visibly changed on my end, I just got the 200 code page back. But server-side,
that request made the app generate and store a fresh 2FA code for carlos (and "email" it to
carlos, who I never see). Now there's a real target to brute-force.

---

## Step 3. Brute-force the code

I sent the `POST /login2` to Burp Intruder, set `verify=carlos`, used the same session
cookie as the GET above so the primed code and the attack line up, and put a single payload
position on `mfa-code`.

Payload type **Numbers**, sequential, `0000` to `9999`, with **min integer digits 4** so
the leading zeros stick (otherwise `5` sends as `5`, not `0005`, and never matches a real
4-digit code).

I started the attack and sorted the results by status code. Every wrong guess is a `200`
that re-renders the "Incorrect security code" page. The one correct guess is a lone `302`
to `/my-account?id=carlos`, and its response sets a fresh session cookie, carlos's
authenticated session.

![Burp Intruder results sorted by status. One request stands out with a 302 among a wall of 200s. Its response is a 302 to /my-account?id=carlos with a Set-Cookie for a new session.](images/2fa-logic-intruder-302.png)

---

## Step 4. Use carlos's session

The winning `302` handed back carlos's logged-in session cookie. I copied that value, set it
as my `session` cookie in the browser, and loaded `/my-account`. It served carlos's account,
no code ever entered in the browser.

(The same thing works by intercepting the browser's own `POST /login2` and swapping in
`verify=carlos` plus the correct code, if editing the cookie by hand is fiddly.)

![The solved lab. My Account shows "Your username is: carlos" and his email address, with the "Congratulations, you solved the lab!" banner.](images/2fa-logic-solved.png)

---

## Mistakes I actually made

**I brute-forced before the target existed.** My first instinct after changing `verify` to
carlos was to jump straight to Intruder and sweep the code. All 10,000 came back "incorrect
security code." I assumed that meant the answer wasn't in the range, which is impossible for
a 4-digit code, so something else was wrong. The thing I'd skipped: carlos had no pending
code. It only gets generated when a login flow for carlos reaches the 2FA step, which is the
`GET /login2` with `verify=carlos`. Without priming it first, I was checking my guesses
against an empty slot. The lesson is to make sure the thing you're attacking actually exists
before you attack it, and when a brute-force returns all-identical, question whether the
target is even there.

---

## How you defend against it

- **Bind the 2FA code to the session, not to a client-controlled field.** The code check
  should be tied to the account that actually authenticated in step one. Letting a `verify`
  cookie re-point the check at a different user is the whole break.
- **Don't let an unauthenticated request generate a victim's code on demand.** Requesting
  `GET /login2` as a `verify=carlos` stranger shouldn't mint a code for carlos. Generating
  2FA material should require being that user, mid-login.
- **Rate-limit and lock the 2FA step.** A 4-digit code with 10,000 possibilities falls in
  seconds to an unthrottled attack. Limit attempts per account and per session, and lock
  after a small number of failures.
