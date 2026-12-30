# Official references used for the corrected learning content

## MITRE ATT&CK Enterprise

- Enterprise Tactics: https://attack.mitre.org/tactics/
- TA0005 Stealth: https://attack.mitre.org/tactics/TA0005/
- TA0112 Defense Impairment: https://attack.mitre.org/tactics/TA0112/
- T1134 Access Token Manipulation: https://attack.mitre.org/techniques/T1134/
- T1134.005 SID-History Injection: https://attack.mitre.org/techniques/T1134/005/
- T1098.007 Additional Local or Domain Groups: https://attack.mitre.org/techniques/T1098/007/
- T1484.001 Group Policy Modification: https://attack.mitre.org/techniques/T1484/001/
- T1484.002 Trust Modification: https://attack.mitre.org/techniques/T1484/002/
- T1548.003 Sudo and Sudo Caching (Linux/macOS): https://attack.mitre.org/techniques/T1548/003/
- Detection Strategy DET0136 (SID-History): https://attack.mitre.org/detectionstrategies/DET0136/
- Detection Strategy DET0310 (group membership): https://attack.mitre.org/detectionstrategies/DET0310/
- Detection Strategy DET0305 (GPO modification): https://attack.mitre.org/detectionstrategies/DET0305/

## Microsoft Windows Security Auditing and Sysmon

- Windows Security Auditing: https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/basic-audit-logon-events
- Event 4624: https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4624
- Event 4625: https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4625
- Event 4672: https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4672
- Event 4688: https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4688
- Event 4720: https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4720
- Event 4728: https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4728
- Event 4732: https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4732
- Event 4771: https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4771
- Event 4776: https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4776
- Event 5136: https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-5136
- Sysmon documentation: https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon

Always verify event availability, audit subcategory, SACL, Windows edition/version and Sysmon configuration in the actual environment before relying on a missing or present event.
