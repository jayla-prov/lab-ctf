# Login investigation

## Password-box attack


Write after each label. For "Input tested," copy exactly what you typed in the password box. For "First flag," copy the whole `CTF{...}` message, including the braces.

Input tested: ' OR '1'='1

Why it worked: The OR condition made the login condition always true because 1 equals 1 which allowed me to log in without the correct password.

First flag: CTF{single_quotes_are_a_skeleton_key}

## Admin attack

```text
admin' --
```

Why it worked: The single quote closed the username value and the two dashes commented out the password condition.

Admin flag: CTF{a_dash_dash_walked_past_the_password}

## Repair

What changed in ctf_target.py, and why does it stop both attacks?

I replaced the original SQL query with question mark placeholders. This makes SQLite treat the username and password as data instead of SQL instructions which prevents both attacks.
