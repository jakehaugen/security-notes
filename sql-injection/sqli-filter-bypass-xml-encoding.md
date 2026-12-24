# SQL injection with filter bypass via XML encoding

**Lab:** PortSwigger Web Security Academy, *SQL injection with filter bypass via XML encoding* (Practitioner)  
**Database:** PostgreSQL  
**Injection point:** the `storeId` value inside the XML body of the stock-check request  
**Goal:** read the `administrator` credentials out of the `users` table and log in as them.  
**Solved:** Dec 19, 2026

> Authorized PortSwigger training lab. The lab instance URL and the extracted
> password are randomized per session and expire, so none of it is a real secret.

---

## What's actually going on here

My earlier injections went into a URL query string or a `TrackingId` cookie. This
one goes somewhere new again: the "Check stock" button sends an XML body, and the
`storeId` value inside it gets dropped into a SQL query. Same injection, different
wrapper.

The new part is a filter sitting in front of the query. Send a plain SQL keyword
like `SELECT` and the response comes back `Attack detected` instead of running.
So there are really two problems stacked on each other: get past the keyword
filter, then run an ordinary UNION attack through the gap.

The bypass is the whole point of the lab. The filter checks the raw bytes of the
request for banned words, but the value lives inside XML, and XML lets you write
any character as a numeric entity. So `&#x53;` is just the letter `S`. The filter
sees `&#x53;ELECT` and finds no `SELECT` to block. Then the XML parser decodes the
entity back to `S` *before* the SQL engine ever sees it, so the database runs a
perfectly normal `SELECT`. The filter and the database are reading two different
versions of the same string.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/filter-bypass-flow-dark.svg">
  <img alt="One request read two ways. The encoded value 1 &#x53;ELECT reaches the filter, which finds no SELECT to block; the XML parser then decodes &#x53; back to S, so the database runs a normal SELECT and the users table returns the admin row. The same keyword sent plain is blocked at the filter, shown as a branch. The decoding happens after the filter, so the filter never sees SELECT." src="images/filter-bypass-flow-light.svg">
</picture>

---

## Step 1. Confirm the filter, then slip past it

First I proved the filter exists. Plain keyword in `storeId`:

```
1 SELECT ...
```

Response: `Attack detected`. Now the same thing with one letter entity-encoded:

```
1 &#x53;ELECT ...
```

That one runs. The encoding got the keyword past the byte-level filter, and the
parser handed a real `SELECT` to the database. That's the bypass working, and
everything after this is a normal UNION attack with the banned keywords encoded.

---

## Step 2. Find the column count

A UNION only works if my `SELECT` returns the same number of columns as the
original query. I add `NULL`s until the response stops erroring, with `UNION` and
`SELECT` both entity-encoded so the filter stays quiet:

```
1 &#x55;NION &#x53;ELECT NULL
1 &#x55;NION &#x53;ELECT NULL,NULL     <- this errored, back to "0 units"
```

One `NULL` worked: the normal `636 units` came back plus an extra `null` line,
which is my injected row showing up in the response. Two `NULL`s broke it. So the
query returns **one** column, and it holds text fine (the `NULL` echoed cleanly).

![One NULL returns the normal count plus an injected `null` row, so one column](images/filter-bypass-columns.png)

---

## Step 3. Pull the admin credentials into that one column

One column, but I need two values out of the `users` table: `username` and
`password`. So I concatenate them into a single output column with PostgreSQL's
`||` operator and a `~` separator so I can read them apart:

```
1 &#x55;NION &#x53;ELECT username || &#x27;~&#x27; || password FROM users
```

The `&#x27;` is the entity for a single quote, because (see below) the filter
blocks raw quotes too. The response comes back with an extra row:

```
administrator~<password>
```

![The encoded UNION payload in the stock-check request, admin row returned (password redacted)](images/filter-bypass-extract.png)

---

## Step 4. Log in and solve

Take the `administrator` password from that row, go to the login page, sign in as
`administrator`, and the lab is **Solved**. Mine started `4se8` and ended `5gp7`.

![Lab solved, logged in as administrator](images/filter-bypass-solved.png)

---

## Mistakes I actually made

**1. I carried a query-string habit into the XML body.** My first concat payload
was `username+||+'~'+||+password`. Those `+` signs are a reflex from the earlier
labs, where the injection sat in a URL query string and `+` means a space. But
here the payload is inside an XML body, not a query string, so a `+` is a literal
plus character. The database got handed `username + || + '~'`, which is broken
SQL. Dropping the `+` signs for normal spaces fixed it. Nothing deep, just a
reminder to adjust the payload to where it's actually going instead of pasting the
last one out of habit.

**2. I assumed only keywords were filtered.** Once `UNION` and `SELECT` were
encoded I expected a clear run, but adding the `~` separator brought back
`Attack detected`. The trigger was the single quote around it, a character I
hadn't sent through the filter yet. The trailing `--` comment tripped it the same
way earlier. That reframed the whole thing for me: the filter isn't a SQL parser
looking for keywords, it's matching raw characters it doesn't like. So the exact
same entity trick works on *any* of them, not just `SELECT` and `UNION`. Encoding
the quote as `&#x27;` got it straight through.

---

## Reusable filter-bypass payload block

```sql
-- XML-context SQLi: encode any filtered character as a numeric XML entity.
-- The filter checks raw bytes; the XML parser decodes before SQL runs.
--   S = &#x53;   U = &#x55;   ' = &#x27;
-- Column count:
1 &#x55;NION &#x53;ELECT NULL
-- Extract two fields through one column (PostgreSQL ||):
1 &#x55;NION &#x53;ELECT username || &#x27;~&#x27; || password FROM users
```

- Encode just one character per banned token. The filter matches whole words, so
  breaking one letter is enough.
- It's not only keywords. If a payload gets blocked after the keywords are
  encoded, suspect quotes, comments, or whatever character you just added, and
  encode that too.
- Any numeric XML entity (`&#xNN;` hex or `&#NN;` decimal) works, since the parser
  decodes it the same way.

---

## How you defend against it

- **Parameterized queries.** Same root fix as every injection: send the query and
  the `storeId` value separately so the input can never be parsed as SQL,
  whatever format it arrives in.
- **Don't rely on a keyword denylist.** This lab *is* the argument against WAF
  keyword filtering as a primary defense. Any filter that scans for banned words
  loses the moment the attacker can re-encode the input into a form the filter
  can't read but the backend can. It's a speed bump, not a fix.
- **Least privilege.** The app's database account shouldn't be able to read the
  `users` table at all. Lock that down and the UNION dead-ends even if the
  injection and the bypass both land.
- **Store passwords hashed.** This lab hands over a plaintext password. Salted
  hashes (bcrypt, argon2) mean even a full table dump doesn't give up a usable
  login.

What stuck with me: the filter looked like a real defense until I realized it and
the database were reading two different strings. Encoding doesn't defeat the
filter by being clever, it defeats it by making the filter and the engine
disagree about what the input even says.
