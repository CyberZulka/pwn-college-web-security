
# Incognito — First Reflection

## Platform
pwn.college — Cross-Site Scripting (XSS)

## Vulnerability
Reflected Cross-Site Scripting (Reflected XSS)

## Objective
Exploit the vulnerable web application by injecting JavaScript that executes in the browser and demonstrate successful execution in the challenge victim's browser.

## 1. Understanding the Vulnerability

The application accepts a message through the `msg` URL parameter and reflects it into the HTML response without proper output encoding.

This allows an attacker to inject HTML and JavaScript into the page.

## 2. Testing the Vulnerability

### Payload

```html
<script>alert(1)</script>
```

### Encoded URL

```text
https://challenge.internal/?msg=%3Cscript%3Ealert%281%29%3C%2Fscript%3E
```

The browser displayed a JavaScript alert, confirming successful script execution.

## 3. Victim Verification

The generated URL was submitted to:

```bash
/challenge/victim
```

The victim visited the URL and successfully executed the injected JavaScript.

**Result:** Challenge completed successfully.

## 4. Impact

Reflected XSS can allow attacker-controlled JavaScript to execute in the context of a vulnerable website.

Depending on the application and browser security controls, this can expose users to actions such as unauthorized operations or manipulation of page content.

## 5. Remediation

- Apply context-aware output encoding.
- Avoid inserting untrusted input directly into HTML.
- Use safe DOM APIs.
- Implement Content Security Policy (CSP) as an additional security layer.

## 6. Evidence

Screenshots documenting the investigation and successful exploitation are available in the `screenshots/` directory.

## Key Takeaway

Never trust user-supplied input. Data reflected into HTML must be safely encoded for its output context.
