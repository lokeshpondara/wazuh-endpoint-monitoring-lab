# Investigation Notes — Wazuh Lab

## Alert triage workflow
1. Review alert: rule, severity, agent, timestamp.
2. Identify user/host/source IP.
3. Correlate logons, process creation (PID, parent PID, command line).
4. Check process lineage and file path.
5. Classify true positive / benign / false positive.
6. Escalate confirmed suspicious activity to L2 with evidence and timeline.

## MITRE ATT&CK mapping practiced
- T1110 Brute Force
- T1078 Valid Accounts
- Credential Access, Persistence basics
