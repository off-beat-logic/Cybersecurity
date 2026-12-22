# SQL Injection

Q. What happens when you type ``' OR 1=1 --`` in a username field?

* The SQL query becomes ``SELECT * FROM users WHERE username = '' OR 1=1 -- ' AND password = '';``
* ``1=1`` is a tautology; combined with OR makes the statement true regardless of what the username is, and the rest of the query is never read since it gets commented out by ``--``.