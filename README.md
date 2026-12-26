# Wazuh Endpoint Security Monitoring Lab

Hands-on SOC lab by **Lokesh Pondara** — Wazuh endpoint monitoring implemented on my own Windows system to practice SOC Analyst L1 alert triage and investigation.

## Objective
Monitor endpoint security events, investigate authentication failures and suspicious process activity, and understand how a SIEM/XDR platform surfaces alerts for a SOC analyst.

## Lab Setup
- **Platform:** Windows endpoint with Wazuh agent
- **Manager:** Wazuh manager/dashboard for alert collection and visualisation
- **Telemetry:** Windows Event Logs, authentication events, process creation telemetry (process name/ID, parent PID, command line)

## What I Practiced
- Installed and enrolled the Wazuh agent and verified agent-manager communication
- Monitored authentication failures and investigated repeated failed logins
- Reviewed suspicious-activity alerts and correlated them with process telemetry
- Traced process trees using process ID, parent PID and command-line arguments
- Triaged alerts by severity and decided escalation vs. false positive

## Investigation Workflow
1. Review alert in Wazuh dashboard (rule, severity, agent, timestamp)
2. Identify affected user/host and source of the event
3. Correlate with surrounding events (logons, process creation, network activity)
4. Check process lineage: parent process, command line, file path
5. Classify: true positive / false positive / needs escalation
6. Document findings with evidence

## Key Concepts
- SIEM alert triage and prioritisation
- Windows authentication event analysis
- Endpoint telemetry and process lineage
- MITRE ATT&CK mapping of observed behaviour
- Escalation criteria for SOC L1 → L2

## Skills Demonstrated
`Wazuh` · `SIEM` · `Alert Triage` · `Windows Event Logs` · `Endpoint Monitoring` · `MITRE ATT&CK`

## Author
Lokesh Pondara — SOC Analyst L1 (Hyderabad)
Portfolio: https://lokeshpondara.github.io · LinkedIn: https://linkedin.com/in/lokesh-pondara-274914257
