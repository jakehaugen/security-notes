# Broken brute-force protection, multiple credentials per request

**Solved:** December 25, 2026  

**Lab:** PortSwigger Web Security Academy, *Broken brute-force protection, multiple credentials per request* (Expert)  
**Category:** Authentication  
**Attack surface:** the login endpoint (`POST /login`)  
**Goal:** brute-force the victim's password, then reach their account page.

> Authorized PortSwigger training lab. The lab instance URL, the session cookies,
> and the password are randomized per session and expire, so none of it is a real
> secret.

---

## The flow, and where it breaks

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/multi-cred-flow-dark.svg">
  <img alt="Two columns comparing attacks on a login that locks the IP after three failed login requests in a row. On the left, guessing one password per request: three failures in a row lock the IP and guessing stalls for a minute. On the right, sending the entire candidate list as a JSON array in a single request: the lockout counts that as one request so it never trips, the server tests every password in the array, and the one that matches returns a 302 for carlos." src="images/multi-cred-flow-light.svg">
</picture>

The lab before this one, [IP block](broken-brute-force-protection-ip-block.md), had a
lockout that reset on any successful login, so you wove a valid login between the guesses.
This one is a different flaw in the same family. The protection still locks you out after
a few failed logins, but it counts the wrong thing. It counts **requests**, not the
credentials inside them. And the login endpoint takes JSON, which lets one request carry
more than one password.

So instead of guessing one password per request and tripping the lockout, I send the
entire candidate list in a single request. The lockout sees one request and stays happy.
The server, meanwhile, tests every password in the list and logs me in if any of them is
right.

---

## Step 1. Confirm the lockout

I started the way the last lab taught me, by failing logins on purpose to see what the
form does. A few wrong passwords for `carlos` and the response switched to:

```
You have made too many incorrect login attempts. Please try again in 1 minute(s).
```

So there is a lockout after a few failed attempts. My first instinct was to reach for the
previous lab's trick, which went nowhere and sent me back to the lab title (see
[Mistakes](#mistakes-i-actually-made)).

---

## Step 2. Notice the request shape

The login isn't a normal form post. In Repeater the body is JSON:

```json
{
  "username": "test",
  "password": "test"
}
```

That JSON body is the detail the lab turns on. "Multiple credentials per request" plus a JSON
body points at the `password` value. A form field is a single string. A JSON value can be
an array. If the server accepts an array and checks each entry, I can test the entire
wordlist in one request, and the lockout, which counts requests, only ever sees one.

---

## Step 3. Build the array

I took the candidate password list and turned it into a JSON array in my editor with a
regex find-and-replace: find `^(.+)$`, replace with `"$1",`, which wraps each password in
quotes and adds a comma. Then I wrapped the block in `[ ]` and dropped the trailing comma
after the last entry, which strict JSON rejects. The result:

```json
{
  "username": "carlos",
  "password": [
    "123456",
    "password",
    "12345678",
    ... all 100 candidates ...
    "moscow"
  ]
}
```

One `username`, one `password` key, and the value is the full wordlist.

![The login request in Burp Repeater. The JSON body sets username to carlos and the password field to an array containing the full candidate password list.](images/multi-cred-request.png)

---

## Step 4. Send it once

I sent the request a single time. The response was a `302` redirecting to
`/my-account?id=carlos`, with a fresh session cookie set for carlos. One request, a
hundred passwords, and the lockout never counted past one.

![The 302 response. The status is 302 Found, the Location header is /my-account?id=carlos, and a Set-Cookie header mints a new session for carlos.](images/multi-cred-302.png)

The server tested every password in the array and logged in with the one that matched. I
never had to see which one it was, and the response doesn't tell me, which is fine. The
goal is carlos's account, not his password.

---

## Step 5. Land on carlos's account

The `302` proved carlos was logged in, but the lab doesn't flip to solved until his
account page is actually loaded on that session. Repeater's "Follow redirection" button
looks like the move here, but it loads the page on the wrong session (see
[Mistakes](#mistakes-i-actually-made)).

What works is to make the account request carry carlos's new cookie by hand. I copied the
`session` value from the `302`'s `Set-Cookie`, and sent a plain request for his account
page with that cookie:

```
GET /my-account?id=carlos HTTP/2
Host: <lab-id>.web-security-academy.net
Cookie: session=<carlos session from the 302>
```

That returned a `200` with carlos's account page, and the lab flipped to solved.

![The solved lab banner reading "Congratulations, you solved the lab!" for Broken brute-force protection, multiple credentials per request.](images/multi-cred-solved.png)

---

## Mistakes I actually made

**I reached for the last lab's solution.** I came in off the timing lab, where an
`X-Forwarded-For` header beat a per-IP rate limit, so I spoofed it here and kept failing
logins, expecting the lockout to clear. It didn't. The useful part was what that told me:
the attack that fit the last lab doesn't fit this one, and the lab title was pointing at
the request shape all along, not the IP. I'd skipped reading it closely because the
first few labs had trained me to assume "lockout" meant "per-IP counter."

**A trailing comma broke the request.** After building the array I left a comma after the
last entry. Strict JSON rejects that, so the first send failed to parse. Deleting the one
comma before the closing bracket fixed it.

**"Follow redirection" loaded the wrong session.** Once the array login returned the `302`,
I clicked Repeater's "Follow redirection" to get to carlos's account page, and it came back
unsolved. Repeater follows the redirect on the session already in the request, mine, not the
new carlos session the `302` had just set. Sending the account request by hand with carlos's
cookie from the `Set-Cookie` is what actually loaded his page.

---

## How you defend against it

- **Count credentials, not requests.** The lockout here capped requests and never looked
  inside them. Rate-limiting should count each password tried, so a request carrying a
  hundred of them counts as a hundred attempts, not one.
- **Reject multiple credentials in a login request.** The endpoint accepted an array where
  it should only ever get one username and one password. Validate the shape of the input
  and refuse anything that isn't a single credential pair.
- **Lock the account, not just the attempt rate.** Tracking failed attempts against the
  targeted account, with backoff or a second factor after a few, raises the cost of
  guessing no matter how the requests are packaged.

