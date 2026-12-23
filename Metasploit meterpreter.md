# Tryhackme

# TryHackMe: Metasploit: Meterpreter

**Date:** 23-12-2026
**Room Link:** [https://tryhackme.com/room/meterpreter](https://tryhackme.com/room/meterpreter)

**Category:** Exploitation Basics / Post-Exploitation & In-Memory Payloads

---

## 🎯 Summary

Taking a deep dive into **Meterpreter**, Metasploit's advanced in-memory payload, exploring its different platform flavors, core navigation and system commands, post-exploitation capabilities (process migration, credential dumping, privilege checks), and completing a hands-on post-exploitation challenge.

---

## 🔑 Key Concepts & Notes

1. **Meterpreter:** An advanced, dynamically extensible payload that runs entirely in memory via DLL injection (leaving minimal footprint on disk) and communicates over encrypted channels.
2. **Meterpreter Flavors:** Choosing the right payload flavor based on the target environment and protocol constraints—such as `windows/x64/meterpreter/reverse_tcp`, `reverse_http`, `reverse_https`, `linux/x86/meterpreter`, `php/meterpreter`, `java/meterpreter`, or `android/meterpreter`.
3. **Core, System & File Commands:** Using built-in Meterpreter commands to inspect system info (`sysinfo`), check current privileges (`getuid`), navigate files (`ls`, `cd`, `cat`, `download`, `upload`), and drop into a standard OS shell (`shell`).
4. **Post-Exploitation Techniques:** Moving stealthily between processes (`ps` and `migrate`), dumping password hashes (`hashdump`), searching for sensitive files (`search`), and elevating privileges (`getsystem`) or loading extensions like `kiwi` (Mimikatz).

---

## 🛠️ Commands, Modules & Actions

| Command / Feature | Syntax / Example | Description (কাজের বিবরণ) |
| --- | --- | --- |
| System & User Info | `sysinfo` / `getuid` | Displays target OS/architecture details and current user privileges |
| Process List & Migrate | `ps` / `migrate <PID>` | Lists running processes and migrates Meterpreter into another process |
| File Operations | `download file` / `upload file` | Transfers files between the target machine and the attacker system |
| Search Files | `search -f *.txt` | Searches the target filesystem for specific filenames or extensions |
| Dump Password Hashes | `hashdump` | Extracts local SAM password hashes (requires elevated/SYSTEM privileges) |
| Escalate Privileges | `getsystem` | Attempts automated privilege escalation techniques to gain SYSTEM |
| Load Extensions | `load kiwi` | Loads Mimikatz-based tools for credential and ticket extraction |
| Spawn OS Shell | `shell` | Drops from the Meterpreter prompt into a standard target command shell |
| Background Session | `background` (or `Ctrl + Z`) | Sends the active Meterpreter session to the background |

---

## 🚩 Flag / Lab Solution Notes

- **Task 1 (Introduction to Meterpreter):** Read the room overview introducing how Meterpreter operates in memory without writing files directly to disk.
- **Task 2 (Meterpreter Flavors):**
    - Explored the different Meterpreter payload flavors (TCP, HTTP, HTTPS, PHP, Python, Windows, Linux, Android) and how to pick the right one for a target.
- **Task 3 (Meterpreter Commands):**
    - Reviewed core commands, file system commands, networking commands (`ifconfig`/`ipconfig`, `netstat`), and system commands (`ps`, `getuid`, `sysinfo`).
- **Task 4 (Post-Exploitation with Meterpreter):**
    - Practiced migrating into stable processes (`migrate`), dumping hashes with `hashdump`, using `search` to locate artifacts, and running `load kiwi` / post modules.
- **Task 5 (Post-Exploitation Challenge):**
    - Exploited the target machine, established a Meterpreter session, enumerated processes/users/files, elevated or migrated privileges as needed, and retrieved the final flag.

---

## 💡 What I Learned

- How Meterpreter operates purely in memory using reflective DLL injection to evade basic disk-based detection.
- Selecting the appropriate Meterpreter payload flavor based on the target OS and allowed outbound protocols.
- Performing effective post-exploitation tasks like process migration (`migrate`), file searching, hash dumping (`hashdump`), and managing sessions inside Metasploit.