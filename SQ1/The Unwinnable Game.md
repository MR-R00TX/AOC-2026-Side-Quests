<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:000000,50:0a1a0a,100:00ff41&height=160&section=header&text=SQ1%3A%20The%20Unwinnable%20Game&fontSize=34&fontColor=00ff41&animation=fadeIn&fontAlignY=38&desc=TryHackMe%20Advent%20of%20Cyber%202026%20%7C%20Side%20Quest%20Writeup&descAlignY=60&descColor=ffffff" width="100%" alt="SQ1: The Unwinnable Game"/>

![Platform](https://img.shields.io/badge/Platform-TryHackMe-e60000?style=for-the-badge&logo=tryhackme&logoColor=white)
![Difficulty](https://img.shields.io/badge/Difficulty-Hard-ff003c?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-00c853?style=for-the-badge)
![Root](https://img.shields.io/badge/Access-Root-success?style=for-the-badge&logo=linux&logoColor=white)

![Web](https://img.shields.io/badge/-Web%20Exploitation-2563eb?style=flat-square)
![LinPrivEsc](https://img.shields.io/badge/-Linux%20Privilege%20Escalation-7c3aed?style=flat-square)
![CommandInjection](https://img.shields.io/badge/-OS%20Command%20Injection-d97706?style=flat-square)
![HMAC](https://img.shields.io/badge/-HMAC%20Secret%20Disclosure-be123c?style=flat-square)

**Author:** MD.Munna ([MR-R00TX](https://github.com/MR-R00TX)) · **Company:** [Security Crown](https://seccrown.com)

</div>

---

## 📋 Overview

| | |
|---|---|
| **Room** | SQ1 – The Unwinnable Game |
| **Category** | Web Exploitation · Linux Privilege Escalation |
| **Difficulty** | 🔴 Hard |
| **Status** | ✅ Completed — Root obtained |

**The Unwinnable Game** is a multi-stage challenge chaining client-side trust issues, cryptographic verification weaknesses, OS command injection, credential discovery, lateral movement, and privilege escalation. The goal: exploit the app, land an initial foothold, pivot to another user, and escalate to root.

## 🧬 Attack Chain

```mermaid
graph TD
    A[🌐 Client-Side JavaScript Analysis] --> B[🔑 HMAC Secret Disclosure]
    B --> C[🎯 Score Forgery]
    C --> D[🔓 Vault Access]
    D --> E[💉 OS Command Injection]
    E --> F[🐚 Reverse Shell]
    F --> G[🗝️ Credential Discovery]
    G --> H[👤 Operator Account]
    H --> I[⚙️ Maintenance Runner Abuse]
    I --> J[👑 Root Access]

    style A fill:#1e293b,stroke:#00ff41,color:#fff
    style B fill:#1e293b,stroke:#00ff41,color:#fff
    style C fill:#1e293b,stroke:#00ff41,color:#fff
    style D fill:#1e293b,stroke:#00ff41,color:#fff
    style E fill:#450a0a,stroke:#ff003c,color:#fff
    style F fill:#450a0a,stroke:#ff003c,color:#fff
    style G fill:#1e293b,stroke:#f59e0b,color:#fff
    style H fill:#1e293b,stroke:#f59e0b,color:#fff
    style I fill:#052e16,stroke:#00c853,color:#fff
    style J fill:#052e16,stroke:#ffd700,color:#fff
```

---

## 🔎 1. Initial Reconnaissance

Set the target variables:

```bash
export TARGET="10.81.168.32"
export PORT="31337"
```

Confirm the web application is reachable:

```bash
curl -i http://$TARGET:$PORT/
```

Review the page source and enumerate available static resources.

---

## 🧩 2. Client-Side JavaScript Analysis

The app's game logic runs client-side — always worth a close read.

```bash
curl -sS http://$TARGET:$PORT/static/game.js -o game.js
cat game.js
```

Hunt for anything crypto- or scoring-related:

```bash
grep -niE 'hmac|secret|score|signature|vault|api' game.js
```

**💥 Finding:** an HMAC secret hard-coded in the client bundle:

```
yeti-loves-round-numbers
```

> 🧠 **Why this matters:** Anything shipped to the browser is attacker-visible. If the server trusts a signature produced with a secret the client can read, that signature is no longer a trust boundary — it's decorative.

---

## 🎯 3. Forging the Game Score

With the HMAC secret in hand, the target shifts to the score-verification endpoint:

```
POST /api/score
```

A forged score, signed with the leaked secret, produces a signature the server accepts as legitimate — unlocking access to the protected vault.

> ⚠️ **Lesson:** Server-side authorization must never rely on a secret that also lives in client-side code.

---

## 🔐 4. Accessing the Vault

The forged score grants entry to:

```
/vault
```

Inside, a recovery feature exposes another endpoint:

```
/api/recover
```

…which turns out to be the next weak link in the chain.

---

## 💉 5. OS Command Injection → Reverse Shell

`/api/recover` passes attacker-controlled input straight into a system command — a textbook **OS command injection**.

**Start a listener:**

```bash
nc -lvnp 4444
```

**Trigger the callback** (attacker IP used in this engagement):

```
192.168.135.2
```

A successful injection returns a reverse shell — initial foothold achieved.

**Stabilize the shell:**

```bash
python3 -c 'import pty; pty.spawn("/bin/bash")'
```

**Baseline enumeration:**

```bash
whoami
id
hostname
uname -a
```

---

## 🗝️ 6. Credential Discovery

Digging through the filesystem turns up:

```
notes/keygen.py
```

This script contains **deterministic password-generation logic** — the same "recipe" is reused every time, making the resulting password fully predictable.

> ⚠️ **Lesson:** Deterministic or reused credential-generation schemes are a gift to attackers.

---

## 👤 7. Lateral Movement — Operator

Reproducing the keygen's logic yields valid credentials for:

```
operator
```

```bash
whoami
id
```

Access confirmed — the attack chain now has a foothold on a more privileged account.

---

## 👑 8. Privilege Escalation — Root

Enumeration around the **operator** account surfaces a maintenance runner with unsafe execution behavior. Abusing it leads directly to root.

```bash
whoami
```

```
root
```

```bash
id
```

**🏁 Root access confirmed.**

---

## 🚩 9. Flags

<details>
<summary><strong>Click to reveal flag format (values redacted)</strong></summary>

```
THM{never_trust_a_client_XXXXXXXXXXXXXXX}
THM{the_stream_XXXXXXXXXXXX}
THM{the_key_was_hiding_XXXXXXXXXXXXXXX}
THM{same_recipe_XXXXXXXXXXXXXXX}
THM{the_yeti_XXXXXXXXXXXXXXX}
```

</details>

> 🔒 Flags are intentionally redacted in line with TryHackMe's writeup policy — solve the room to get the real values.

---

## 🛡️ 10. Lessons Learned

| # | Takeaway |
|:-:|---|
| 1 | Never store sensitive secrets in client-side JavaScript. |
| 2 | Never trust client-controlled scores or authorization data. |
| 3 | Implement cryptographic verification securely, server-side only. |
| 4 | Never pass untrusted input directly into OS commands. |
| 5 | Avoid predictable / deterministic password-generation schemes. |
| 6 | Lock down privileged automation and maintenance scripts. |
| 7 | Apply least-privilege principles to every service account. |

---

## ✅ Conclusion

**SQ1: The Unwinnable Game** is a tightly designed chain from a throwaway-looking client-side game mechanic all the way to root — covering secret disclosure, forged trust, command injection, credential reuse, and privilege escalation along the way.

<div align="center">

**🏆 Root access achieved — all five flags recovered.**

</div>

---

<div align="center">

**Author:** MD.Munna — **MR-R00TX** · he/him
🛡️ Cybersecurity Researcher & Pentester · ⚡ Co-Founder & CTO @ [Security Crown](https://seccrown.com)

[![GitHub](https://img.shields.io/badge/GitHub-MR--R00TX-181717?style=for-the-badge&logo=github)](https://github.com/MR-R00TX)
[![TryHackMe](https://img.shields.io/badge/TryHackMe-MR.R00TX-212C42?style=for-the-badge&logo=tryhackme&logoColor=white)](https://tryhackme.com/p/MR.R00TX)

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:00ff41,50:0a1a0a,100:000000&height=90&section=footer" width="100%" alt=""/>

</div>
