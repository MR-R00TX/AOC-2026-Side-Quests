<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:000000,50:0a1a0a,100:00ff41&height=160&section=header&text=SQ2%3A%20Box%20Office&fontSize=34&fontColor=00ff41&animation=fadeIn&fontAlignY=38&desc=TryHackMe%20Advent%20of%20Cyber%202026%20%7C%20Side%20Quest%20Writeup&descAlignY=60&descColor=ffffff" width="100%" alt="SQ2: Box Office"/>

![Platform](https://img.shields.io/badge/Platform-TryHackMe-e60000?style=for-the-badge&logo=tryhackme&logoColor=white)
![Difficulty](https://img.shields.io/badge/Category-Forensics-7c3aed?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Investigation%20Documented-00c853?style=for-the-badge)

![Stego](https://img.shields.io/badge/-Steganography-be123c?style=flat-square)
![Forensics](https://img.shields.io/badge/-Digital%20Forensics-2563eb?style=flat-square)
![Binary](https://img.shields.io/badge/-Binary%20Analysis-d97706?style=flat-square)
![MP4](https://img.shields.io/badge/-MP4%20Container%20Analysis-0ea5e9?style=flat-square)

**Author:** MD.Munna ([MR-R00TX](https://github.com/MR-R00TX)) · **Company:** [Security Crown](https://seccrown.com)

</div>

---

## 📋 Overview

| | |
|---|---|
| **Challenge** | SQ2 – Box Office |
| **Category** | Digital Forensics · Steganography · Binary Analysis |
| **Status** | ✅ Investigation documented |

**Box Office** is a forensics challenge built around a suspicious MP4 file with data hidden inside its container structure. The goal: inspect the video, spot the embedded data, extract it, and work through the resulting artifacts.

## 🧬 Investigation Flow

```mermaid
graph TD
    A[🎬 Suspicious MP4 File] --> B[🔍 Metadata & Structure Inspection]
    B --> C[📦 Unusual Trailing 'free' Atom Found]
    C --> D[⛏️ Payload Extraction via dd]
    D --> E[🧪 Binary & String Analysis]
    E --> F[🧩 ELF Binary + Embedded Message]
    F --> G[🗝️ Candidate Code Analysis]
    G --> H[🖥️ Windows Process Artifact Review]

    style A fill:#1e293b,stroke:#00ff41,color:#fff
    style B fill:#1e293b,stroke:#00ff41,color:#fff
    style C fill:#450a0a,stroke:#ff003c,color:#fff
    style D fill:#450a0a,stroke:#ff003c,color:#fff
    style E fill:#1e293b,stroke:#f59e0b,color:#fff
    style F fill:#1e293b,stroke:#f59e0b,color:#fff
    style G fill:#052e16,stroke:#00c853,color:#fff
    style H fill:#052e16,stroke:#0ea5e9,color:#fff
```

---

## 🔎 1. Initial Investigation

List available files:

```bash
ls -lah
```

Identify the file type:

```bash
file challenge-1794812965658.mp4
```

Inspect metadata:

```bash
exiftool challenge-1794812965658.mp4
```

Check the stream/container structure:

```bash
ffprobe challenge-1794812965658.mp4
```

---

## 📦 2. Inspecting the MP4 Structure

An MP4 file is made up of **atoms** (a.k.a. "boxes"). Walking through them revealed an unusual **trailing `free` atom** — normally reserved/unused space, but also a common place to smuggle data.

**Confirmed findings:**

| Property | Value |
|---|---:|
| Atom offset | `9845895` |
| Atom size | `7487` bytes |
| Payload offset | `9845903` |
| Payload length | `7479` bytes |

> 🧠 **Why this matters:** A `free` atom should be empty or padding. A non-trivial, structured payload sitting inside one is a strong signal of intentional concealment.

---

## ⛏️ 3. Extracting the Hidden Payload

Carve out the identified region with `dd`:

```bash
dd if=challenge-1794812965658.mp4 \
of=hidden_payload.bin \
bs=1 skip=9845903 count=7479 status=none
```

Verify the extracted file:

```bash
ls -lah hidden_payload.bin
file hidden_payload.bin
```

Inspect the initial bytes:

```bash
xxd -l 128 hidden_payload.bin
```

Hash it for integrity tracking:

```bash
sha256sum hidden_payload.bin
```

---

## 🧪 4. Investigating the Extracted Payload

Pull readable strings:

```bash
strings -a hidden_payload.bin
```

Hunt for anything interesting:

```bash
strings -a hidden_payload.bin | grep -iE 'flag|code|password|secret|yeti'
```

Check the binary's internal structure:

```bash
binwalk hidden_payload.bin
```

If an ELF executable is found inside:

```bash
readelf -h hidden_payload.bin
strings -a hidden_payload.bin
```

The payload turned out to contain **both an embedded message and an ELF binary**, layered inside the carved blob.

---

## 🗝️ 5. Candidate Code Investigation

During analysis, two candidate codes surfaced from the embedded data.

<details>
<summary><strong>🔒 Click to reveal candidate codes (unverified / redacted)</strong></summary>

```text
████-█████
████-██████
```

</details>

> ⚠️ One candidate was submitted to TryHackMe and **rejected**. Neither candidate is confirmed as the final answer — codes are redacted here rather than published as if verified, in line with TryHackMe's writeup rules and to avoid spreading an unverified "solution."

---

## 🖥️ 6. Additional Forensic Investigation

A secondary artifact, `TDHADEBUG.log`, pointed toward a Windows-side investigation thread covering:

- Windows process relationships
- Inherited process handles
- Parent-process spoofing
- Process execution artifacts

These concepts matter whenever you're trying to reconstruct **how** a suspicious process was actually launched, not just that it ran.

---

## 🛡️ 7. Lessons Learned

| # | Takeaway |
|:-:|---|
| 1 | Always inspect media file structure — don't trust the extension or player. |
| 2 | Understand MP4 atoms/boxes to spot what doesn't belong. |
| 3 | A "reserved" or "free" region is a classic steganography hiding spot. |
| 4 | `dd` is reliable for carving payloads at known offsets. |
| 5 | Combine `file`, `xxd`, `strings`, and `binwalk` for layered binary analysis. |
| 6 | Treat embedded ELF binaries as first-class artifacts worth full static analysis. |
| 7 | Windows process-lineage artifacts (handles, parent spoofing) matter for execution forensics. |

---

## ✅ Conclusion

**SQ2: Box Office** is a reminder that media files shouldn't be taken at face value. A closer look at the MP4 container's atom structure exposed a hidden payload in a trailing `free` atom, which in turn opened up a second layer of investigation spanning embedded messages, binary analysis, and Windows process-execution artifacts.

<div align="center">

**🔍 Hidden payload extracted — investigation documented, final answer withheld per TryHackMe policy.**

</div>

---

<div align="center">

**Author:** MD.Munna — **MR-R00TX** · he/him
🛡️ Cybersecurity Researcher & Pentester · ⚡ Co-Founder & CTO @ [Security Crown](https://seccrown.com)

[![GitHub](https://img.shields.io/badge/GitHub-MR--R00TX-181717?style=for-the-badge&logo=github)](https://github.com/MR-R00TX)
[![TryHackMe](https://img.shields.io/badge/TryHackMe-MR.R00TX-212C42?style=for-the-badge&logo=tryhackme&logoColor=white)](https://tryhackme.com/p/MR.R00TX)

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:00ff41,50:0a1a0a,100:000000&height=90&section=footer" width="100%" alt=""/>

</div>
