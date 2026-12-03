# Incident 04 - Suspicious PowerShell

## Summary

On December 2, 2026, the controlled `soc-windows` endpoint generated a
PowerShell process event containing `-EncodedCommand`. Sysmon recorded the
process, and Wazuh raised rule `92057` at level 12. The visible event also
shows a child `whoami.exe` process. This demonstrates telemetry and detection
for this lab command, not malicious execution or a general detection rate.

The screenshots were reviewed on December 3. Times below are dashboard
display times; their time zone is not established by the images.

## Evidence

The Wazuh Threat Hunting query filtered `soc-windows` events whose
`data.win.eventdata.commandLine` contained `EncodedCommand`. It returned two
hits in the selected 24-hour range: a generic process-creation event under
rule `67027` and a higher-severity alert under rule `92057`, both displayed
at 19:27:49 on December 2.

![PowerShell query and two Wazuh events](images/incident-04/01-wazuh-query.png)

The event details show the PowerShell command line beginning with
`-NoProfile -EncodedCommand`, the `soc-windows` agent, and the executable
path. Another Sysmon process event shows `whoami.exe` with this PowerShell
process as its parent. The full decoded script is not established by these
screenshots.

![Encoded PowerShell command in event details](images/incident-04/02-encoded-command.png)

Rule `92057` describes a PowerShell process executing a Base64-encoded
command. Wazuh labels it with MITRE ATT&CK `T1059.001` and level 12.

![Wazuh detection rule and MITRE mapping](images/incident-04/03-detection-rule.png)

## Assessment and limits

The endpoint-to-Wazuh path worked for this controlled test, and the alert is
visible in Threat Hunting. Encoded PowerShell is a detection clue, not proof
of compromise. The exact test command, its decoded content, the rule XML,
and a repeatable procedure are not archived here. No claim is made about
coverage of other PowerShell behaviors or false-positive rates.
