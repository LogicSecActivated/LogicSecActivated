# 👋 Welcome to LogicSecActivated

**Offensive Security Researcher | Red Team Tool Developer**

---

## 🚀 About Me

Passionate about adversary simulation, malware R&D, and custom C2 engineering.  
Deep expertise in Windows internals, telemetry evasion, in‑memory execution, and stealthy implant development for enterprise perimeter testing.

- 🔭 Currently diving deeper into kernel‑mode bypass techniques  
- 🌱 Always researching new EDR/AV evasion primitives  
- 👯 Open to collaborating on offensive security tooling  
- 💬 Ask me about **C2 architectures**, **shellcode loaders**, and **Windows internals**

---

## 🛠️ Technical Skills

### Offensive Tradecraft
- Adversary Simulation & Emulation  
- EDR/AV Evasion (Indirect Syscalls, HWBP+VEH, call‑stack spoofing)  
- Custom C2 Architecture & Protocol Design  
- In‑Memory Execution & Process Injection  
- Lateral Movement (WinRM/WMI, SMB, RPC)  
- Credential Access (DPAPI, browser vaults)  
- DLL Sideloading / Proxying

### Engineering & APIs
- **Languages:** Modern C++ (C++17), C, PowerShell  
- **APIs:** Win32 API, Native API (NTDLL), http.sys, Winsock  
- **I/O:** Asynchronous I/O, SMB Named Pipes, HTTP/S  
- **Cloud APIs:** Dropbox, Microsoft Graph

### Security Tools
- LogicSec C2 | Adaptix C2 | Cobalt Strike (BOF dev)  
- Metasploit | Sysinternals | x64dbg | Wazuh

---

## 📂 Highlighted Projects

### [LogicSec C2 Framework](https://github.com/LogicSecActivated/LogicSecC2)
*Custom C2 with asynchronous TeamServer & hot-loadable PSX Modules*

- Windows `http.sys` API for listener registration  
- Child‑scope execution engine with [ScriptBlock] sandboxing  
- Modular "PowerShell Extensions" (PSXs) for in‑memory execution  
- UI‑based payload builder (Raw PS1, IEX cradles, Base64 EncodedCommand)  
- Variable basic obfuscation support

### [LogicSecCMD](https://github.com/LogicSecActivated/LogicSecCMD)
*In‑Process command interpreter for process creation telemetry elimination*

- Custom lexer & recursive AST parser  
- Multithreaded anonymous pipe executor (`|`, `&&`, `||`, `2>&1`, grouping)  
- No `cmd.exe` spawning → eliminates Sysmon EID 1 alerts  
- In‑process Windows discovery utilities (whoami, tasklist, netstat, ipconfig, etc.)  
- `PROC_THREAD_ATTRIBUTE_HANDLE_LIST` for secure external fallback execution

---

> *"The only way to truly understand a system is to break it – then build it back stronger."*

---

*Maintained by [LogicSecActivated](https://github.com/LogicSecActivated)*
