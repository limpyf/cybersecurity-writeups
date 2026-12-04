# <Machine / Room Name> — <Platform>

| | |
|---|---|
| **Platform** | TryHackMe / Hack The Box (retired) / PortSwigger |
| **Link** | [<Name>](<url>) |
| **Difficulty** | Easy / Medium / Hard |
| **Topics** | <e.g. SMB, web, privesc via SUID> |
| **MITRE ATT&CK** | <T1190, T1068, ...> |
| **Date** | YYYY-MM-DD |
| **Tools** | <nmap, gobuster, Burp, linpeas, ...> |

> No flags, passwords or answer values are published here. This writeup documents methodology, attack and defensive takeaways.
> <If I used someone else's writeup for a hint, note it here and say for which step.>

---

## Summary

2–3 sentences: what the target was, the attack path in one line, the main lesson.

## Reconnaissance

- nmap scan and what it showed (ports, services, versions)
```
<command>
```
- What looked interesting and why

## Initial Access

- Vulnerability: what it is and why it exists
- How I exploited it (commands/requests without answer values)
```
<command / request>
```

## Privilege Escalation

- How I enumerated (manual checks, linpeas/winpeas)
- Misconfiguration or vulnerability used and how I got root/admin

## What It Looks Like in Logs

For each attack step: which log source (auth.log, web server access log, Windows Security, Sysmon, firewall, IDS), which event IDs / fields, what the traces look like.

| Attack step | Log source | What you would see |
|---|---|---|
| Port scan | firewall / IDS | |
| Initial access | | |
| Privesc | | |

## Detection & Defense

- **Fix**: patch, config change, least privilege
- **Detection rule idea**: SIEM query, Sigma or Suricata rule
```
<detection query / rule>
```

## MITRE ATT&CK Mapping

| Tactic | Technique | ID | Step |
|---|---|---|---|
| | | Txxxx | |

## What I Learned

3–5 points: new techniques, where I got stuck and how I got out, what I'd do differently.

## References

- Documentation, articles, CVEs, tools used
