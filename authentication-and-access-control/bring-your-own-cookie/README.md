# Bring Your Own Cookie — Authentication and Access Control

## 1. Challenge Overview

**Platform:** pwn.college  
**Category:** Authentication and Access Control  
**Challenge:** Bring Your Own Cookie  
**Vulnerability:** Authentication bypass through a forgeable client-controlled cookie

## 2. Objective

Investigate how an application uses cookies to identify authenticated users and determine whether modifying a cookie can allow unauthorized access to another user's mailbox.

## 3. Technical Background

HTTP cookies allow browsers to store values and send them with subsequent requests.

A server can issue a cookie through the `Set-Cookie` response header. The browser then returns it through the `Cookie` request header.

However, cookie values are controlled by the client. An application must not treat an arbitrary cookie value as proof of an authenticated identity.

## 4. Source-Code Analysis

### Cookie creation

The login endpoint verifies the submitted username and password:

```python
user = db.execute(
    "SELECT username FROM users WHERE username = ? AND password = ?",
    (username, password),
).fetchone()
```

After successful authentication, the application creates a cookie:

```python
response.set_cookie("session", user["username"])
```

For the hacker account, the server issues:

```http
Set-Cookie: session=hacker
```

### Cookie verification

The application identifies the current user using:

```python
def current_user():
    return request.cookies.get("session")
```

This function simply reads the cookie value. It does not verify that the value belongs to a legitimate authenticated session.

## 5. Security Testing

Testing was performed within the authorized pwn.college challenge environment.

**Initial state:**

The user authenticated with the legitimate hacker credentials:

- Username: `hacker`
- Password: `1337`

The server issued the cookie:

```http
session=hacker
```

**Modified state:**

The cookie was changed through the browser's Developer Tools:

```javascript
document.cookie = "session=admin; path=/";
```

After refreshing the page, the application displayed the administrator's mailbox.

## 6. Root Cause

The application directly trusts a username supplied through a client-controlled cookie.

Although the login endpoint checks credentials, subsequent requests do not verify that the cookie represents an authenticated session.

The cookie is effectively being used as an unverified identity claim.

## 7. Security Impact

An attacker could modify their cookie to impersonate another account and access that user's mailbox.

This could expose private messages and other sensitive information.

## 8. Recommended Remediation

- Use unpredictable, high-entropy session identifiers rather than usernames as session tokens.
- Validate each session against trusted server-side session data.
- Bind the authenticated identity to the validated session.
- Invalidate sessions during logout and support session expiration and revocation.
- Configure cookies with appropriate `Secure`, `HttpOnly`, and `SameSite` attributes.

## 9. Key Lessons

- Cookies are controlled by the client.
- Receiving a cookie does not prove that its contents are authentic.
- Successful login must establish a properly validated session.
- Authentication checks must be enforced on subsequent protected requests.
- Client-controlled identity values must not be trusted as proof of identity.

## 10. Evidence

The `screenshots/` directory contains:

1. `01-login-session-cookie.png` — Login response showing the session cookie.
2. `02-forged-cookie-admin-access.png` — Administrator mailbox accessed after modifying the cookie.

## 11. References

- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)
- [OWASP Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html)
- [pwn.college](https://pwn.college/)
