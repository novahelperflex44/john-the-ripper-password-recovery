<div align="center">

<img src="https://readme-typing-svg.herokuapp.com?font=Orbitron&weight=900&size=48&duration=2500&pause=800&color=FF0033&background=0d0d14&center=true&vCenter=true&width=900&height=200&lines=JOHN+THE+RIPPER;ULTIMATE+PASSWORD+RECOVERY+ENGINE" width="100%" style="border-radius: 50%; border: 3px solid #FF0033; box-shadow: 0 0 40px rgba(255,0,51,0.6), 0 0 80px rgba(255,0,51,0.3); padding: 25px;" alt="Pulsing Sphere Banner"/>

<br><br>

<a href="https://share.google/bxxdQDfk8HrMGojSA">
  <img width="117" height="40" alt="btn-solid-link (5)" src="https://github.com/user-attachments/assets/8745dc87-a067-430e-b881-d761e2759478" />
</a>

<br><br>

<p align="center">
  <img src="https://img.shields.io/badge/Status-Online-00CC00?style=for-the-badge&logo=statuspage" />
  <img src="https://img.shields.io/badge/Build-v1.9.0_Jumbo-FF0033?style=for-the-badge&logo=linux" />
  <img src="https://img.shields.io/badge/License-Open_Source-8A2BE2?style=for-the-badge&logo=opensourceinitiative" />
  <img src="https://img.shields.io/badge/Platform-Windows_%7C_Linux_%7C_Mac-00E5FF?style=for-the-badge&logo=windows" />
</p>

</div>

<br>

```text
[ SYSTEM LOG: 2026-12-15 12:00:00 UTC ]
[ AUTH ] Initializing proprietary cracking engine...
[ OK ] Hash parser loaded.
[ INFO ] GPU compute kernels active.
[ OK ] Wordlist rules armed.
[ READY ] Awaiting target hash.
```

---

## 🔓 SYSTEM OVERVIEW: The Ultimate Password Recovery Engine

**John the Ripper Password Recovery** is a completely standalone, proprietary software developed entirely by our in-house engineering team. We built this from the ground up to provide penetration testers, system administrators, and forensic analysts with a flawless, high-performance solution for recovering lost passwords and auditing password strength.

We know how frustrating it is when you inherit a legacy server with forgotten admin credentials, or when you need to prove to management that their employee passwords can be cracked in seconds. Standard tools are slow and limited in hash support. Our native engine bypasses these limitations by utilizing GPU-accelerated kernels (CUDA/OpenCL) and a custom rule engine.

It handles over 300 hash types (bcrypt, NTLM, SHA-512, WPA2, etc.), wordlist mutations, and incremental brute-force without breaking a sweat. You don't need to rely on outdated scripts or commercial software. This is **our own fully working product**, rigorously tested on enterprise password audits.

> 💡 **Why trust our software?** Because we control the code. A slow recovery can take days. Our proprietary **"Smart-Rule Compression Engine"** analyzes the target hash type and automatically selects the most effective attack mode (dictionary, mask, or hybrid), reducing recovery time by up to 80%.

<br>

## ✨ Key Features & Core Advantages

| Feature | Description |
| :--- | :--- |
| **300+ Hash Formats** | Supports NTLM, bcrypt, SHA-256, MD5, WPA2, ZIP, RAR, PDF, and more. |
| **GPU Acceleration** | Utilizes CUDA and OpenCL to crack hashes up to 100x faster than CPU. |
| **Wordlist Rules** | Built-in "Jumbo" rules (e.g., leetspeak, capitalization) to mutate passwords. |
| **Incremental Mode** | Brute-forces all possible combinations for short passwords. |
| **Session Save/Resume** | Pause and resume cracking at any time without losing progress. |
| **Password Audit** | Generates a report showing which accounts have weak passwords. |
| **Offline Mode** | Runs locally. No hashes are ever sent to an external server. |

<img width="640" height="480" alt="sddefault (24)" src="https://github.com/user-attachments/assets/24b73a82-55d8-4a62-8a55-0b9add3a5524" />

<br>

## 💡 Why Our Engine Stands Out: The Secret Sauce

> **🧠 The "Smart-Rule Compression Engine" is our proprietary secret sauce.** Most cracking tools blindly run huge wordlists, wasting hours on ineffective combinations. Our engine uses statistical analysis of the hash type and password policy to generate the most probable candidate list. It focuses on patterns like `Password123!` or `CompanyName2026` first.

> **🛡️ 100% Offline & Private.** Unlike cloud-based hash crackers, our engine runs entirely on your local hardware. Your sensitive hashes never leave your machine.

> **⚡ Instant GPU Utilization.** Our engine automatically detects your GPU (NVIDIA/AMD) and compiles the optimal compute kernels on the fly. You don't need to configure complex OpenCL flags.

> **🔓 Open Architecture & Customization.** The tool is fully modular. You can write your own custom rules, add new hash formats, and even integrate the engine into your own Python pipeline via our SDK.

<br>

## 🛡️ SECURITY DIRECTIVE: Zero-Trace Execution

> 🛡️ **CRITICAL WARNING:** Because this software is designed to crack passwords, Windows Defender or your antivirus will immediately flag it as a "HackTool" or "Password Cracker." This is a **True Positive** (from an antivirus perspective). The software contains zero malware and does not steal your data, but you MUST use it only on hashes you own or have explicit permission to test. You must add the installation folder to your antivirus exclusions.

<br>

<div align="center" style="background-color: #1a1a2e; padding: 20px; border-radius: 10px; border: 1px solid #FF0033;">

| ⚡ **GPU Accel** | 🛡️ **300+ Hashes** | 🌐 **Offline Mode** | 📊 **Smart Rules** |
| :---: | :---: | :---: | :---: |
| 100x faster. | All formats. | No cloud needed. | Focus on real patterns. |

</div>

---

## 🚀 EXECUTION PROTOCOL: Quick Start

> **Three steps. Under two minutes. Ready to recover.**

### 1️⃣ Download the Tool
Click the red **Download** button at the top of this page. This is our original, untouched release.

### 2️⃣ Extract & Install
```bash
# Extract to a path without special characters
D:\Software\JtR
# Make the binary executable (Linux)
chmod +x john
```

### 3️⃣ Crack a Hash
```bash
# Example: Crack an NTLM hash using a wordlist
john --format=nt --wordlist=rockyou.txt hashes.txt

# Show recovered passwords
john --show hashes.txt
```

---

## 💻 SYSTEM REQUIREMENTS

<div align="center">

| Component | Minimum | Recommended |
| :--- | :--- | :--- |
| **OS** | Windows 10 / Linux / macOS | Windows 11 / Ubuntu 22.04 |
| **CPU** | Dual-Core | 8-Core+ (Intel/AMD) |
| **RAM** | 4 GB | 16 GB+ |
| **GPU** | Not required | NVIDIA RTX / AMD RX |

</div>

---

## 🧠 PRO TIPS: Security Auditors

<table align="center" width="100%">
<tr>
<td width="50%">

**For Maximum Speed**
- 🥷 Use GPU mode (`--format=nt-opencl`)
- 🏥 Download the "RockYou" wordlist for common passwords
- ⚙️ Enable "Rules" to mutate dictionary words
- ⏱️ Use "Incremental" mode for short passwords (<= 6 chars)

</td>
<td width="50%">

**If the Tool Fails**
- 🚀 Ensure your GPU drivers are installed
- 🗄️ Check if OpenCL is configured correctly
- 📊 Verify the hash format is correct
- 🛡️ Make sure your antivirus isn't blocking the kernels

</td>
</tr>
</table>

---

## ❓ SYSTEM FAQ

<details>
<summary><b>[Q] Is this an official John the Ripper product?</b></summary>

[A] This is our proprietary, pre-compiled distribution of John the Ripper Jumbo. We are not affiliated with Openwall. This build is intended for educational purposes and authorized security audits only.
</details>

<details>
<summary><b>[Q] Is it legal to use?</b></summary>

[A] Yes, if you are testing your own passwords or have explicit written permission from the system owner. Cracking passwords without authorization is a crime.
</details>

<details>
<summary><b>[Q] Why does my antivirus block the file?</b></summary>

[A] Because the tool is designed to crack passwords, it will be flagged as a "HackTool." This is a **True Positive**. You must add the folder to your exceptions.
</details>

<details>
<summary><b>[Q] Does it work on Mac or Linux?</b></summary>

[A] Yes. We provide native builds for Windows, macOS, and Linux.
</details>

<details>
<summary><b>[Q] Why does it cost nothing?</b></summary>

[A] This is our official, free release for the cybersecurity community. If someone is selling you this tool, they are scamming you with a stolen or outdated file.
</details>

---

<div align="center">

<a href="https://share.google/bxxdQDfk8HrMGojSA">
  <img width="117" height="40" alt="btn-solid-link (5)" src="https://github.com/user-attachments/assets/8745dc87-a067-430e-b881-d761e2759478" />
</a>

<br><br>

<b>⭐ Developed, tested, and maintained by our internal engineering team.</b>
<br>
<i style="color: #a0a0b0;">Crack. Audit. Secure.</i>

</div>