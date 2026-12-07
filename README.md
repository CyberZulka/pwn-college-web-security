# Pwn College — Web Security Labs

A practical cybersecurity learning repository documenting web application security challenges, source-code analysis, vulnerability testing, and remediation.

## About This Repository

This repository contains hands-on exercises completed through pwn.college, with a focus on understanding how web application vulnerabilities arise and how developers can prevent them.

The goal is to build practical skills in application security and web penetration testing.

## Learning Areas

| Topic | Progress |
|---|---|
| Introduction | In progress |
| Authentication and Access Control | In progress |
| Cross-Site Scripting (XSS) | Not started |
| DOM Clobbering | Not started |
| Denial of Service | In progress |
| Server-Side Exploitation | In progress |

## Completed Challenges

### Authentication and Access Control

**1. To Whom It May Concern**
- Investigated authentication and authorization weaknesses.
- Identified unauthorized mailbox access through a user-controlled URL parameter.
- Analyzed the vulnerable Flask route and database query.
- Documented the root cause, security impact, and remediation.

See: [Challenge Documentation](authentication-and-access-control/to-whom-it-may-concern/README.md)

**2. Bring Your Own Cookie**
- Analyzed cookie-based authentication.
- Identified a forgeable session cookie.
- Demonstrated unauthorized administrator mailbox access by modifying the cookie.
- Documented the root cause, impact, and remediation.

See: [Challenge Documentation](authentication-and-access-control/bring-your-own-cookie/README.md)

### Denial of Service

**3. Single-Threaded**
- Investigated a Slow HTTP Header DoS vulnerability.
- Analyzed Gunicorn's single synchronous worker configuration.
- Examined Nginx, Flask, and the monitoring system.
- Demonstrated how an incomplete HTTP request could make the application unavailable.
- Documented the root cause, impact, and recommended remediation.

See: [Challenge Documentation](denial-of-service/single-threaded/README.md)

### Server-Side Exploitation

**4. One Level Up — Path Traversal**
- Investigated a path traversal vulnerability in a Flask file-management application.
- Analyzed the `/api/file` endpoint and its file-handling logic.
- Identified missing pathname validation.
- Demonstrated access to files outside the application's intended storage directory.
- Examined the security implications of elevated application privileges.
- Documented the root cause, impact, and recommended remediation.

See: [Challenge Documentation](server-side-exploitation/one-level-up/README.md)

## Methodology

Each challenge is documented using the following approach:

1. Understand the vulnerability.
2. Inspect application behavior and source code.
3. Identify the root cause.
4. Test within the authorized lab environment.
5. Assess security impact.
6. Recommend remediation.
7. Document evidence and lessons learned.

## Tools and Technologies

- Linux / Parrot OS
- Python
- Flask
- SQLite
- cURL
- Firefox Developer Tools
- Git and GitHub

## Disclaimer

All testing documented in this repository is conducted within authorized educational environments, including pwn.college.

This repository is intended for cybersecurity education and defensive security research.

## Author

**Cyber Zulka**
