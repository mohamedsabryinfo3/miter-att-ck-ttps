# Content audit and corrections applied

## Confirmed fixes

1. Removed duplicate presentation of Event ID 5136 within the TA0004 log map. It now appears once under Active Directory Attribute Changes. Repeated 5136 records in actual Windows logs can still be legitimate (for example, Value Deleted and Value Added linked by Correlation ID).
2. Made evidence limitations event-specific. The limitations for 4672, 4728, 4732, 4720, 5136, etc. are no longer copied across every event in a grouped card.
3. Corrected the source namespace: Windows Security 4688 = process creation; Sysmon Event ID 1 = Process Create. There is no “Sysmon 4688”.
4. Separated 4662 (Directory Service Access) from 4663 (object access such as file/registry) and from 5140/5145 (network shares).
5. Corrected the meanings of 4720 (account created), 4722 (account enabled), 4728 (member added to security-enabled global group), and 4732 (member added to security-enabled local group).
6. Clarified 4719 as System Audit Policy changed; it is not a generic Group Policy Object modification event.
7. Clarified 4771 as Kerberos pre-authentication failure and 4776 as NTLM credential validation (success or failure).
8. Clarified that 4672 records special privileges assigned to a new logon session; it does not prove that the privileges were used or exploited.
9. Clarified 5136 requirements (Directory Service Changes auditing and suitable SACL), fields to inspect, and possible old/new value event pairs.
10. Added high-value ATT&CK supplemental references: T1134.005 SID-History Injection, T1098.007 Additional Local or Domain Groups, T1484.002 Trust Modification, and T1548.003 Sudo and Sudo Caching (Linux/macOS only).
11. Added missing procedure/investigation explanations for Defense Impairment techniques.
12. Added event source/provider/channel and logging prerequisites to the event library; repeated Event ID numbers are not treated as globally unique across providers.

## Scope and validation

- 15 Enterprise tactics.
- 39 unique core technique IDs (40 tactic-technique associations) selected for SOC learning.
- 66 selected core sub-technique IDs (additional references are separately labelled).
- Event ID references are validated against the project's event catalogue; UI integrity checks verify technique links and remove duplicate TA0004 log-map IDs.
- This is a curated learning project, not a complete copy of the ATT&CK Enterprise matrix.
