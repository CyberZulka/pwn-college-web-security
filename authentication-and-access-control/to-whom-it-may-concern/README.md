# To Whom It May Concern — Authentication and Access Control

## 1. Challenge Overview

**Platform:** pwn.college  
**Category:** Authentication and Access Control  
**Challenge:** To Whom It May Concern  
**Vulnerability:** Broken Access Control / IDOR-like unauthorized object access

## 2. Objective

Investigate how an application handles user identity when accessing private mailboxes and determine whether a user can access another user's mailbox without authorization.

## 3. Technical Background

Authentication verifies who a user is.

Authorization determines what an authenticated user is permitted to access.

A successful login does not automatically grant permission to access another user's resources.

## 4. Source-Code Analysis

The vulnerable Flask route accepts a username directly from the URL:

```python
@app.route("/u/<username>/", strict_slashes=False)
def inbox_page(username):
```

The application then uses that username to retrieve mailbox messages:

```python
inbox = db.execute(
    "SELECT rowid, * FROM emails WHERE recipient = ? ORDER BY rowid DESC",
    [username],
).fetchall()
```

Although the SQL query uses parameterized input, the application does not verify whether the requester is authorized to access the requested mailbox.

**Root cause:** The application trusts a user-controlled username in the URL without enforcing an authenticated identity or authorization check.

## 5. Security Testing

The following URLs were tested in the authorized challenge environment:

| Request | Expected identity |
|---|---|
| `/u/hacker/` | hacker mailbox |
| `/u/admin/` | admin mailbox |

Directly requesting the administrator's mailbox returned its contents without requiring administrator authentication.

## 6. Security Impact

An unauthorized user could access another user's private mailbox, exposing sensitive email contents and potentially confidential information.

## 7. Recommended Remediation

- Establish and validate a server-side authenticated session.
- Derive the ordinary user's identity from the authenticated session rather than trusting a username supplied in the URL.
- Enforce authorization checks before returning mailbox data.
- Require explicit administrative privileges for access to other users' mailboxes.

## 8. Key Lessons

- Authentication and authorization are different security controls.
- Parameterized SQL prevents SQL injection but does not prevent broken access control.
- User-controlled object identifiers must never be treated as proof of permission.
- Always test whether changing an object identifier exposes another user's data.

## 9. References

- [OWASP Broken Access Control](https://owasp.org/Top10/A01_2021-Broken_Access_Control/)
- [OWASP IDOR Prevention](https://cheatsheetseries.owasp.org/cheatsheets/Insecure_Direct_Object_Reference_Prevention_Cheat_Sheet.html)
- [pwn.college](https://pwn.college/)
