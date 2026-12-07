# CSC108 — Programming Web Servers with Python

Syllabus · Dec 5, 2026 · @Albert

## Course information

CSC108 meets twice a week for 150 minutes per session over a 15-week semester: 30 sessions, 24 labs, and 3 exams.

| Item | Details |
| --- | --- |
| Course | CSC108 — Programming Web Servers with Python |
| Term | \[Spring / 2026\] |
| Meetings | \[Days\], \[Start–End time\], \[Room\] — 2 × 150 min per week |
| Instructor | \[Name\], \[email\] |
| Office hours | \[Days / times / location or video link\] |
| Course site | \[LMS link\] — online textbook, slides, Colab notebooks, lab submissions, grades |
| Code hosting | Each student's personal GitHub repository for the course |

## Course description

Students build a working web server in Python, starting from their first HTTP request and finishing with a deployed, tested, monitored service. They study HTTP from both sides. On the client side they use the `requests` library, and on the server side they use Flask. Every common verb (GET, POST, PUT, PATCH, DELETE, HEAD, OPTIONS) and request format (query strings, URL-encoded forms, multipart uploads, JSON bodies, headers, cookies) is covered.

The course teaches server-rendered HTML pages and routing in depth first, then JSON APIs as a separate unit. Next come HTTPS with self-signed certificates, cookies, request-handler chains, and SQLite persistence. The final unit covers authentication and authorization (as separate lessons, using HTTP Basic auth), audit logging, metrics and performance, integration and penetration testing, and hosting and operations. Unit testing starts in Week 6, and every lab after that includes tests.

The course is Colab-first. The online textbook, lectures, demos, labs, and exams all run in Google Colab. Students write server code to the Colab file system, run it as a background process, and test it from the same notebook. GitHub Codespaces is used only when Colab can't do the job: in Weeks 12–14, for load testing, penetration-testing tools, and a production-style stack with nginx and TLS.

Throughout the semester, students build one application, **Campus Bulletin**, a club and event board with both web pages and an API. Each lab adds a layer to it.

**Course libraries:** the Python standard library (`sqlite3`, `ssl`, `logging`, `subprocess`, `json`), `requests`, Flask (which includes Werkzeug and Jinja2), and `pytest`. Operations tools (gunicorn, nginx, openssl, OWASP ZAP, Locust) are added only in Codespaces.

## Learning outcomes

By the end of the course, students will be able to:

1. Explain the structure of an HTTP request and response (method, URL, headers, body, status) and trace one end to end.
2. Write HTTP clients with `requests` using every common verb and body format, and interpret the responses.
3. Build server-rendered HTML pages with Flask and Jinja2, including forms and the Post/Redirect/Get pattern.
4. Design and build JSON APIs with appropriate resource URLs, status codes, validation, and error bodies.
5. Design route tables in depth: rules, converters, method dispatch, blueprints, `url_for`, redirects, and error handlers.
6. Generate self-signed certificates, serve HTTPS, and configure clients to trust or verify them.
7. Build reusable request-handler chain components (hooks, decorators, WSGI middleware) and compose them.
8. Persist data in SQLite safely, using parameterized queries, per-request connections, and transactions.
9. Implement authentication and authorization as separate concerns, using HTTP Basic auth, hashed passwords, and role- and ownership-based rules.
10. Use cookies and signed sessions correctly, with the Secure, HttpOnly, and SameSite attributes.
11. Produce structured logs and an audit trail that answer "who did what, when, from where."
12. Expose metrics, measure latency and throughput, and find bottlenecks.
13. Write unit, integration, and penetration tests for a web service.
14. Deploy and operate a Flask service behind gunicorn and nginx with TLS, health checks, backups, and a runbook.

## Prerequisites and Python review

Students are expected to have completed an introductory Python course. Week 1 is a brief Python review, and from Week 2 on the course assumes a working knowledge of basic Python. Language features that go beyond an intro course are explained the first time they appear.

- **Prerequisite:** \[Intro to Python course number\] or equivalent: variables, control flow, functions, lists and dicts, strings, files.
- **Week 1, Session 1:** a review of Python basics (types, control flow, functions, lists and dicts, f-strings) and notebook basics in Colab.
- **Week 1, Session 2:** features the course relies on that an intro course may only touch on: modules and `pip`, exceptions, classes, `json`, decorators (needed for Flask routes), and running processes with `subprocess`.
- **Ongoing support:** a "Python patterns" box in each lecture notebook introduces one idiom just before it is needed (context managers in Week 9, `functools.wraps` in Week 8, and so on).
- **Self-study:** an optional set of Python refresher notebooks \[link\], recommended in Weeks 1–3 for students whose Python is rusty.

## Course materials

All course materials are provided free on the course site. There is no textbook to buy.

- **Online textbook:** one Colab notebook chapter per class session (a 20–30 minute read with runnable examples). Read the chapter **before** the session it belongs to.
- **Lecture slides:** a PDF for each session, together with the lecture notebook.
- **Demo code:** the finished code from each instructor demo.
- **Lab notebooks:** one per session.

**All course materials are available from the first day of the semester** in the course repository. Follow the in-class pace or work ahead: it is up to you. Due dates still apply to everyone.

## Class session format

Every 150-minute session has the same shape: 50 minutes of lecture, a 20-minute instructor programming demo, a 10-minute break, and 70 minutes of lab.

| Block | Minutes | What happens |
| --- | --- | --- |
| Lecture | 50 | Slides plus a Colab lecture notebook. Students run the examples as they are presented. |
| Instructor demo | 20 | The instructor live-codes one realistic feature from start to finish, usually the one that sets up the lab. |
| Break | 10 |  |
| Lab | 70 | Hands-on work on the session's lab. The instructor circulates. When you finish, call the instructor over for your check-off (see Participation). |

**Weekly rhythm:** each teaching week has two labs. Lab N-A goes with Session 1 and is due at the start of Session 2. Lab N-B goes with Session 2 and is due at the start of the following week's Session 1. Lab N-B builds on the ideas in Lab N-A and starts from provided code, so a weak Part A doesn't hold back Part B.

**Exam weeks (5, 10, 15):** Session 1 is a 50-minute review lecture, a 20-minute worked exam-style problem, and a 70-minute ungraded practice exam in Colab (your instructor goes over the answers with you). Session 2 is the exam.

## Course environment and tools

The course is Colab-first: Google Colab is used for everything it can run. GitHub Codespaces is added only when Colab can't do the job, which happens in Weeks 12–14 for load testing, penetration-testing tools, and production-style hosting with nginx. Each Codespaces activity also comes with a Colab version or a walkthrough of the expected results.

### Google Colab workflow (all weeks)

Every lab follows the same pattern: write the server to a file, start it as a background process, call it from the notebook, read its log, and stop it.

```python
%%writefile app.py
from flask import Flask
app = Flask(__name__)

@app.get("/hello")
def hello():
    return {"msg": "hello"}

if __name__ == "__main__":
    app.run(port=5000)
```

```python
import subprocess, time, requests
server = subprocess.Popen(["python", "app.py"],
                          stdout=open("server.log", "w"), stderr=subprocess.STDOUT)
time.sleep(1)
print(requests.get("http://127.0.0.1:5000/hello").json())
server.terminate()   # always stop the server before editing and restarting
```

- **Viewing HTML pages in a browser:** Colab's port proxy (`google.colab.output.serve_kernel_port_as_window(5000)`) opens the running server in a browser tab. This is introduced in Week 3.
- **Known limits:** sessions reset after idle time, so students save notebooks to Drive and push code to GitHub. Servers can only be reached from inside the notebook (or through the Colab proxy). Colab has no service manager or persistent public port.
- **Common problems covered in Lab 1-B:** "address already in use" (a server from an earlier run is still alive), stale code after editing (the server was not restarted), and reading `server.log` for tracebacks.

### GitHub Codespaces (Weeks 12–14, only where needed)

- A course template repository with a `devcontainer.json` pre-installs Python, gunicorn, nginx, openssl, Locust, and OWASP ZAP.
- Students use Codespaces port forwarding to reach their servers, `apt` and `pip` for tools, and multiple terminals for server, proxy, and attacker processes.
- Students use the free monthly Codespaces hours that come with a GitHub account or GitHub Education. Stop each codespace when you finish working.

### Accounts needed by Week 1

- [ ] Google account with Colab access
- [ ] GitHub account (apply for GitHub Education benefits)
- [ ] Created one personal GitHub repository for the course, with a `labs/` folder. If the repository is private, add the instructor as a collaborator.

## Grading

Exams are worth 50%, labs 40%, and participation 10%. Exam 3 carries slightly more weight because Unit 3 covers the most material.

| Component | Count | Weight each | Total |
| --- | --- | --- | --- |
| Exam 1 (Weeks 1–4) | 1 | 15% | 15% |
| Exam 2 (Weeks 6–9) | 1 | 15% | 15% |
| Exam 3 (Weeks 11–14) | 1 | 20% | 20% |
| Labs (N-A and N-B) | 24 | 1.67% | 40% |
| Participation | — | — | 10% |
| **Total** |  |  | **100%** |

| Letter | Range |
| --- | --- |
| A / A− | 93–100 / 90–92.9 |
| B+ / B / B− | 87–89.9 / 83–86.9 / 80–82.9 |
| C+ / C / C− | 77–79.9 / 73–76.9 / 70–72.9 |
| D | 60–69.9 |
| F | below 60 |

The letter-grade scale above is a placeholder. Replace it with your institution's scale.

## Weekly schedule

The course has three units, and each ends with an exam in Week 5, 10, or 15. Each lab goes with its session and is due at the start of the next session (all labs are available from day one).

### Unit 1 — HTTP, pages, and routing (Weeks 1–5)

| Wk | Session | Lecture topics | Lab |
| --- | --- | --- | --- |
| 1 | S1 | Course overview and Colab tour. Python review I: types, control flow, functions, lists and dicts, f-strings. | Lab 1-A assigned |
| 1 | S2 | Python review II: modules and `pip`, files, exceptions, classes, `json`, decorators, `subprocess`. Writing `app.py` with `%%writefile` and running it in the background. | Lab 1-A due · Lab 1-B assigned |
| 2 | S1 | How the web works: client and server, IP and ports, DNS, URLs. HTTP message anatomy. `requests.get`: query params, headers, status codes, redirects, timeouts. | Lab 1-B due · Lab 2-A assigned |
| 2 | S2 | The other verbs: POST, PUT, PATCH, DELETE, HEAD, OPTIONS. Safety and idempotency. Body formats: URL-encoded forms, multipart uploads, JSON. `Content-Type` and `Accept`. `requests.Session`. | Lab 2-A due · Lab 2-B assigned |
| 3 | S1 | First Flask server in Colab. The `request` object (`args`, `form`, `files`, `json`, `headers`). Returning responses (string, tuple, `Response`). Viewing pages through the Colab proxy. | Lab 2-B due · Lab 3-A assigned |
| 3 | S2 | Human-readable pages: Jinja2 templates and inheritance, auto-escaping (intro to XSS), static files, HTML forms with GET vs POST, file uploads, Post/Redirect/Get. | Lab 3-A due · Lab 3-B assigned |
| 4 | S1 | Routing in depth I: rule syntax, built-in converters, `methods=`, automatic HEAD and OPTIONS, 405 responses, `url_for`, trailing-slash rules, redirect codes (301/302/303/307/308). | Lab 3-B due · Lab 4-A assigned |
| 4 | S2 | Routing in depth II: match order and conflicts, custom converters, `MethodView` class-based views, blueprints and URL prefixes, `abort` and error handlers, inspecting `app.url_map`. | Lab 4-A due · Lab 4-B assigned |
| 5 | S1 | Unit 1 review. Worked exam-style problem. Ungraded practice exam in Colab. | Lab 4-B due |
| 5 | S2 | **Exam 1** | — |

### Unit 2 — APIs, HTTPS, cookies, chains, and data (Weeks 6–10)

| Wk | Session | Lecture topics | Lab |
| --- | --- | --- | --- |
| 6 | S1 | JSON APIs: resource-oriented URLs, mapping verbs to actions, status codes (200/201/204/400/404/409/422), the `Location` header, a consistent error format. The same feature as a page vs. as an API. | Lab 5-A assigned |
| 6 | S2 | API details: input validation, pagination and filtering, content negotiation, versioning. **Unit testing I:** `pytest`, the Flask test client, fixtures, assertions on status, headers, and body. | Lab 5-A due · Lab 5-B assigned |
| 7 | S1 | HTTPS: TLS handshake, certificates, and CAs. Self-signed certificates with `openssl` (including SAN). `ssl_context=`. `requests` with `verify="cert.pem"` and why `verify=False` is dangerous. `openssl s_client`. HSTS. | Lab 5-B due · Lab 6-A assigned |
| 7 | S2 | Cookies: `Set-Cookie` and `Cookie` headers. The Max-Age, Path, Domain, Secure, HttpOnly, and SameSite attributes. Reading and setting cookies in Flask. The `requests` cookie jar. Signed sessions and `SECRET_KEY`. A tampering demo. Intro to CSRF. | Lab 6-A due · Lab 6-B assigned |
| 8 | S1 | Handler chains I: the request lifecycle. `before_request`, `after_request`, and `teardown_request`. Using `g`. Short-circuiting and ordering. Blueprint-scoped hooks. Decorator chains with `functools.wraps`. | Lab 6-B due · Lab 7-A assigned |
| 8 | S2 | Handler chains II: the WSGI interface and wrapping `app.wsgi_app`. Designing reusable components (request ID, timer, JSON enforcement, CORS headers, rate limiter, errors returned as JSON). Testing components in isolation. | Lab 7-A due · Lab 7-B assigned |
| 9 | S1 | SQLite I: relational basics, the `sqlite3` module, schema DDL, CRUD SQL, `row_factory`. Parameterized queries, with a live SQL-injection demo. | Lab 7-B due · Lab 8-A assigned |
| 9 | S2 | SQLite II: the app factory, a per-request connection on `g` with teardown, an `init-db` CLI command, transactions and rollback, constraint violations mapped to 409, migration scripts. Unit tests with a temporary-database fixture. | Lab 8-A due · Lab 8-B assigned |
| 10 | S1 | Unit 2 review. Worked exam-style problem. Ungraded practice exam in Colab. | Lab 8-B due |
| 10 | S2 | **Exam 2** | — |

### Unit 3 — Security, observability, testing, and operations (Weeks 11–15)

| Wk | Session | Lecture topics | Lab |
| --- | --- | --- | --- |
| 11 | S1 | **Authentication:** who you are vs. what you may do. HTTP Basic auth (the `Authorization` header, base64, `WWW-Authenticate`, 401), which is only acceptable over HTTPS. A users table, password hashing with `werkzeug.security`, constant-time comparison, an authentication chain component. `requests` with `auth=`. | Lab 9-A assigned |
| 11 | S2 | **Authorization:** 401 vs. 403, roles and permissions, resource ownership, deny by default, policy decorators, IDOR, authorization for pages vs. APIs, testing a role × endpoint matrix. | Lab 9-A due · Lab 9-B assigned |
| 12 | S1 | Logging for auditability: the `logging` module (levels, handlers, formatters), structured JSON logs, correlation by request ID, audit events (who, what, when, where, outcome), tamper-evident append-only logs, what never to log, rotation. Codespaces setup. | Lab 9-B due · Lab 10-A assigned |
| 12 | S2 | Metrics and performance: latency, throughput, and error rate. Percentiles. Counters and histograms. A `/metrics` endpoint in Prometheus text format. Load testing with Locust in Codespaces. `cProfile`. SQLite indexes and `EXPLAIN QUERY PLAN`. `ETag` and `Cache-Control`. | Lab 10-A due · Lab 10-B assigned |
| 13 | S1 | **Integration testing:** the test pyramid. Testing the running server over real HTTP(S) with `requests`. Fixtures that start and stop the server process and seed the database. End-to-end flows (log in → create → check the audit log). CI with GitHub Actions. | Lab 10-B due · Lab 11-A assigned |
| 13 | S2 | **Penetration testing:** ethics, scope, and written authorization. The OWASP Top 10. Testing for SQL injection, XSS, IDOR, brute force, weak cookie flags, and weak TLS settings. OWASP ZAP baseline scan. Writing up findings and fixes. | Lab 11-A due · Lab 11-B assigned |
| 14 | S1 | Hosting and deployment: the dev server vs. production. gunicorn workers. An nginx reverse proxy with TLS termination (self-signed). `ProxyFix`. Configuration through environment variables, secrets, pinned requirements, a deploy script. | Lab 11-B due · Lab 12-A assigned |
| 14 | S2 | Operations: process supervision, health and readiness endpoints, graceful restarts, log management, SQLite online backup, alert thresholds, runbooks. A simulated incident and a blameless postmortem. | Lab 12-A due · Lab 12-B assigned |
| 15 | S1 | Unit 3 review. Worked exam-style problem. Ungraded practice exam in Colab. | Lab 12-B due |
| 15 | S2 | **Exam 3** | — |

## Labs

There are 24 labs, two in each non-exam week, worth 1.67% each (40% total). Lab N-A goes with Session 1 and Lab N-B with Session 2. Lab N-B continues the ideas of Lab N-A and starts from provided code that picks up where Part A ends. From Lab 3-A on, each lab extends the same Campus Bulletin application.

| Lab | Wk | Title | What students build | Testing |
| --- | --- | --- | --- | --- |
| 1-A | 1 | Python review | Exercises on functions, lists and dicts, f-strings, and `json`. | Self-check cells |
| 1-B | 1 | The Colab server loop | Write a file, launch it as a background process, read its log, stop it, and recover from "address in use." | Self-check cells |
| 2-A | 2 | HTTP client explorer I | A `requests` script that sends GET requests to an echo service (query params, headers, redirects, timeouts) and records status, headers, and body in a report. | Self-check cells |
| 2-B | 2 | HTTP client explorer II | Extend the explorer to every other verb with every body type (URL-encoded form, multipart, JSON), using a `requests.Session`. | Self-check cells |
| 3-A | 3 | Campus Bulletin server v1 | A first Flask server that reads query strings, form fields, JSON, and headers and returns text, JSON, and custom status codes. | Self-check cells |
| 3-B | 3 | Campus Bulletin pages v1 | Server-rendered pages with template inheritance: event list, event detail, and a create-event form using Post/Redirect/Get. Data kept in memory. | Self-check cells |
| 4-A | 4 | Routing deep dive I | Rules with converters, `methods=`, 405 behaviour, trailing-slash rules, redirect codes, and every link built with `url_for`. | Self-check cells (`url_map` checks) |
| 4-B | 4 | Routing deep dive II | Restructure into blueprints (`/events`, `/clubs`, `/admin`), a custom converter (e.g. an event slug), `MethodView`, and custom 404/405 error pages. | Self-check cells (`url_map` checks) |
| 5-A | 6 | Campus Bulletin API v1 | A JSON API under `/api/v1` matching the pages: CRUD, correct status codes, the `Location` header, a consistent error format, and a `requests` client. | Self-check cells |
| 5-B | 6 | API details and first tests | Input validation, pagination, and filtering, plus a first `pytest` suite using the Flask test client. | First `pytest` suite (≥10 tests) |
| 6-A | 7 | HTTPS | Generate a self-signed certificate with SAN, serve over HTTPS, verify clients against the certificate, and inspect the connection with `openssl s_client`. | Tests for TLS verification |
| 6-B | 7 | Cookies and sessions | Theme and "recently viewed" preferences stored in cookies with the right attributes, and a tamper test on a signed session. | Tests for cookie attributes |
| 7-A | 8 | Handler chain components I | Request ID, timer, and JSON enforcement components built with request hooks, `g`, and decorators. | Unit tests for each component |
| 7-B | 8 | Handler chain components II | A rate limiter as WSGI middleware, and all four components composed in a set order. | Unit tests for each component |
| 8-A | 9 | SQLite I | A schema and CRUD with parameterized queries. Demonstrate an injection attack on a deliberately bad route, then fix it. | Tests, including an injection regression test |
| 8-B | 9 | SQLite persistence | Move all storage to SQLite: app factory, `init-db`, a per-request connection, transactions, and constraint violations mapped to 409. | Temporary-database fixtures |
| 9-A | 11 | Authentication | Basic auth with hashed passwords in a users table, 401 with `WWW-Authenticate`, and an authentication chain component. | Authentication tests |
| 9-B | 11 | Authorization | Roles (member, officer, admin) and ownership rules for pages and the API, denied by default. | Role × endpoint test matrix |
| 10-A | 12 | Audit logging | Structured JSON logs correlated by request ID, and an append-only audit trail of security-relevant events. | Tests that check the log contents |
| 10-B | 12 | Metrics and performance | A `/metrics` endpoint, a Locust load test, and a short performance report with one measured fix. | Tests for the `/metrics` output |
| 11-A | 13 | Integration testing | An integration suite run against the live HTTPS server, with fixtures that start the server and seed the database, run in CI with GitHub Actions. | Integration tests |
| 11-B | 13 | Penetration testing | A pen-test report on the instructor's deliberately vulnerable app (≥5 findings, each with severity and fix). | Tests that reproduce each finding |
| 12-A | 14 | Deploy | Campus Bulletin behind gunicorn and nginx with TLS in Codespaces, configured with environment variables, pinned requirements, and a deploy script. | Smoke tests after deploy |
| 12-B | 14 | Operate | Health and readiness endpoints, a backup script, a runbook, and a response to a simulated incident. | Smoke tests and a backup-restore test |

### Lab grading and submission

| Criterion | Points | How it is scored |
| --- | --- | --- |
| Functionality: required features work as specified | 60 | Automated tests run by the autograder |
| Tests: required tests are present and passing | 20 | Before Lab 5-B, the provided self-check cells pass. From Lab 5-B on, your own tests meet the required count and pass against both your code and the reference solution. |
| Code quality: readability, structure, no secrets committed | 10 | AI-assisted scoring (see below) |
| Completeness and reflection: every task attempted, reflection cell answered | 10 | AI-assisted scoring (see below) |

- **How to submit:**
  1. Download your Colab notebook as `.ipynb`.
  2. Commit it to your personal course repository in `labs/labNN-a/` or `labs/labNN-b/`.
  3. Submit the GitHub link to the file in the online gradebook.
- **Your name goes only in the notebook's Student info cell.** The autograder removes that cell before any AI scoring.
- **Due dates:** Lab N-A is due at the start of Session 2. Lab N-B is due at the start of the following week's Session 1. Lateness is judged by the time you submit in the gradebook.
- **AI-assisted grading:** labs are graded by an autograder that runs automated tests on your notebook. An AI model (Anthropic's Claude) then scores Code quality and Completeness and reflection on an anonymized copy, with your name, email, and GitHub username removed. Every score comes with written feedback. You may request a human regrade of any lab within one week of receiving the grade.

## Exams

There are three unit exams, given in Session 2 of Weeks 5, 10, and 15, worth 50% of the grade in total. Exams are not cumulative, but later units build on earlier material.

| Exam | When | Weight | Covers |
| --- | --- | --- | --- |
| Exam 1 | Week 5, S2 | 15% | Python review, HTTP with `requests`, Flask pages and forms, routing in depth |
| Exam 2 | Week 10, S2 | 15% | JSON APIs, unit testing, HTTPS and self-signed certificates, cookies, handler chains, SQLite |
| Exam 3 | Week 15, S2 | 20% | Authentication, authorization, audit logging, metrics and performance, integration and penetration testing, hosting and operations |

- **Format (up to 120 min):** the whole exam is taken in a Colab notebook, which your instructor gives you at the start of the exam (exams are not posted in the course repository). Part A is written, with answers typed into markdown cells: reading raw HTTP messages, predicting which route matches, choosing status codes, and spotting security flaws in code. Part B is hands-on: fix or extend a small Flask server so that the provided tests pass. Part B is scored by automated tests. Part A is graded by the instructor using a rubric.
- **Resources:** one handwritten or typed reference sheet (one page, both sides). Python and Flask official documentation are allowed during Part B. No other websites and no AI assistants.
- **Preparation:** Session 1 of each exam week has a review lecture, a worked exam-style problem, and an ungraded practice exam in Colab with the same structure as the real exam. Your instructor goes over the answers with you; answer keys are not posted.

## Participation: lab check-offs

Participation is 10% of the grade, earned through an in-person check-off for each lab.

- **How it works:** when you finish a lab, call the instructor over to your desk. The instructor runs your work with you and asks a few questions about **your own** code, such as "Why does this route return 303 instead of 302?"
- **Scoring:** each check-off is scored 0 (not done, or you can't explain it), 1 (partly working or partly explained), or 2 (working and clearly explained). Your participation grade is the average across all 24 labs.
- **Timing:** check-offs happen during the lab block. If you don't finish in class, get checked off at the start of the next session's lab block, or in office hours before the lab's due date.

## Course policies

The policies below are defaults. Items in brackets should be replaced with your institution's standard wording.

- **Late labs:** 10% off per day, for up to 3 days. After that a late lab earns 0. Each student gets one free 48-hour extension per semester; request it before the deadline.
- **Missed exams:** a make-up is allowed only with documented reasons, arranged before the exam when possible.
- **Collaboration:** you may discuss ideas with classmates. The code you submit must be your own, and the lab's reflection cell must name anyone you discussed the lab with.
- **AI assistants:** \[choose a policy\]. The suggested default is that AI may explain concepts and error messages, but you must not submit AI-generated lab code without disclosing it in the reflection cell, and AI is not allowed during exams, including Colab's built-in AI features.
- **AI-assisted grading:** part of each lab grade is scored by an AI model on an anonymized copy of your notebook (see Lab grading and submission). You may request a human regrade of any lab within one week of receiving the grade.
- **Ethical security testing:** the penetration-testing and SQL-injection material is only for systems you own or are explicitly authorized to test: your own servers and the course's deliberately vulnerable app. Testing any other system without written permission may be illegal and will be reported under the academic integrity policy.
- **Secrets hygiene:** never commit passwords, secret keys, or private keys to GitHub. Committed secrets cost points under the Code quality criterion.
- **Academic integrity:** \[institution policy statement and link\].
- **Accessibility:** \[institution accommodations statement and disability services contact\].
- **Attendance:** labs are done in class, and the participation grade depends on being there. Contact the instructor before an absence when possible.
- **Syllabus changes:** the schedule may change. Any change is announced in class and on the course site at least one week ahead.
