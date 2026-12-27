# 🕵️ Agent T | TryHackMe

<img src="images/wsi-logo.jpg" width="150" alt="Web Security Insights logo">

## Maloy Roy Orko

> [!NOTE]
> **Solved by: Maloy Roy Orko**  
> **Credit to: Maloy Roy Orko | [Web Security Insights](https://www.websecurityinsights.my.id/)**
>
> **Challenge solved and evidence collected by Maloy Roy Orko. Write-up prepared with AI assistance.**

## 📌 Challenge Information

| Field | Details |
| --- | --- |
| Platform | TryHackMe |
| Room | [Agent T](https://tryhackme.com/room/agentt) |
| Category | Web security / Linux |
| Environment | Kali Linux in VMware Workstation; assigned TryHackMe machine |
| Evidence date | 11–12 November 2026 (as shown on the captured desktops) |
| Tools | Nmap, WhatWeb, Firefox, Wappalyzer, Linux shell |
| Finding | Backdoored PHP development build allowing remote code execution |
| Security impact | Root-level command execution observed in the lab |
| Result | Flag recovered; validation value withheld |

## 🔎 Step 1 — Service discovery

The room provides a dedicated vulnerable machine. The recorded Nmap run against the assigned private lab address identified one open port among the default scanned ports.

**Command used:**

```bash
nmap 10.49.179.132
```

**Observed output (excerpt):**

```text
PORT   STATE SERVICE
80/tcp open  http
```

The capture also reports 999 closed TCP ports. A default scan samples a defined set of common ports; it does not prove that all other TCP or UDP ports are closed.

## 🌐 Step 2 — Web technology identification

The HTTP service presented a page titled **Admin Dashboard**. I compared the browser-side technology identification with the terminal fingerprint.

```bash
whatweb http://10.49.179.132
```

**Observed output (condensed):**

```text
200 OK
Title[Admin Dashboard]
PHP[8.1.0-dev]
X-Powered-By[PHP/8.1.0-dev]
```

![Nmap and WhatWeb results](images/agent-t-01-recon.png)

Wappalyzer also identified PHP, Bootstrap 4.6.0, jQuery 3.6.0 and Chart.js.

![Admin Dashboard and Wappalyzer](images/agent-t-02-dashboard.png)

The development suffix in the HTTP fingerprint was a useful clue. A version string is not proof of vulnerability by itself: it can be inaccurate, customized, or spoofed.

## 📚 Step 3 — Historical vulnerability context

The supplied research evidence identifies a known remote-code-execution issue associated with a compromised PHP 8.1.0 development snapshot. PHP maintainers reported malicious source commits in March 2021. See the [official PHP incident announcement](https://news-web.php.net/php.internals/113838).

This was a software supply-chain incident, not a vulnerability that affected every legitimate PHP 8.1 installation. The exposed version combined with the later command output supports the lab finding. The exact source snapshot was not independently inspected.

![Historical vulnerability research, sanitized](images/agent-t-03-research.png)

## 💻 Step 4 — Command execution evidence

The captured lab terminal shows an interactive session after the controlled vulnerability assessment. The exploit launcher details are withheld from the public proof, but the resulting terminal output demonstrates the impact.

Two basic Linux commands shown in the session were:

```bash
ls
whoami
```

**Observed output (excerpt):**

```text
404.html
blank.html
css
index.php
js
vendor

root
```

![Lab command execution and identity evidence](images/agent-t-04-shell.png)

The `ls` output is consistent with a web application directory. The reported identity of `root` indicates the command context had elevated privileges in the training environment. It does not independently establish host-level privileges outside the lab's isolation boundary. No separate privilege escalation was observed.

## 🚩 Step 5 — Flag evidence

The terminal capture records two ordinary Linux filesystem operations performed inside the authorized lab session. The first listed text files, and the second read the challenge-specific validation file. The actual value is deliberately omitted.

```bash
find / -type f -name "*.txt" 2>/dev/null
cat /flag.txt
```

The `find` command searched for regular files ending in `.txt`; `2>/dev/null` suppressed diagnostic output. The `cat` command displayed the contents of the lab's flag file.

![Flag recovery evidence, validation value redacted](images/agent-t-05-flag.png)

```text
flag{[REDACTED]}
```

This establishes that the flag was retrieved. A separate room validation screen was not supplied.

## 🧠 Technical analysis

| Observation | Security significance |
| --- | --- |
| HTTP fingerprint | Development PHP build identified |
| Historical source compromise | Software provenance and integrity risk |
| Command output | Remote execution demonstrated in lab |
| Effective identity | Excessive runtime privilege observed |
| Flag recovery | Confidentiality impact confirmed in challenge scope |

The root cause is consistent with a PHP runtime containing malicious code inadvertently deployed as part of a compromised development build. The potential impact increases when a web-facing process has elevated permissions. This is related to [CWE-506: Embedded Malicious Code](https://cwe.mitre.org/data/definitions/506.html).

## 🛡️ Remediation

- Replace untrusted or development runtime artifacts with a supported, verified PHP release from an approved source.
- Verify package provenance and image digests in the deployment pipeline.
- Run web-facing application processes with an isolated, unprivileged service account.
- Restrict filesystem permissions and network egress to the application's required resources.
- Investigate any suspected compromised deployment, rotate exposed credentials and redeploy from trusted artifacts.
- Verify deployed components against a known-good inventory and review runtime logs for anomalous behavior.

## ✅ Key takeaway

Version fingerprinting can guide an investigation, but observed runtime behavior is what substantiates the security finding. Agent T also highlights why a trusted software supply chain and least-privilege execution are essential.

## 🔗 References

- [TryHackMe — Agent T](https://tryhackme.com/room/agentt)
- [PHP maintainers — Changes to Git commit workflow](https://news-web.php.net/php.internals/113838)
- [PHP supported releases](https://www.php.net/supported-versions.php)
- [MITRE CWE-506 — Embedded Malicious Code](https://cwe.mitre.org/data/definitions/506.html)

---

**Solved by: Maloy Roy Orko**  
**Credit to: Maloy Roy Orko | [Web Security Insights](https://www.websecurityinsights.my.id/)**
