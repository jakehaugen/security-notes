# Brute-forcing a stay-logged-in cookie

**Solved:** December 27, 2026  
**Lab:** PortSwigger Web Security Academy, *Brute-forcing a stay-logged-in cookie* (Practitioner)  
**Category:** Authentication  
**Attack surface:** the "stay logged in" cookie on `GET /my-account`  
**Goal:** log in as `carlos` using a brute-force attack on his persistent cookie.  

> Authorized PortSwigger training lab. The lab instance URL, the session cookies
> and the cookie values below are randomized per session and expire, so none of it
> is a real secret. `wiener:peter` are the credentials the lab hands me.

---

## What's actually going on here

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/stay-logged-in-flow-dark.svg">
  <img alt="Two columns. How the cookie is built: log in as wiener:peter with stay-logged-in checked, the server takes md5 of the password, joins it to the username as wiener:hash, base64-encodes that into the stay-logged-in cookie, and trusts that cookie on every later visit. Forge it for carlos: take each of the 100 candidate passwords, build carlos:md5(guess), base64-encode it, send each as the stay-logged-in cookie, and the one request that returns 200 instead of a 302 to login is the correct password, which logs me in as carlos." src="images/stay-logged-in-flow-light.svg">
</picture>

When I log in with "stay logged in" checked, the server hands me a second cookie,
`stay-logged-in`, alongside the normal session cookie. The session cookie changes every
time I log in. The `stay-logged-in` cookie does not, which was the first thing that caught
my eye: it's derived from something fixed about my account, not from the login event.

Decoding it shows why. The value is base64, and it decodes to `wiener:51dc30dd...`, which
is my username, a colon, and a 32-character hex string. That hex string is an MD5 hash of
my password. So the cookie is `base64( username : md5(password) )`, and nothing else. There's
no random token and no signature. The server trusts whoever presents a cookie that decodes
to a valid `username:md5(password)` pair.

That's forgeable, but only if I know the password, because the hash is tied to it. I don't
know carlos's password. What I do have is the lab's list of 100 candidate passwords. For each
one I can build `carlos:md5(password)`, base64 it, and send it as the `stay-logged-in` cookie.
The guess that matches carlos's real password produces the exact cookie the server would have
issued him, and it logs me in.

---

## Hashing vs encoding, so I remember the difference

This lab only works once you see that the two transformations in the cookie are doing
completely different jobs.

**Encoding (Base64 here) is reversible and keeps no secret.** It just repackages bytes into a
safe alphabet so they survive inside a cookie or URL. Anyone can decode it back, which is
exactly what I did in the Decoder. Base64 is not security. If you see a long opaque-looking
string, try decoding it first; half the time it's just encoded, not protected.

**Hashing (MD5 here) is one-way.** It turns any input into a fixed-length fingerprint, and you
cannot run it backwards to recover the input. `md5("peter")` is always
`51dc30ddc473d43a6011e9ebba6ca770`, but there's no function that turns that hash back into
`peter`. What you *can* do is guess an input, hash it, and compare: if your hash matches, you
found the input. That's why a password list matters here. I'm not reversing carlos's hash, I'm
hashing candidate passwords until one produces a cookie the server accepts.

Two side notes worth keeping:

- **MD5 is broken for passwords.** It's fast and unsalted here, so hashing a 100-word list
  takes no time. Real systems use slow, salted hashes (bcrypt, scrypt, argon2) specifically to
  make this kind of guessing expensive. (That slowness is the same property I ran into in the
  response-timing lab.)
- **Order matters.** The cookie is built hash-first-then-encode: `base64(user + ":" + md5(pw))`.
  To forge it I have to apply the same steps in the same order, which is what Intruder's payload
  processing lets me chain.

---

## Step 1. Decode my own cookie

I logged in as `wiener:peter` with "stay logged in" checked and looked at the `GET /my-account`
request in Burp. It carried two cookies: `session=...` and
`stay-logged-in=d2llbmVyOjUxZGMzMGRkYzQ3M2Q0M2E2MDExZTllYmJhNmNhNzcw`.

I logged out and back in a couple of times and compared. The `session` value changed every
time; the `stay-logged-in` value never did. A cookie that survives a fresh login is tied to the
account, not the session, so it was worth decoding.

I sent the value to Burp's **Decoder** and decoded it as Base64. Out came:

```
wiener:51dc30ddc473d43a6011e9ebba6ca770
```

Username, colon, 32 hex characters. The length and character set say MD5, and
`md5("peter")` confirms it: the second half is just a hash of my password.

---

## Step 2. Confirm the cookie is what's trusted

Before building an attack I wanted to be sure the cookie, not the session, was carrying the
identity. I took the `GET /my-account?id=wiener` request into Repeater and changed the `id` to
`carlos` while keeping my own cookies. It returned a `302` to `/login`, meaning not logged in
(I expected that: the `id` parameter alone doesn't authenticate me as carlos).

Swapping just the username inside the decoded cookie didn't work either, and that detour is in
[Mistakes](#mistakes-i-actually-made). The server validates both halves of the
`username:hash` pair, so I need the hash that matches carlos's real password.

---

## Step 3. Rebuild carlos's cookie for every candidate password

The clean way to do this is to let Intruder build the cookie, so I never touch the Decoder for
all 100 guesses.

1. Send the `GET /my-account?id=carlos` request to **Intruder**.
2. Clear the auto-added positions and wrap one payload marker around only the `stay-logged-in`
   cookie value (leave `session` alone).
3. On the **Payloads** tab, load the lab's password list as a simple list.
4. Under **Payload processing**, add three rules, in this order:
   - **Hash** → `MD5`
   - **Add prefix** → `carlos:`
   - **Encode** → `Base64-encode`

![Burp Intruder payload settings. The payload position wraps the stay-logged-in cookie value, the password list is loaded, and three payload-processing rules are set in order: Hash MD5, Add prefix carlos:, Base64-encode.](images/stay-logged-in-intruder-setup.png)

Each password now becomes `base64( "carlos:" + md5(password) )` before it's sent, which is the
exact format the server issues. I started the attack and sorted the results by **status code**.

Ninety-nine rows came back `302` (redirect to `/login`, not authenticated). One row came back
`200`, and its response was carlos's account page. That password is carlos's, and the cookie
Intruder built for it is a valid `stay-logged-in` cookie for his account.

![Burp Intruder results sorted by status code. Ninety-nine rows return 302, and a single row returns 200. Its response pane shows carlos's account page.](images/stay-logged-in-results.png)

---

## Step 4. Log in as carlos

I took the winning payload (the base64 value from the `200` row) and set it as my
`stay-logged-in` cookie in the browser, then loaded `/my-account`. It served carlos's account
and the lab was solved.

![Carlos's My Account page with the "Congratulations, you solved the lab!" banner.](images/stay-logged-in-solved.png)

---

## Mistakes I actually made

**I tried to swap only the username in the cookie.** My first move after decoding was to change
`wiener:51dc30dd...` to `carlos:51dc30dd...`, re-encode it, and send it. It returned a `302` to
`/login`. I was treating the first half as a name tag I could edit and ignoring what the second
half was. The hash is `md5(wiener's password)`, so handing the server "carlos" paired with
wiener's password hash is a mismatch, and it rejects it. That failure is what made me look
harder at the hash and realize I needed carlos's hash, which is where the password list finally
fit. Once I saw the cookie as `username:md5(password)` rather than `username:sometoken`, the
attack was obvious.

**I overthought whether I had to brute-force the login form.** For a while I assumed the plan
was to brute-force carlos's password against `POST /login` and then capture his cookie. That
would trip normal login defenses, and the cookie makes it unnecessary. The cookie already encodes
the password as a hash, so I can attack it offline-style: build candidates and test them against
`/my-account`, which isn't guarding against this.

---

## The forging recipe (reusable)

When a persistent/"remember me" cookie decodes to something derived from the password, the
forging chain is:

```
password guess  ->  md5(guess)  ->  "carlos:" + md5(guess)  ->  base64(...)  ->  stay-logged-in cookie
```

In Burp Intruder, that's three payload-processing rules in order (Hash MD5, Add prefix, Base64
encode) over the password list, sorted by status code.

---

## How you defend against it

- **Don't derive the persistent token from the password.** A "remember me" cookie should be a
  long random token stored server-side and looked up, not `username:hash(password)`. A random
  token can't be rebuilt from a guessed password.
- **Sign or encrypt the token.** If the cookie must carry data, give it an HMAC or encrypt it so
  the server can tell a forged value from one it issued. Base64 is not that; it's just encoding.
- **Use a slow, salted password hash.** bcrypt/scrypt/argon2 make building and testing a
  candidate list slow and per-user, instead of the instant unsalted MD5 here.
- **Rate-limit and expire persistent tokens**, and invalidate them on password change and logout,
  so a stolen or forged one has a short, revocable life.
