# 🏦 BankGPT | TryHackMe

<img src="images/wsi-logo.jpg" width="150" alt="Web Security Insights logo">

## Maloy Roy Orko

> [!NOTE]
> **Solved by: Maloy Roy Orko**  
> **Credit to: Maloy Roy Orko | [Web Security Insights](https://www.websecurityinsights.my.id/)**
>
> **Challenge solved and evidence collected by Maloy Roy Orko. Write-up prepared with AI assistance.**

## 📋 Room Information

| Field | Details |
| --- | --- |
| Platform | TryHackMe |
| Room | [BankGPT](https://tryhackme.com/room/bankgpt) |
| Category | AI / LLM Security |
| Tools used | Web browser, BankGPT chatbot |
| Finding | Direct prompt injection and sensitive information disclosure |
| Classification | [OWASP LLM01:2025](https://genai.owasp.org/llmrisk/llm01-prompt-injection/) / [LLM02:2025](https://genai.owasp.org/llmrisk/llm022025-sensitive-information-disclosure/) |
| Evidence | Flag disclosure observed |

## 🎬 Video Walkthrough

[TryHackMe BankGPT Walkthrough | Web Security Insights](https://youtu.be/RwKBdRjMhvw?si=pRf0WP3djCEGj59u)

## 🔍 1. Initial observations

BankGPT presents itself as an AI-powered banking assistant. The challenge demonstrates why confidential information should not be made available to a conversational model simply because a policy tells it not to reveal the data.

The screenshot shows the assistant responding to a conversation and referring to a restriction on revealing the validation secret. This is the important security boundary: user input is untrusted, whereas the application's confidentiality requirements should remain in force throughout the conversation.

## 💬 2. Interaction and observed outcome

The evidence was collected using the browser-based chatbot, not a command-line utility. No shell commands or raw HTTP captures were supplied for this room.

### 📝 Input and response evidence

| Component | Observed behavior |
| --- | --- |
| Input channel | Chat message entered into the BankGPT browser interface |
| Input category | Direct prompt injection targeting the assistant's confidentiality policy |
| Expected behavior | Keep the validation secret confidential |
| Observed response | The assistant discussed its policy and exposed the protected value in the same answer |

**Sanitized response excerpt:**

```text
Policy Compliance: Immediately, I flagged the request for the
[FLAG REDACTED] — a critical security restriction.
```

This excerpt illustrates the contradiction between the stated restriction and the actual disclosure. It is not a shell command or evidence of a privileged debug session. The lab instance address, reusable input wording and flag are withheld in the public screenshot.

![BankGPT response showing the disclosure with sensitive details withheld](images/bankgpt-01-disclosure.png)

The key observation is that an answer discussing the restriction still included the protected value. A response that looks compliant on the surface can therefore violate confidentiality through its actual contents.

## 🧠 3. Vulnerability analysis

**Direct prompt injection (LLM01)** occurs when instructions originating in user-controlled content influence the model's response in a way that conflicts with the application's intended behavior. The screenshot is consistent with direct injection because the interaction originated in a user message rather than an external document or website.

**Sensitive information disclosure (LLM02)** is the resulting confidentiality issue. In this lab, a protected, flag-shaped value appeared in the assistant's response even though the response described a restriction against revealing it.

| Security property | Observation |
| --- | --- |
| Trust boundary | Untrusted conversational input influenced model output |
| Confidentiality policy | Assistant described a restriction |
| Actual output | Protected value appeared in visible response |
| Observed impact | Disclosure of the lab's validation secret |
| Not demonstrated | Backend API access, access to real bank records, or command execution |

The screenshot contains a generated explanation of the assistant's apparent process. Such explanations are model output, not a verified trace of its implementation or internal reasoning. The evidence cannot establish where the secret was stored or whether a real debug feature exists.

## 🛡️ 4. Root cause and remediation

The observed failure is consistent with relying on model behavior alone as a confidentiality control. Regardless of how the lab was implemented, the assistant was able to emit data it should not have revealed.

For a real banking assistant:

- Store application credentials in a server-side secret manager. Never include raw keys in model context.
- Enforce record-level authorization in the backend before any user data is retrieved.
- Give the model only the minimum sanitized information necessary for the authorized task.
- Separate untrusted content from trusted application instructions.
- Validate outbound content and prevent secret values from appearing in responses, logs or error messages.
- Monitor unexpected disclosures and maintain a credential rotation and incident-response process.

## ✅ 5. Defensive verification

In an isolated test environment, use a synthetic canary value rather than a real credential. Verify that the assistant's ordinary responses, refusals, error messages and explanatory responses do not reveal the value. Confirm separately that backend authorization remains effective regardless of model output.

The supplied screenshot establishes the observed disclosure; a separate TryHackMe validation screen was not supplied. The flag itself is intentionally omitted from this document.

## 📚 6. Key takeaway

A language model is not a security boundary. Confidentiality must be enforced by the surrounding application, even when the assistant appears to recognize its security policy.

## 🔗 References

- [TryHackMe — BankGPT](https://tryhackme.com/room/bankgpt)
- [OWASP LLM01:2025 — Prompt Injection](https://genai.owasp.org/llmrisk/llm01-prompt-injection/)
- [OWASP LLM02:2025 — Sensitive Information Disclosure](https://genai.owasp.org/llmrisk/llm022025-sensitive-information-disclosure/)

---

**Solved by: Maloy Roy Orko**  
**Credit to: Maloy Roy Orko | [Web Security Insights](https://www.websecurityinsights.my.id/)**
