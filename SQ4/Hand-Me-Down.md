<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:000000,50:0a1a0a,100:00ff41&height=160&section=header&text=SQ4%3A%20Hand-Me-Down&fontSize=34&fontColor=00ff41&animation=fadeIn&fontAlignY=38&desc=TryHackMe%20Advent%20of%20Cyber%202026%20%7C%20Side%20Quest%20Writeup&descAlignY=60&descColor=ffffff" width="100%" alt="SQ4: Hand-Me-Down"/>

![Platform](https://img.shields.io/badge/Platform-TryHackMe-e60000?style=for-the-badge&logo=tryhackme&logoColor=white)
![OS](https://img.shields.io/badge/Environment-Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white)
![Status](https://img.shields.io/badge/Status-Investigation%20Completed%20%7C%20SYSTEM%20Verification%20Pending-f59e0b?style=for-the-badge)

![WinInternals](https://img.shields.io/badge/-Windows%20Internals-2563eb?style=flat-square)
![Forensics](https://img.shields.io/badge/-Digital%20Forensics-7c3aed?style=flat-square)
![PrivEsc](https://img.shields.io/badge/-Privilege%20Escalation-be123c?style=flat-square)
![Handles](https://img.shields.io/badge/-Handle%20Inheritance-d97706?style=flat-square)

**Author:** MD.Munna ([MR-R00TX](https://github.com/MR-R00TX)) · **Company:** [Security Crown](https://seccrown.com)

</div>

---

> ⚠️ **Status note:** This writeup documents a working investigation. The licence-key value, the full handle-duplication PoC, and the final SYSTEM/root verification were **not captured** during this run and are marked clearly below rather than filled in with assumed values.

## 📋 Overview

| | |
|---|---|
| **Challenge** | SQ4 – Hand-Me-Down |
| **Category** | Windows Internals · Digital Forensics · Privilege Escalation |
| **Environment** | Windows jump box via RDP |
| **Access** | Standard user → target: `NT AUTHORITY\SYSTEM` |
| **Status** | 🟡 Investigation completed — final SYSTEM step unverified |

**Hand-Me-Down** chains crash-dump analysis, Windows service enumeration, a writable log directory, and inherited process handles into a privilege-escalation path targeting a `svchost.exe`-spawned tray application.

## 🧬 Attack Chain

```mermaid
graph TD
    A[🖥️ RDP – Standard User] --> B[🧠 Crash Dump Analysis]
    B --> C[🔑 Licence Key Recovery]
    C --> D[⚙️ Windows Service Analysis]
    D --> E[📁 Writable Logs Directory]
    E --> F[🐞 Tray App '/debug' Mode]
    F --> G[🔗 Inherited SYSTEM Handle]
    G --> H[🧬 Handle Duplication]
    H --> I[🎭 Parent Process Spoofing]
    I --> J[👑 NT AUTHORITY SYSTEM]

    style A fill:#1e293b,stroke:#00ff41,color:#fff
    style B fill:#1e293b,stroke:#00ff41,color:#fff
    style C fill:#1e293b,stroke:#f59e0b,color:#fff
    style D fill:#1e293b,stroke:#00ff41,color:#fff
    style E fill:#1e293b,stroke:#00ff41,color:#fff
    style F fill:#450a0a,stroke:#ff003c,color:#fff
    style G fill:#450a0a,stroke:#ff003c,color:#fff
    style H fill:#3f2d00,stroke:#f59e0b,color:#fff
    style I fill:#3f2d00,stroke:#f59e0b,color:#fff
    style J fill:#1f1f1f,stroke:#9ca3af,color:#9ca3af,stroke-dasharray: 5 5
```

<sub>🟡 Dashed node = step not yet fully verified in this run.</sub>

---

## 🔎 1. Initial Environment

Access was provided via RDP to an isolated Windows jump box, pre-loaded with:

- WinDbg
- Sysinternals
- System Informer
- Windows debugging utilities

**Baseline enumeration:**

```cmd
whoami
whoami /priv
hostname
```

---

## 🧠 2. Crash Dump Analysis — Licence Key Recovery

The first objective was recovering a hidden licence key from a crash dump. Crash dumps routinely leak strings from process memory — including configuration values and secrets.

Extract printable strings with Sysinternals:

```cmd
strings64.exe -n 6 -u memory.dmp > dump_strings.txt
```

Search for the licence indicator:

```cmd
findstr /i "TDHA LICENCE KEY" dump_strings.txt
```

**Finding:** the marker `TDHA_LICENCE_KEY` was located in the dump — confirming licence data was present in memory.

> 🔒 **Licence key value:** not captured in this run — pending re-verification before publishing the actual value.

---

## ⚙️ 3. Windows Service Investigation

Enumerate installed services:

```cmd
sc query state= all
```

Query the relevant one:

```cmd
sc qc TimberlineDHS
```

**Finding:**

| Property | Value |
|---|---|
| Service | `TimberlineDHS` |
| DLL | `TimberlineHealthCore.dll` |

This mapped out the application's architecture and pointed toward its user-facing tray component.

---

## 📁 4. Writable Logs Directory

A writable logs directory was identified under the application's install path. Dropping a file named:

```text
TDHADEBUG.log
```

...was found to change the Timberline Health application's runtime behavior — enabling a debug code path.

---

## 🐞 5. Debug Mode — Process Investigation

With the debug log in place, the tray app launched with a `/debug` argument, spawned under `svchost.exe`.

**Confirmed process info (System Informer):**

| Property | Value |
|---|---|
| Process | `TimberlineHealthTray.exe` |
| PID | `4064` |
| Parent PID | `2420` |
| Parent process | `svchost.exe` |
| Argument | `/debug` |

**🔑 Key discovery:** the tray process carried an **inherited handle** referencing its privileged parent — a direct lead for privilege escalation.

---

## 🔗 6. Windows Handle Investigation

Windows handles reference kernel objects, and child processes can inherit handles from a parent — sometimes with access rights far beyond what the child should have.

**Steps in System Informer:**

1. Locate `TimberlineHealthTray.exe`.
2. Open **Properties → Handles**.
3. Find the handle referencing parent `svchost.exe`.
4. Check the granted access rights.

**Confirmed findings:**

| Property | Value |
|---|---|
| Parent PID | `2420` |
| Parent process | `svchost.exe` |
| Handle | `0x300` |
| Access rights | **Full Control** |

This Full Control handle on a privileged `svchost.exe` process is the core of the privilege-escalation opportunity.

---

## 🧬 7. Handle Duplication & Parent Process Spoofing

The intended exploitation path:

- Duplicate the existing handle to the privileged parent process.
- Use the duplicated handle as a reference for process creation.
- Configure a new process to spoof `svchost.exe` as its parent.
- Launch the new process so it inherits the security context of the privileged parent.

> 🧠 **Important distinction:** parent-process spoofing by itself does **not** grant SYSTEM. The outcome depends entirely on the access rights of the duplicated handle and how `CreateProcess`-style APIs resolve the security context at creation time.

> 🔒 **Status:** the exploitation path was identified and the handle's Full Control access was confirmed, but the **working PoC code and its successful execution output were not preserved** in this run.

---

## 👑 8. SYSTEM Verification — Pending

Expected verification once exploitation succeeds:

```cmd
whoami
```

**Expected result:**

```text
nt authority\system
```

```cmd
whoami /all
```

**Target artifact:**

```text
C:\Users\Administrator\Desktop\root.txt
```

> 🟡 **This step is not yet verified.** The final SYSTEM shell and root flag require a re-run with the handle-duplication PoC captured before this section can be marked complete.

---

## 🛡️ 9. Lessons Learned

| # | Takeaway |
|:-:|---|
| 1 | Crash dumps can leak sensitive application data from memory. |
| 2 | Windows services expose architecture details worth enumerating. |
| 3 | A writable log directory can flip an application into a different, riskier code path. |
| 4 | Child processes can inherit handles from their parent — sometimes with excessive rights. |
| 5 | Handle access rights (e.g. Full Control) matter more than the handle's mere existence. |
| 6 | Handle duplication can turn an inherited handle into a privilege-escalation primitive. |
| 7 | Parent-process spoofing must be evaluated separately from token/security-context privileges. |
| 8 | SYSTEM-level access claims need a verified security-context check, not assumption. |

---

## ✅ Conclusion

**SQ4: Hand-Me-Down** shows how an application's own debugging convenience — a writable log path flipping on a `/debug` mode — can expose an inherited, over-privileged process handle. The investigation traced the full path from crash-dump analysis to a Full Control handle on `svchost.exe`, which is the designed route to SYSTEM.

<div align="center">

**🟡 Investigation documented — final SYSTEM/root verification pending re-run.**

</div>

---

<div align="center">

**Author:** MD.Munna — **MR-R00TX** · he/him
🛡️ Cybersecurity Researcher & Pentester · ⚡ Co-Founder & CTO @ [Security Crown](https://seccrown.com)

[![GitHub](https://img.shields.io/badge/GitHub-MR--R00TX-181717?style=for-the-badge&logo=github)](https://github.com/MR-R00TX)
[![TryHackMe](https://img.shields.io/badge/TryHackMe-MR.R00TX-212C42?style=for-the-badge&logo=tryhackme&logoColor=white)](https://tryhackme.com/p/MR.R00TX)

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:00ff41,50:0a1a0a,100:000000&height=90&section=footer" width="100%" alt=""/>

</div>
