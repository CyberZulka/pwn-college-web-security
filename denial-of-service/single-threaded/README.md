# Single-Threaded — Slow HTTP Header Denial of Service

## 1. Challenge Overview

**Platform:** pwn.college  
**Category:** Denial of Service  
**Challenge:** Single-Threaded  
**Vulnerability:** Slow HTTP Header DoS  
**Affected component:** Gunicorn synchronous worker

## 2. Objective

Investigate how a slow HTTP client can occupy a single synchronous application worker by delaying the completion of HTTP request headers, preventing legitimate requests from being processed.

## 3. Technical Background

HTTP requests arrive as streams of bytes.

Before an application can process a request, the server must receive the complete set of request headers.

A client can deliberately send an incomplete request and delay sending the remaining bytes.

A synchronous worker handles one request at a time. While it waits for the incomplete headers, it cannot process another request.

When an application has only one available worker, occupying that worker can make the service unavailable to legitimate users.

This attack does not require large amounts of traffic or high CPU utilization.

## 4. Infrastructure Analysis

The challenge used the following components:

- **Nginx:** Web server and reverse proxy.
- **Gunicorn:** Python application server.
- **Flask:** Web application framework.
- **Watchdog:** Monitoring application that checks service availability.

### Gunicorn configuration

The configuration in `/challenge/gunicorn.conf.py` contained:

```python
workers = 1
threads = 1
worker_class = "sync"
```

The application was exposed through:

```python
wsgi_app = "wsgi:application"
bind = "app.internal:443"
```

The configuration created a single synchronous worker with one thread.

This meant that the worker could not serve another request while waiting for the current client's incomplete HTTP headers.

### Flask application

The application exposed a simple health-check endpoint:

```python
from flask import Flask

app = Flask(__name__)


@app.get("/health")
def health():
    return "OK\n", 200


application = app
```

The endpoint normally returned HTTP 200 with the response body `OK`.

It provided a straightforward way to determine whether the application was responsive.

### Nginx configuration

The Nginx configuration included:

```nginx
proxy_request_buffering off;
proxy_buffering off;
```

These settings control request-body buffering and response buffering respectively.

An important observation was that the test connected directly to Gunicorn at `app.internal:443`, rather than passing through the Nginx reverse-proxy location.

Therefore, Nginx's proxy buffering settings did not protect the tested Gunicorn connection.

## 5. Root Cause

The primary weakness was the limited concurrency of the Gunicorn configuration:

```python
workers = 1
threads = 1
worker_class = "sync"
```

The server depended on a single synchronous worker to process application requests.

Because the client controlled the timing of incoming HTTP header bytes, it could keep the worker occupied while delaying completion of the request.

Other requests, including legitimate health checks, could not be processed by that worker.

**Root cause:** A single synchronous worker was vulnerable to resource exhaustion through a slow, incomplete HTTP request.

## 6. Security Testing

Testing was conducted within the authorized pwn.college environment.

### Baseline verification

The application was initially tested using:

```bash
curl -k -i https://app.internal/health
```

The application responded successfully with:

```http
HTTP/1.1 200 OK

OK
```

The Watchdog dashboard also displayed:

- All systems operational.
- 100% uptime.
- Successful health checks.

### Controlled experiment

An HTTPS connection was established directly to the application server.

An incomplete HTTP request header was sent, without terminating the header section.

The connection was deliberately kept open.

The only synchronous Gunicorn worker remained occupied waiting for the remainder of the request headers.

[openssl s_client -quiet -connect app.internal:443 -servername app.internal]


### Observed result

The monitoring application repeatedly requested:

```text
https://app.internal:443/health
```

The monitoring script used a one-second interval between health checks and tracked consecutive failures.

After five consecutive failed health checks, the monitor retrieved the challenge flag and broadcast the completion message.

**Result:** The challenge was successfully completed.

## 7. Monitoring Mechanism

The monitoring script checked application availability through the `/health` endpoint.

Its success condition was:

```python
elif state["fails"] >= 5:
    state["flag"] = read_flag()
    broadcast_flag(state["flag"])
```

The monitoring dashboard received status updates through Server-Sent Events (SSE).

This demonstrated how service availability can be continuously monitored and how repeated health-check failures can indicate an outage.

## 8. Security Impact

A slow client could occupy the application's only synchronous worker and prevent legitimate requests from being processed.

Potential consequences include:

- Application unavailability.
- Failed health checks.
- Increased response latency.
- Disruption of legitimate users.
- Service interruptions despite relatively low CPU usage and network traffic.

This is a Denial-of-Service vulnerability. It does not require a distributed botnet.

## 9. Recommended Remediation

- Avoid exposing the application server directly to untrusted clients.
- Place the application behind a properly configured reverse proxy.
- Configure request-header timeouts at the public-facing HTTP server.
- Use an appropriate concurrency model and sufficient worker capacity.
- Configure worker and connection timeouts.
- Apply connection limits and rate controls where appropriate.
- Monitor application responsiveness and resource utilization.
- Use upstream DDoS protection where the deployment requires it.

Increasing worker capacity can improve resilience, but should not replace appropriate request timeouts and edge protection.

## 10. Key Lessons

1. Synchronous workers process requests one at a time.
2. HTTP headers must be completely received before the application can process the request.
3. A slow client can occupy a worker by delaying request completion.
4. DoS attacks do not necessarily require high bandwidth or CPU utilization.
5. Reverse-proxy configuration must be evaluated in the context of the actual request path.
6. Monitoring health checks can reveal service availability problems.

## 11. Evidence

The `screenshots/` directory contains:

- `01-baseline-operational.png` — Watchdog dashboard showing normal service operation.
- `03-challenge-completed-flag-dialog.png` — Challenge completion dialog.

The original completion screenshot should be redacted before public publication to avoid disclosing the challenge flag.

A separate screenshot of the outage state was not captured.

## 12. References

- [pwn.college](https://pwn.college/)
- [Gunicorn Documentation](https://docs.gunicorn.org/)
- [Nginx Documentation](https://nginx.org/en/docs/)
- [Flask Documentation](https://flask.palletsprojects.com/)

- Challenge completion was confirmed by the Watchdog flag broadcast. The flag-bearing screenshot is retained privately and is not included in the public repository.
- A separate screenshot of the outage state was not captured.
