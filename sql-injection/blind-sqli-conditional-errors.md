# Blind SQL injection with conditional errors

**Lab:** PortSwigger Web Security Academy, *SQL injection: blind, conditional errors* (Practitioner)  
**Database:** Oracle  
**Injection point:** the `TrackingId` cookie  
**Goal:** log in as `administrator` by extracting their password one character at a time.  
**Solved:** December 18, 2026

> Authorized PortSwigger training lab. The lab instance is randomized per session
> and expires, so nothing here is a live secret. I'm keeping the recovered password
> mostly masked anyway.

---

## What's actually going on here

This is the same setup as the conditional-responses lab: a shop hands every
visitor a `TrackingId` cookie, and on each page load it looks that ID up in the
database, something like:

```sql
SELECT ... FROM tracking WHERE TrackingId = 'your-cookie-value'
```

The cookie value drops straight into the SQL string, so I can close the quote and
attach my own condition. Same injection, same spot.

What's different is the feedback. [Last lab](blind-sqli-conditional-responses.md) the page gave a visible tell ("Welcome
back" appeared or didn't); this one kills that channel on purpose. The brief says
the app "does not respond any differently based on whether the query returns any
rows," but also that "if the SQL query causes an error, then the application returns
a custom error message." So I manufacture the difference: make the database error
only when my condition is true, and "error vs. no error" becomes my yes/no answer.

The bigger lesson: blind SQLi is just hunting for *any* observable difference
between true and false. Last lab it was page content, here it's an HTTP error.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/conditional-errors-flow-dark.svg">
  <img alt="The error oracle. A CASE expression divides by zero only when my condition is true, so a true test crashes the query into an HTTP 500 and a false test returns a normal 200. The query result is never shown; error versus no error is the only yes/no signal." src="images/conditional-errors-flow-light.svg">
</picture>

---

## Step 1. Build an error I can switch on and off

The trick is a `CASE` expression, which is just an if/else inside SQL:

```
WHEN (condition) THEN (do this) ELSE (do that)
```

I want the "do this" branch to blow up and the "do that" branch to be harmless.
Divide-by-zero is the classic way to blow up. So the shape is:

```sql
CASE WHEN (my-condition) THEN 1/0 ELSE 'a' END
```

Condition true, it runs the divide-by-zero and errors. Condition false, it returns
the harmless `'a'` and nothing happens. I wrap it in a subquery and compare back to
`'a'` so it slots into the original query as a valid condition. Two Oracle quirks are
baked into the working version below, both of which cost me time (see gotchas): the
`SELECT` needs `FROM dual`, and the `1/0` has to be wrapped in `TO_CHAR()` so it's a
string like the `ELSE` branch. `xyz` is a stand-in for my real TrackingId value; I
kept the real value and added the payload after it.

```
TrackingId=xyz' AND (SELECT CASE WHEN (1=1) THEN TO_CHAR(1/0) ELSE 'a' END FROM dual)='a
```

To confirm the oracle works, I fire both polarities and watch the HTTP status:

```
... WHEN (1=1) ...   true  -> 500 Internal Server Error
... WHEN (1=2) ...   false -> 200 OK
```

The signal isn't a red banner. It's the **status line** (and the custom error page
in the body). `500` means true, `200` means false. Once that flips reliably, the
hard part is done. Everything after is swapping `1=1` for a real question.

![A true condition throws a 500 with the custom error page; a false condition returns a normal 200. That difference is the entire oracle.](images/conditional-errors-500.png)

---

## Step 2. Confirm the admin user exists

First real question: is there a user named `administrator`? I count the matching
rows and check if the count is 1.

```
TrackingId=xyz' AND (SELECT CASE WHEN ((SELECT COUNT(*) FROM users WHERE username = 'administrator') = 1) THEN TO_CHAR(1/0) ELSE 'a' END FROM dual)='a
```

`500` back, so the user exists. I sanity-checked it by swapping `'administrator'`
for `'notauser'`, which came back `200`. That negative control matters: it proves
the error is tracking *my condition*, not some unrelated breakage (more on that in
gotchas).

---

## Step 3. Find the password length

Same template, new question in the `WHEN`. I ask "is the password longer than N?"
and raise N until the error stops.

```
TrackingId=xyz' AND (SELECT CASE WHEN ((SELECT LENGTH(password) FROM users WHERE username = 'administrator') > N) THEN TO_CHAR(1/0) ELSE 'a' END FROM dual)='a
```

- `> 1` errors (true), `> 100` doesn't (false), so the length is somewhere between.
- The length equals the **highest N that still errors**. `> 19` gives `500` and
  `> 20` gives `200`, so the password is exactly **20** characters.

PortSwigger passwords are always 20, so I could start near there, but it's worth
doing the sweep to feel it.

---

## Step 4. Pull the password one character at a time

`SUBSTR` grabs a single character so I can compare it to a guess:

```
TrackingId=xyz' AND (SELECT CASE WHEN ((SELECT SUBSTR(password, 1, 1) FROM users WHERE username = 'administrator') = 'a') THEN TO_CHAR(1/0) ELSE 'a' END FROM dual)='a
```

`SUBSTR(password, 1, 1)` is "position 1, length 1," so the first character. If it
equals my guess, `500`. If not, `200`. Walk position 1 through 20, guess `a` to `z`
and `0` to `9` at each, and the password falls out. (Doing position 1 by hand, the
first character came back `3`.)

---

## Step 5. Automate it with Burp Intruder

20 positions times 36 characters is 720 requests. Not by hand. This is Intruder's
whole reason to exist.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/conditional-errors-extract-flow-dark.svg">
  <img alt="Turning the error oracle into the password. Each request asks SUBSTR(password,1,1)='a', one character at a time. Burp Intruder sweeps 20 positions against 36 guesses in a cluster-bomb attack, I sort by status so every 500 stands out as a hit, and the admin password comes out character by character: position from payload 1, letter from payload 2." src="images/conditional-errors-extract-flow-light.svg">
</picture>

1. Send the working request to **Intruder**.
2. **Clear §**, then mark **two** payload positions:
   ```
   SUBSTR(password, §1§, 1) ... = '§a§'
   ```
   - Position 1 is the character index.
   - Position 2 is the letter I'm guessing.
3. Attack type: **Cluster bomb** (tries every combination of the two positions).
4. **Payloads:**
   - Set 1 (index): payload type **Numbers**, `1` to `20`, step `1`. Must be
     numbers, since it feeds the `SUBSTR` offset.
   - Set 2 (letter): **Brute forcer** (or simple list), charset
     `abcdefghijklmnopqrstuvwxyz0123456789`, min and max length `1`.
5. Confirm the request count reads **720**, then start. Community edition throttles
   Intruder, so it crawls. Fine.

### Reading the results

Unlike the conditional-responses lab, here the signal is the **Status** column, not
Length. I sort by Status and every **500** is a hit. Payload 1 tells me the
position, Payload 2 tells me the character. There should be exactly one 500 per
position (20 total). I order them 1 through 20, string the characters together, and
that's the password.

![The Intruder results sorted by status: each 500 row is a hit, with its position in Payload 1 and the matched character in Payload 2.](images/conditional-errors-intruder.png)

**Result:** the full 20-character admin password drops straight out of the sorted
500s (mine started `ku26` and ended `8fz`). Logging in as `administrator` with it
solves the lab.

![Logged in as administrator: the lab banner flips to "Congratulations, you solved the lab!"](images/conditional-errors-solved.png)

---

## Mistakes I actually made

**1. The type mismatch that made everything error.** With `THEN 1/0 ELSE 'a'`,
*both* the true and false versions threw 500, which made no sense. Oracle makes every
`CASE` branch return the same type, so it tried to convert the string `'a'` into a
number to match `1/0`, failed (`ORA-01722: invalid number`), and errored no matter
what the condition was. Wrapping it as `TO_CHAR(1/0)` makes both branches strings.
The error was the type clash, not my logic.

**2. I flipped the wrong part of the CASE.** To compare true vs. false I was
changing the `THEN` value (`1/0` vs `1/1`), but my condition was `WHEN (1=2)`, which
is false, so the `THEN` branch never ran and nothing changed. The `THEN` is the
error trigger and stays `TO_CHAR(1/0)` permanently. The thing you flip is the
`WHEN` condition. That's the actual question.

**3. I broke the table instead of a value for my negative control.** Testing what a
"false" looks like, I changed the *table* name to `notauser` instead of the username
value. It errored for the wrong reason: no such table, so Oracle threw "table does
not exist." The habit it drilled in: **a 500 has two causes.** One is my intended
error (reaching `TO_CHAR(1/0)`), the signal. The other is an accidentally broken
query, noise. If both my true and false versions error, I've broken the query
itself.

**4. `FROM dual`.** Oracle requires a `FROM` on every `SELECT`, even when I'm just
evaluating an expression. `dual` is Oracle's built-in one-row dummy table for
exactly that. New rule to me, and an easy one to forget until the parse error
reminds you.

**5. I let the clock beat me.** First time through, I kicked off Intruder and left it
running overnight. By morning the lab session had expired, and because each instance
generates a fresh password, the one I'd carefully extracted no longer worked. I had
to spin up a new instance and run the whole thing again to actually log in. Lesson: a
blind extraction is tied to that specific lab session, so finish and log in before it
times out.

---

## Polarity: a 500 doesn't always mean "true"

When I broke the table name earlier and got "table does not exist," that was a 500
that meant something completely different from my divide-by-zero oracle. In my
oracle, error = my condition is true. In that accidental case, error = the table is
missing, so a *no*-error would have meant the table exists. Opposite polarity.

The lesson I'm taking: the mapping of error to true/false is not fixed, it depends
on what I'm asking. For every payload I restate what a 500 actually means before I
trust it, because reading it backwards inverts the whole extraction. (You can even
turn that around on purpose: a missing-table error is a way to probe whether a table
exists, which is how you'd enumerate an unknown schema. One for later.)

---

## Reusable error-based (Oracle) payload block

```sql
-- xyz = your real TrackingId value. Keep it and add the payload after it.

-- 1. Confirm the error oracle (500 = true, 200 = false)
xyz' AND (SELECT CASE WHEN (1=1) THEN TO_CHAR(1/0) ELSE 'a' END FROM dual)='a
xyz' AND (SELECT CASE WHEN (1=2) THEN TO_CHAR(1/0) ELSE 'a' END FROM dual)='a

-- 2. Does the admin user exist?
xyz' AND (SELECT CASE WHEN ((SELECT COUNT(*) FROM users WHERE username='administrator')=1) THEN TO_CHAR(1/0) ELSE 'a' END FROM dual)='a

-- 3. Password length (sweep N until the error flips off)
xyz' AND (SELECT CASE WHEN ((SELECT LENGTH(password) FROM users WHERE username='administrator')>N) THEN TO_CHAR(1/0) ELSE 'a' END FROM dual)='a

-- 4. Extract char by char (sweep position and letter in Intruder)
xyz' AND (SELECT CASE WHEN ((SELECT SUBSTR(password,1,1) FROM users WHERE username='administrator')='a') THEN TO_CHAR(1/0) ELSE 'a' END FROM dual)='a
```

- **Oracle quirks:** every `SELECT` needs `FROM dual`; wrap the error expression in
  `TO_CHAR()` so both `CASE` branches are the same type.
- **Other databases** have their own forced-error tricks (e.g. casting a string to
  an integer on PostgreSQL), but the `CASE WHEN ... THEN (error) ELSE (ok)` shape
  carries over.

---

## Faster ways (for later)

I brute-forced one character at a time with `=`, which is fine for a lab but slow.
Sitting through 720 throttled requests, what really hit me is how much faster an
**adaptive** approach would be, one that uses each answer to decide the next move
instead of blindly firing a fixed list. Two obvious wins:

- **Skip solved positions.** The moment I confirm position 9 is `a`, there's no
  reason to keep testing position 9. Dropping each position as it's found would
  roughly halve the requests.
- **Binary search per character.** Convert the character to its ASCII number and ask
  "is it greater than N?", halving the range each time (~7 questions per character
  instead of up to ~95).

Both need the same thing: letting request N+1 depend on the answer to request N.
Plain Intruder can't, it commits to the whole fixed list up front. For adaptive logic
you script it (Turbo Intruder) or use **sqlmap**, which does this automatically.
That's the line between a payload sprayer and a real extraction tool, and watching
this run crawl is what made it click. Something to learn next.

---

## How you defend against it

- **Parameterized queries (prepared statements).** The real fix. Right now the app
  builds the query by pasting the cookie straight into the string, roughly
  `"... WHERE trackingId = '" + trackingId + "'"`, so my `CASE` payload becomes part
  of the SQL and runs. A prepared statement sends the template with a placeholder and
  binds the value separately:

  ```java
  PreparedStatement ps = conn.prepareStatement(
      "SELECT * FROM tracking WHERE trackingId = ?");
  ps.setString(1, trackingId);   // bound as data, never parsed as SQL
  ```

  Now the cookie is only ever a value compared against `trackingId`, so there is
  nothing to break out of and no error to trigger. One caveat: binding protects
  *values* only, not table or column names or keywords. Guard those with an allowlist.
- **Least privilege.** The app's database account shouldn't be able to read the
  `users` table at all. A successful injection then steals less.
- **Suppress detailed errors.** This lab is only exploitable *this way* because a
  query error produces an observable, distinct response. Returning a generic page on
  error removes this particular error oracle. It does not remove the underlying
  vulnerability, so it's a layer, not a fix.
- **WAFs and input validation.** Defense in depth. A WAF is a speed bump that blocks
  obvious payloads and noisy tools, but it's evadable (case tricks, comments,
  encoding) and the underlying bug is still there. Mitigation, not remediation.

What gets me is that the fix has been around for 20-plus years and is trivial to
use, yet injection is still on the OWASP Top 10. The gap between "solved in theory"
and "still everywhere in practice" is a big part of why this is still worth learning.
