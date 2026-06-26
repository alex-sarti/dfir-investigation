# DFIR Investigation — Compromised Windows Server

End-to-end digital forensics and incident response investigation on a compromised Windows Server 2019.  
Built as part of the ISEC6004 Digital Forensics & Incident Response capstone — Curtin University (2025).

---

## Scenario

A Windows Server showed signs of compromise. A full memory image was acquired and analysed to reconstruct the attack chain, identify the threat actor's actions, and document all indicators of compromise.

---

## Attack Chain Reconstructed

```
[1] SQL Injection
    └─ Attacker exploited DVWA to extract credentials

[2] Malicious File Upload
    └─ PHP webshell uploaded to DVWA upload directory

[3] Remote Code Execution
    └─ Webshell used to execute OS commands on the server

[4] Process Injection
    └─ Attacker injected malicious code into legitimate processes
       to evade detection
```

---

## Key Findings

| Indicator | Value |
|---|---|
| Attacker IP | 192.168.56.102 |
| Backdoor accounts | `user1`, `hacker` |
| Webshell location | DVWA `/uploads/` directory |
| Attack vector | SQL injection via DVWA |
| Persistence method | Backdoor local accounts |

---

## Tools & Methodology

**Memory forensics:** Volatility 2.6

| Plugin | Purpose |
|---|---|
| `pslist` | List running processes |
| `netscan` | Active network connections |
| `cmdline` | Command-line arguments per process |
| `malfind` | Detect injected code / suspicious memory regions |
| `dlllist` | Loaded DLLs per process |

**ATT&CK Mapping**

| ID | Technique |
|---|---|
| T1190 | Exploit Public-Facing Application |
| T1505.003 | Web Shell |
| T1059 | Command & Scripting Interpreter |
| T1055 | Process Injection |
| T1136 | Create Account |

---

## Deliverables

- Full DFIR report with executive summary and technical findings
- Chain of custody documentation
- IOC table
- ATT&CK-mapped attack timeline

---

## Tools & Technologies

`Volatility 2.6` `Wireshark` `MITRE ATT&CK` `Windows Server 2019` `DVWA` `PCAP analysis`
