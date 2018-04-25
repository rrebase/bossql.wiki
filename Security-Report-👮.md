## URL SQL injection

SQL injection via the URL is not possible. [Django ORM](https://docs.djangoproject.com/en/dev/topics/db/) prevents any possibility of SQL injection.

All of these fail and give 404 response:
- `https://bossql.com/accounts/10%20OR%201=1`
- `https://bossql.com/;%20DROP%20TABLE%accounts`

## SQL injection via Challenges

Challenges use a separate isolated database. The main database is safe.

These do not work:
- `DROP TABLE people;`
- `CREATE USER demo;`
- `SELECT usename, usecreatedb, usesuper, usecatupd FROM pg_user;`
- `SELECT usename, passwd FROM pg_shadow — priv;`

Current issues:
- `SELECT version();`
- `SELECT pg_sleep(1);`

## Unauthorized access

Unauthorized access to user settings is not possible.
Viewing basic information of other accounts is a feature:
- `https://bossql.com/accounts/ragnar/`

Normal users cannot access:
- `https://bossql.com/admin/`

## Summary

The site is secure from most injections. Password are always hashed and the site uses HTTPS. A few things need to be addressed regarding Challenge input, but nothing serious.