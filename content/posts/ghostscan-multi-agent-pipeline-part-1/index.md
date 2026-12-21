---
title: "ghostSCAN: A Multi-Agent Pipeline to Find CVE (PART 1)"
date: "2026-12-21T17:30:00+08:00"
description: "How I built ghostSCAN, a personal multi-agent pipeline that audits GitHub projects with LLMs and verifies hidden logic bugs in isolated local containers."
summary: "How I built ghostSCAN, a personal multi-agent pipeline that audits GitHub projects with LLMs and verifies hidden logic bugs in isolated local containers."
tags: ["ghostSCAN", "AI Agents", "Security", "CVE", "Orca"]
categories: ["Security"]
ShowToc: true
draft: false
---
# ghostSCAN: A Multi-Agent Pipeline to Find CVE (PART 1)

## What I Built

ghostSCAN is a personal, private multi-agent platform for auditing code from GitHub with LLMs. I had been thinking about the idea for a long time and finally made the time to build it end to end.

> **Why "ghostSCAN"?**
> Traditional static scanners look for fixed patterns of known security issues but other vulnerabilities such as missing authorization checks, symlink escapes and cross-tenant logic flaws are invisible to pattern matching, like ghosts. **ghostSCAN** hunts for these hidden logic bugs and verifies them in isolated local containers without ever touching live systems.

---

## Stack and Tools

- **Orchestration:** Orca (multi-agent coordination and task handoff)
- **Code and target management:** GitHub (private target ledger and validation scripts)
- **Execution and sandboxing:** Docker (disposable, isolated verification containers)
- **Models and agents:**
  - **Gemini Neon:** Technical lead (responsible for planning, delegation, drafting and tracking)
  - **DeepSeek v4.1 Flash:** Code inspector, implementer and first verifier in local containers
  - **Grok 4.7:** Security auditor, triage specialist and second verifier
  - **Grok Bot (planned):** A scheduled daily crawler that will screen open-source GitHub projects

---

**Orca was the real MVP.** It connects different LLMs with clear role boundaries, so each one stays focused on what it does best.

### So, What Is My Role?

The agents do the searching, but I make every decision that matters. I choose the targets and review each finding before deciding whether it is worth a creator's time. 

---

## Workflow

<!-- Insert architecture diagram here -->
![ghostSCAN architecture](ghostscan-architecture.png)


---

## Early Results

Within the first few days, this pipeline identified several vulnerabilities in real open-source projects which I verified as Moderate to High severity. Some other findings were filtered out as false positives after I launched additional AI agents to verify them.

All confirmed findings were reported privately through GitHub Security Advisories or the maintainers' security contacts. The affected projects will remain undisclosed until fixes are released.

<!-- Screenshot 1: redact project name, repo path, URL bar, GHSA ID, advisory title, maintainer names/avatars, emails and dates with solid boxes (not blur) -->
![Private vulnerability report submitted via GitHub (redacted)](report-github-redacted.png)

*A private vulnerability report submitted through GitHub. Project details are redacted until a fix is released.*

<!-- Screenshot 2: same redaction rules -->
![Report sent to a maintainer's security contact (redacted)](report-email-redacted.png)

*A report sent to a maintainer's security contact. Details are redacted.*

---

## IMO

What really impresses me is the speed of the verification step. Even without knowing the details of the implementation and configuration, AI agents can now launch the application locally within a few minutes and verify the identified issues.

## What's Next

I may share more about the skills used and the details of the engine once I receive feedback from the creators.