# Short Response: JOIN Queries and Connecting to Postgres

Answer each question below. Write in complete sentences (3–5 per answer).

---

## Question 1

What is the difference between `INNER JOIN` and `LEFT JOIN`? Give a concrete example of when you would use each.

**Your answer:**
The difference between `INNER JOIN` and `LEFT JOIN` lies in what it refers to when checking for matches; `INNER JOIN` returns rows where **both** tables have a match, whereas `LEFT JOIN` returns all rows from the "left" table, even if the "right" table holds no matching value.

An example of when you would use each is for a `users` and `posts` table. In these two tables, `INNER JOIN` would be used to check for all _posts_ and their corresponding users, and `LEFT JOIN` would check for all _users_ and their posts, with users having no posts being given a value of `NULL`. To summarize we use each depending what we are trying to find out; if we only care about rows that have matches on both sides, we use `INNER JOIN`, and if we need all rows from a left table even if no match is present on the right table, we use `LEFT JOIN`.

## Question 2

Look at this query. What will it return, and why do users with zero bookmarks still appear in the results?

```sql
SELECT users.username, COUNT(bookmarks.bookmark_id) AS total_bookmarks
FROM users
LEFT JOIN bookmarks ON users.user_id = bookmarks.user_id
GROUP BY users.user_id;
```

**Your answer:**
This query will return the users, matching them to a bookmark where possible. If there is no match, the right side gets filled with `NULL`. This response gets grouped by the `user_id` from the `users` table. Users with zero bookmarks still appear in the results because we are using `LEFT JOIN`, which selects all rows from the left table, regardless of if they have any bookmarks at all.

## Question 3

What is the `pg` library and why can't you write SQL directly in a `.js` file without it? And what is a connection pool?

**Your answer:**
The `pg` library is the npm package that acts as a bridge between our Node.js servers and PostgreSQL. It's what allows our express servers to send SQL queries to Postgres and get results back. We can't write SQL directly in a `.js` file without it because backend-to-database communication uses SQL queries, a functionality that doesn't come built into Node.js, hence why we need the `pg` library.

This `pg` connection that we create is what handles queries, but a common issue is that one connection isn't enough for an application with hundreds of potential users sending requests at the same time. A **connection pool** solves this by allowing to have multiple connections open and ready at all times. Each connection is connected to an incoming query, is used by the query, and then returns back to the pool once it is finished.

## Question 4

What is a parameterized query and what problem does it solve? Rewrite the unsafe query below as a safe parameterized query using `pg`:

```js
// Unsafe — never do this!
pool.query(`SELECT * FROM users WHERE username = '${username}'`);

// Fixed version
pool.query(`SELECT * FROM users WHERE username = $1`, [username]);
```

**Your answer:**
A **parameterized query** is a parameter used for user input, separating it from an SQL query. When user input is embedded directly into the string, malicious users may send an input like: `1; DROP TABLE users; --`, effectively wiping your table and an attack referred to as **SQL injection**. By separating the SQL structure from the data values, user input cannot be treated as executable SQL, therefore eliminating the danger of SQL injection.
