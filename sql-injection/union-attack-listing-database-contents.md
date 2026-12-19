# SQL injection UNION attack, listing the database contents

**Lab:** PortSwigger Web Security Academy, *SQL injection attack, listing the database contents on non-Oracle databases* (Practitioner)  
**Database:** PostgreSQL  
**Injection point:** the product category filter parameter  
**Goal:** find the hidden `users` table, read its columns, and log in as `administrator`.  
**Solved:** December 17, 2026

> Authorized PortSwigger training lab. Table and column names are randomized per
> lab instance, so the ones below won't match yours.

---

## What's going on here

The shop filters products by category through a parameter that goes straight into
a SQL query. Unlike the blind lab, this one shows query results right on the page,
so I can use a **UNION** attack: bolt a second `SELECT` onto the original query and
have the database hand me data from a completely different table.

The catch with UNION is that both halves have to line up. Same number of columns,
and my data has to land in a column that actually displays text. So the attack is
really three questions in order: how many columns, what tables exist, and what's
inside the one I want.

---

## Step 1. Find the column count

A UNION only works if my `SELECT` returns the same number of columns as the
original query. So I add `NULL`s until the error goes away:

```
'+UNION+SELECT+NULL--+
'+UNION+SELECT+NULL,NULL--+     <- this one worked, so 2 columns
```

Two columns. (`ORDER BY 1--`, `ORDER BY 2--`, `ORDER BY 3--` until it errors is the
other way to find the same thing.)

---

## Step 2. List the tables

`information_schema.tables` is a built-in catalog of every table in the database.
I pull the table names into one column and `NULL` the other:

```
'+UNION+SELECT+table_name,+NULL+FROM+information_schema.tables--+
```

Scrolling the results, the interesting one is `users_gunklr`. (The lab randomizes
it so an attacker can't guess the name, but the catalog hands it right over.)

---

## Step 3. List that table's columns

Same move, but now against `information_schema.columns`, filtered to the table I
found:

```
'+UNION+SELECT+column_name,+NULL+FROM+information_schema.columns+WHERE+table_name='users_gunklr'--+
```

That gives me the column names: `username_lpunyo`, `email`, `password_ozwxbk`.
Randomized again, but now I know exactly what to ask for.

---

## Step 4. Dump the data

I've only got two display columns, so I pull the two that matter:

```
'+UNION+SELECT+username_lpunyo,+password_ozwxbk+FROM+users_gunklr--+
```

That returns every user and their password, including `administrator`. Log in with
that, and the lab is solved.

(If I wanted the email too, I'd concatenate into one column:
`username_lpunyo+||+'~'+||+email`. Didn't need it here.)

---

## Mistakes I actually made

**1. `SELECT *` breaks the column count.** I tried
`'+UNION+SELECT+*+FROM+information_schema.tables,+NULL#`. `information_schema.tables`
has several columns, so `*` blows past my 2-column limit, and you can't patch that
by tacking on `, NULL`. You have to name exactly two columns.

**2. I mixed up a table name and a column name.** After finding `users_gunklr` I
tried to `SELECT users_gunklr`, which doesn't mean anything. `users_gunklr` is the
table. What I wanted was the column that holds column names, which is literally
called `column_name`, filtered by `table_name='users_gunklr'`.

**3. The space and comment gotchas.** `'UNION` has to be `'+UNION` (the database
reads `'UNION` as one word). And `--` wants a trailing space to count as a comment
on some databases, so I write `--+`. Both of these cost me real time before the
payload finally ran.

---

## The pattern worth remembering

Tables, then columns, then data. That three-step walk through `information_schema`
is how you map an unknown database from scratch. Figure out which database you're
hitting first, because the catalog and the syntax differ (Oracle uses
`all_tables` / `all_tab_columns` and needs `FROM dual`, for example).

---

## How you defend against it

- **Parameterized queries.** Same fix as every injection: send the query and the
  data separately so the input can never become SQL.
- **Least privilege.** The app's database account shouldn't be able to read
  `information_schema` or the `users` table at all. Lock that down and this whole
  walk dead-ends at step 2.
- **Store passwords hashed, not in plaintext.** This lab hands over plaintext
  passwords. A real app should store salted hashes (bcrypt, argon2) so that even a
  full table dump doesn't give up usable logins.
