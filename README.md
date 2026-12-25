# LogSentry: Web Server Log Analyzer and Intrusion Detection System in Flask

A Python cyber security project that reads your web server logs and tells you who attacked the server, how, and which IP to deal with first. Upload an Apache or Nginx access log, or a Linux SSH auth.log, and LogSentry checks every line against 12 detection rules, groups the hits into incidents and scores each attacking IP.

![LogSentry log analyzer app on a laptop](https://project-api.codeaj.com/media/projects/images/logsentry-web-server-log-analyzer-intrusion-detection-flask-final-year-project.webp)

**Get the full source code:** [LogSentry on CodeAj Marketplace](https://projects.codeaj.com/projects/logsentry-web-server-log-analyzer-intrusion-detection-flask-final-year-project/)

> This repository is a project overview. The source code is not stored here. It's available from the listing linked above.

## What is LogSentry?

Every server keeps logs, and most people never read them. Inside those thousands of lines sit sqlmap runs, password spraying on a login form, bots looking for a leaked `.env` file, and sometimes an SSH brute force that finally got in. Security teams use a SIEM to find this. LogSentry is a small, readable version of that idea. It runs offline on a student laptop with Flask and SQLite, with no paid API.

It is purely defensive. It only reads log files you give it and never connects to another system.

## Features

- **Log upload with format detection:** Apache and Nginx combined access logs, and sshd lines from auth.log, up to 20 MB.
- **7 signature rules:** SQL injection, XSS, path traversal, command injection, Log4Shell, probes for files like `.env` and `.git/config`, and scanner user-agents such as sqlmap and gobuster. Paths are URL-decoded twice, so encoded payloads still get caught.
- **5 behaviour rules:** sliding time windows per IP for web login brute force, SSH brute force, a successful login right after failures, 404 bursts and request floods.
- **MITRE ATT&CK mapping:** every rule carries its technique ID.
- **Incident queue and triage:** one incident per rule and IP, with evidence lines, status (Open, Investigating, Resolved, False positive) and analyst notes.
- **IP threat score:** 0 to 100 per address, with a request timeline, top paths, response codes and user-agents.
- **Custom rules:** add your own regex signature and test it live before saving.
- **Blocklist export:** Nginx `deny` file or an `iptables` script.
- **Dashboard and CSV report**, plus Admin and Analyst roles.

## How detection works

```
access.log / auth.log
        |
        v
Parser: time, IP, method, path, status, user-agent
        |
        v
Signature rules (regex)  +  Behaviour rules (sliding window per IP)
        |
        v
Incidents grouped by rule + IP  ->  IP threat score
        |
        v
Triage, IP profile, blocklist export
```

So 196 scanner requests from one IP show up as one incident to review, not 196. The sample logs use IETF documentation IP ranges, so no real host is named.

![LogSentry project architecture](https://project-api.codeaj.com/media/projects/slider_images/logsentry-web-server-log-analyzer-intrusion-detection-flask-fina_K62iag8.webp)

## Tech stack

| Part | Tools |
| --- | --- |
| Backend | Python 3, Flask 3 |
| Detection | Custom regex and sliding-window rule engine |
| Database | SQLite |
| Frontend | Jinja2, HTML5, CSS3, vanilla JavaScript, Chart.js 4 |
| Design | IBM Plex Sans and Mono, Instrument Serif, Lucide icons (all bundled) |
| Auth | Werkzeug password hashing |

## Who is it for?

- BCA, MCA, BTech CSE and BSc IT students looking for a cyber security final year project
- Students preparing for SOC analyst internships
- Anyone who runs a small website or VPS and wants to understand its logs

Basic Python and HTML are enough to follow the code.

## Get the full source code

The complete project is available on CodeAj Marketplace:

**[LogSentry: Web Server Log Analyzer and Intrusion Detection System](https://projects.codeaj.com/projects/logsentry-web-server-log-analyzer-intrusion-detection-flask-final-year-project/)**

The download has the Flask app, the rule engine, a seed script with realistic sample logs and demo accounts, and a setup guide. A setup and code walkthrough is offered as a separate paid service on the same page.

## About CodeAj Marketplace

[CodeAj Marketplace](https://projects.codeaj.com/) is a Bangalore-based store for final year and major project source code in Python, Django, Flask, machine learning, cyber security, Next.js and more.
