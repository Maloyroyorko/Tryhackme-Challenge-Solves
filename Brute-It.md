# 🔐 Brute It | TryHackMe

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
| Room | [Brute It](https://tryhackme.com/room/bruteit) |
| Category | Authentication, password security, Linux privilege management |
| Evidence date | 13–14 August 2026 |
| Tools observed | Kali Linux, Nmap, DIRB, Firefox, Hydra, John the Ripper, SSH |
| Results | 4 tasks completed; 330 points earned |
| Status | Completed |

## 🔎 1. Service discovery

The captured service scan covers the assigned private TryHackMe lab address. It reports two reachable TCP services, SSH and HTTP. The recorded Nmap command was:

```bash
nmap -sS -sC -p- -A 10.49.168.153
```

```text
PORT   STATE SERVICE
22/tcp open  ssh
80/tcp open  http
```

The output identifies OpenSSH and Apache running on Ubuntu. In the captured results, the scan reports 65,533 closed TCP ports in addition to the two open services. The flags select a SYN scan, default service scripts, all TCP ports, and enhanced identification respectively. The Nmap result did not establish an exact OS match, so the distribution was subsequently corroborated by the SSH welcome banner.

![Service identification](images/brute-it-01-services.png)

## 🌐 2. Web application observations

The directory-discovery capture identifies an administrative login page in addition to the default site. The recorded lab command was:

```bash
dirb http://10.49.168.153
```
 The response statuses provide useful context: a successful response indicates a resource was served, while a forbidden response is not a successful authorization.

![Directory discovery](images/brute-it-02-web-discovery.png)

Examining the login HTML shows a conventional POST form, an invalid-credentials message and a developer comment disclosing account information. Client-visible source code is not a suitable place to store credential hints or confidential operational information.

![Login source, account hint withheld](images/brute-it-03-login-source.png)

## 🔑 3. Weak authentication finding

The captured Hydra output shows that the lab's login accepted a weak password. The test included unsuccessful attempts before a successful credential result. The exact automated guessing configuration and recovered credentials are excluded from the public evidence.

![Authentication test outcome](images/brute-it-04-authentication.png)

The administrator page then displayed a challenge flag and referenced an RSA private key. The flag is withheld.

![Administrative panel evidence](images/brute-it-05-panel.png)

## 🗝️ 4. Private-key exposure and account compromise

The key was an encrypted RSA private key. Its PEM format and encryption metadata were visible, while subsequent terminal evidence showed its passphrase was weak enough to recover during the controlled lab assessment.

![Encrypted key metadata; key material withheld](images/brute-it-06-key.png)

The terminal also records a standard Linux file-permission operation. This is useful when securing an authorized local key file:

```bash
chmod 600 id_rsa
```

The mode permits reading and writing by the file owner only. It does not make an exposed private key safe; a compromised key must still be replaced.

The captured SSH session subsequently displayed the Ubuntu 18.04.4 LTS welcome banner and an ordinary user prompt. This confirms access to the lab's non-root account. Neither the private key nor the passphrase is published.

**Basic Linux commands recorded inside the assigned training machine:**

```bash
ls
cat user.txt
```

**Observed output (sanitized):**

```text
user.txt
[USER FLAG REDACTED]
```

The first command lists the current directory; the second displays the challenge-specific file.

**Defensive lesson:** encryption is not a substitute for protecting private keys. An exposed encrypted key still presents a risk when its passphrase is weak, and must be treated as compromised.

## ⚙️ 5. Excessive privilege finding

The terminal evidence shows the account's effective identity and a review of its delegated privileges.

```bash
id
sudo -l
```

The `id` result identified an ordinary user account rather than a root shell. The `sudo -l` evidence revealed a passwordless delegation permitting a general-purpose file-reading operation with elevated privileges.

The screenshots demonstrate an important distinction. The ordinary, unprivileged access attempts below were denied:

```bash
cd /root
cat /root/root.txt
```

**Observed output (excerpt):**

```text
Permission denied
```

These are negative authorization observations. The separately recorded delegated operation exposed restricted lab data. This is an authorization and least-privilege failure, not evidence that the original user automatically became root.

The later evidence also records exposure of password-verifier data and recovery of a weak root password in the offline lab exercise. The hashes, passwords and exact credential-recovery commands are withheld.

![Offline password audit outcome, secrets withheld](images/brute-it-07-audit.png)

## 🛡️ 6. Security analysis

| Finding | Observed impact | Recommended control |
| --- | --- | --- |
| Account information in HTML | Unnecessary disclosure | Remove internal notes and secrets from client assets |
| Weak authentication | Administrative access in lab | Strong unique credentials, MFA and login rate controls |
| Private-key exposure | Non-root account compromise | Store keys securely, rotate compromised keys, enforce strong passphrases |
| Overbroad delegated privilege | Restricted file disclosure | Limit sudo rules to narrowly approved operations; prohibit arbitrary file arguments |
| Weak credential protection | Recovery of a root credential | Strong passwords, protected credential stores and modern password hashing |

Weak passwords relate to [CWE-521](https://cwe.mitre.org/data/definitions/521.html), while excessive privilege is consistent with [CWE-269](https://cwe.mitre.org/data/definitions/269.html).

The lab shows why layered controls matter: failure of the first authentication barrier must not grant access to key material or unrestricted privileged data.

## 🚩 7. Challenge results

The public write-up does not disclose validation flags, credential answers, key material or password verifiers. Some original terminal screenshots contain the private key through a transparent background and are represented by the documented observations rather than republished.

| Challenge evidence | Result |
| --- | --- |
| Web flag | Recovered; redacted |
| User flag | Recovered; withheld |
| Root flag | Recovered; withheld |
| Completed tasks | 4 |
| Points | 330 |

![Brute It completion showing four tasks and 330 points](images/brute-it-08-completion.png)

## ✅ Key takeaways

- A weak password can defeat an otherwise functional authentication flow.
- Access to an encrypted private key is still a material security incident.
- Delegated administrative privileges require careful review: a permitted operation can violate file-level access restrictions.
- Avoid disclosing confidential data, restrict privilege, and protect password verifiers throughout the system.

## 🔗 References

- [TryHackMe — Brute It](https://tryhackme.com/room/bruteit)
- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)
- [MITRE CWE-521 — Weak Password Requirements](https://cwe.mitre.org/data/definitions/521.html)
- [MITRE CWE-269 — Improper Privilege Management](https://cwe.mitre.org/data/definitions/269.html)

---

**Solved by: Maloy Roy Orko**  
**Credit to: Maloy Roy Orko | [Web Security Insights](https://www.websecurityinsights.my.id/)**
