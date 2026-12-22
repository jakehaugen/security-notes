# Visible error-based SQL injection

**Lab:** PortSwigger Web Security Academy, *SQL injection: visible error-based injection* (Practitioner)  
**Database:** PostgreSQL  
**Injection point:** the `TrackingId` cookie  
**Goal:** leak the `administrator` password out of a verbose error message, then log in as them.  
**Solved:** December 18, 2026

> Authorized PortSwigger training lab. The lab instance is randomized per session
> and expires, so nothing here is a live secret. I'm keeping the recovered password
> masked anyway, and the password is blacked out in the screenshot too.

---

## What's actually going on here

Same shop, same `TrackingId` cookie that gets dropped straight into a SQL lookup:

```sql
SELECT * FROM tracking WHERE id = 'your-cookie-value'
```

The twist is the error handling. When my input breaks the query, the app hands back
the full database error, including the SQL it tried to run. A verbose error like that
turns an otherwise blind injection into a visible one: force the database to put
*data* into an error message and I can read it straight off the page, no
character-by-character extraction needed.

The way in is a deliberate type error. Ask the database to convert a string (like a
password) into an integer and it refuses, quoting the value back at me:

```
ERROR: invalid input syntax for type integer: "the-actual-string"
```

So the whole attack is: make the password the thing it tries and fails to convert.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/visible-error-leak-flow-dark.svg">
  <img alt="The leak. Casting the password to an integer forces a conversion that fails, and PostgreSQL quotes the value it choked on right back in the error message, so the password reads straight off the page with no character-by-character guessing." src="images/visible-error-leak-flow-light.svg">
</picture>

---

## Step 1. Confirm the injection and read the error

Append a single quote to the cookie value and send it:

```
TrackingId=xyz'
```

Back comes a verbose error about an unterminated string literal, echoing the query.
That confirms two things: my input lands inside a single-quoted string in the `WHERE`
clause, and the app leaks its errors. Both are what I need.

## Step 2. Get back to a valid query

To do anything useful I first need the query to parse again. I close my string with
`'` and comment out the rest of the original query (including the app's leftover
closing quote) with `--`:

```
TrackingId=xyz'--
```

That returns a clean `200` with no error, which proves the breakout and the comment
both work. This is my known-good baseline. Everything from here is adding a payload
between the quote and the comment.

> PostgreSQL note: `--` needs to be followed by a space (or end-of-value) to be read
> as a comment.

## Step 3. Build the cast-to-int payload

Now the actual technique. `CAST(something AS int)` forces a conversion, and casting a
text password to an integer fails loudly with the value attached. The payload:

```
' AND 1=CAST((SELECT password FROM users LIMIT 1) AS int)--
```

The `1=` in front matters. `AND` joins true/false conditions, and a bare `CAST(...)`
returns a number, not a yes/no, so `' AND CAST(...)` on its own would be rejected with
"argument of AND must be type boolean, not type integer." Wrapping it as `1=CAST(...)`
asks "is 1 equal to this number," which is a valid thing to `AND`. The comparison
never finishes, because the `CAST` blows up first trying to turn the password string
into an int. That explosion is the whole point.

(I didn't trip over the boolean error as its own step. My payloads kept getting
truncated by the length limit first, see step 4, so I never got that far. I put the
`1=` in from the start once I understood why `AND` needs it.)

## Step 4. Make it fit the character limit

Here's the catch that cost me the most time. This lab caps the length of the tracking
cookie (around 60 characters). If the payload is too long, it gets silently truncated
before it reaches the database, and you get a confusing syntax error instead of your
result. My payload plus the original tracking ID was well over the limit.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/visible-error-flow-dark.svg">
  <img alt="Fitting the payload. The tracking cookie is cut at about 60 characters, so naming the administrator directly does not fit. Instead I drop the original tracking id and target the first row with LIMIT 1, leaking the username to confirm it is the admin and then the password." src="images/visible-error-flow-light.svg">
</picture>

**How I spotted it was a length cap (nobody tells you).** The verbose error echoes the
query it tried to run, so I could see how much of my input survived. The giveaway was
behavioral, not arithmetic:

- The echo kept dying at the *same place* no matter what I changed at the end of my
  payload.
- But when I changed its *length*, by deleting the tracking ID from the front, the
  break point moved and more of my payload got through.

A failure pinned to length rather than content is the fingerprint of a character cap,
not a typo. The exact number I only worked out afterward: the error names a position,
the query's fixed prefix (`SELECT * FROM tracking WHERE id = '`) is 35 characters, and
subtracting that leaves roughly 60 characters of cookie value getting through.

Two moves get it under budget:

- **Drop the original tracking ID.** It plays no role in the attack, I only need the
  breakout quote. Deleting it frees up its characters.
- **Keep the selector short.** `LIMIT 1` instead of a long
  `WHERE username='administrator'` clause.

Final payload, as the entire cookie value:

```
TrackingId=' AND 1=CAST((SELECT password FROM users LIMIT 1) AS int)--
```

I also tried the "proper" targeted version,
`' AND 1=CAST((SELECT password FROM users WHERE username='administrator') AS int)--`,
to see if I could name the admin directly. At ~80 characters it blows the budget: it
truncated mid-word at `...username='adm` and returned "syntax error at end of input,
Position: 97" (the `CAST` left hanging with no closing parens). Proof that the
targeted statement simply can't be used here, which is what forced the short selector.

## Step 5. Leak the username first, then the password

Here's a subtlety worth getting right. `LIMIT 1` with no `ORDER BY` returns whatever
row the database hands back first, not the administrator specifically. So before I
trust it, I leak the *username* of that first row to see who I'm dealing with:

```
' AND 1=CAST((SELECT username FROM users LIMIT 1) AS int)--
```

```
ERROR: invalid input syntax for type integer: "administrator"
```

That confirms the administrator is the first row. Now I can swap `username` for
`password` on the same row and know whose password I'm getting:

```
' AND 1=CAST((SELECT password FROM users LIMIT 1) AS int)--
```

```
ERROR: invalid input syntax for type integer: "<the admin password>"
```

The password (mine started `egdt` and ended `73d1`) drops straight out of the error.
Logging in as `administrator` with it solves the lab. The login succeeding is the
final confirmation that the leaked value really was the admin's.

(If the username leak had come back as someone else, that's my signal to steer the
query, `OFFSET` to pick a different row, or `WHERE username='administrator'` if it fit
the character budget, which here it doesn't.)

![The username leak: casting `SELECT username FROM users LIMIT 1` to int makes the error echo back "administrator", confirming the first row is the admin.](images/visible-error-username-leak.png)

![The password leak on the same row: the int-conversion error carries the administrator's password. Password redacted.](images/visible-error-password-leak.png)

![Logged in as administrator; the banner reads "Congratulations, you solved the lab!"](images/visible-error-solved.png)

---

## Mistakes I actually made

**1. One bug was hiding another.** My first real payload failed with "unterminated
string literal," which screams *quoting problem*. So I chased quoting and comments
for a while. It was actually the length cap truncating my payload before the comment
ever arrived. And underneath *that*, once the length was fixed, sat a second, totally
separate bug (the boolean one below). Two independent problems stacked, and the first
one's error message pointed at the wrong thing entirely.

**2. The tell that it was length, not syntax.** What finally gave it away: after I
retyped the payload cleanly, it still broke at the *exact same character position*
every time, no matter what I changed further down the string. A failure that's pinned
to a fixed offset regardless of what comes after it is the signature of a length
cutoff, not a typo. Counting to that offset showed it dying right around 60
characters. That's a debugging move I want to keep: when the break point won't move,
suspect truncation.

**3. `AND` wants a boolean, not a number.** A bare `AND CAST(... AS int)` is invalid
because `AND` needs a true/false operand, and a cast-to-int is a number. I think of
it as two gates: first the query has to *parse* (syntax), then each piece has to make
*sense* (types). My early attempts never cleared the syntax gate, so I never saw the
type error waiting behind it. `1=CAST(...)` clears the second gate. The cast still
fails on purpose, which is what leaks the data.

**4. I kept the tracking ID in the way.** Even with the short payload, leaving the
original 16-character tracking ID in front of my quote pushed me back over the limit
and it truncated again. The ID contributes nothing to the attack, so it just had to
go.

---

## Reusable error-based (PostgreSQL) payload block

```sql
-- 1. Probe for the verbose error
xyz'

-- 2. Valid baseline: break out and comment the rest
xyz'--

-- 3. Leak the first row's username (confirm who you're targeting)
' AND 1=CAST((SELECT username FROM users LIMIT 1) AS int)--

-- 4. Leak that same row's password
' AND 1=CAST((SELECT password FROM users LIMIT 1) AS int)--
```

- **The core trick** is casting text to a numeric type so the value lands in the
  error. Other databases spell `CAST` and their comments differently, but the idea
  carries over wherever errors are verbose.
- **Wrap it in a comparison.** `1=CAST(...)` rather than a bare `CAST(...)`, because
  `AND` needs a true/false expression, not a number.
- **Mind the length.** If a query looks truncated and breaks at a fixed offset, the
  input field is capping you. Drop any value you don't need (like the original
  tracking ID) and keep the selector short (`LIMIT 1` beats a long `WHERE`).

---

## How you defend against it

- **Parameterized queries (prepared statements).** The real fix. Data and query text
  travel separately, so the cookie is only ever a value to look up, never SQL to run.
  No injection point.
- **Don't leak verbose errors.** This lab is exploitable *this way* only because the
  database error, with the data in it, comes straight back to the client. Returning a
  generic error page removes this particular channel. It's a layer, not a fix, the
  underlying injection is still there.
- **Least privilege.** The app's database account shouldn't be able to read the
  `users` table at all. A successful injection then steals less.
- **Defense in depth.** WAFs and input validation slow down obvious payloads and
  noisy tools, but they're evadable and the real bug remains. Mitigation, not
  remediation.

The thing that stuck with me on this one: a sloppy error message is its own
vulnerability. The injection is the way in, but it was the verbose error that handed
me the data for free.
