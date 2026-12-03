# Incident 04 - Suspicious PowerShell

## Summary

On December 2, 2026, `soc-windows` ran an encoded PowerShell command.
Sysmon recorded the process, and Wazuh raised rule `92057` at level 12.
The child process was `whoami.exe`.

Times below are dashboard display times.

## Evidence

The Wazuh Threat Hunting query filtered `soc-windows` events whose
`data.win.eventdata.commandLine` contained `EncodedCommand`. It returned two
hits in the selected 24-hour range: a generic process-creation event under
rule `67027` and a higher-severity alert under rule `92057`, both displayed
at 19:27:49 on December 2.

![PowerShell query and two Wazuh events](images/incident-04/01-wazuh-query.png)

The saved parent command line contains this invocation:

```powershell
powershell.exe -NoProfile -EncodedCommand dwBoAG8AYQBtAGkA
```

PowerShell decodes the Base64 argument as UTF-16LE text: `whoami`. The
Sysmon process details show `whoami.exe` as a child of PowerShell, confirming
that the command ran in the test. The complete executable path and other
process fields are visible in the event details.

![Encoded PowerShell command in event details](images/incident-04/02-encoded-command.png)

Rule `92057` describes a PowerShell process executing a Base64-encoded
command. Wazuh labels it with MITRE ATT&CK `T1059.001` and level 12.

![Wazuh detection rule and MITRE mapping](images/incident-04/03-detection-rule.png)

## Analyst takeaway

The encoded command triggered a specific alert while the underlying Sysmon
event preserved the parent and child process relationship. I would decode
the command, inspect its child processes, and compare the action with the
user's expected work before escalating. In this case the decoded action was
`whoami`; the useful result is the detection path and process context, not a
malware finding. A repeatable test script and the Wazuh rule's source XML
are still absent from the repo.
