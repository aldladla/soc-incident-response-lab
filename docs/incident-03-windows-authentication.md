# Incident 03 - Windows Failed-Logon Correlation

## Summary

On December 2, 2026, the `soc-windows` Wazuh agent (`10.77.0.40`) reported
failed Windows logons. Individual alerts under rule `60122` led to one
level-10 alert from my custom rule `100101`. The event source was `127.0.0.1`:
this exercise tested local Windows authentication telemetry.

Times below are transcribed as displayed in the dashboard; its time zone is
not shown in the saved images.

## Observed Sequence

The Threat Hunting query was:

```text
agent.name: "soc-windows" AND (rule.id: "60122" OR rule.id: "100101")
```

The resulting table displayed seven hits in the selected range: six individual
failed-logon alerts and one correlated alert. The sequence relevant to the
correlated alert was:

| Dashboard time, December 2 | Rule | Observed event |
| --- | ---: | --- |
| 15:55:32.488 | `60122` | Failed logon |
| 15:55:34.306 | `60122` | Failed logon |
| 15:55:36.752 | `100101` | Multiple failed Windows logins |
| 15:55:46.605 | `60122` | Another failed logon |

The correlated alert appeared 4.264 seconds after the first listed failure.

![Individual and correlated Windows authentication alerts](images/incident-03/03-correlation-timeline.png)

## Rule and Event Details

I added this group to `/var/ossec/etc/rules/local_rules.xml` on `SOC-Wazuh`:

```xml
<group name="windows,authentication_failed,">
  <rule id="100101" level="10" frequency="3" timeframe="60">
    <if_matched_sid>60122</if_matched_sid>
    <same_field>win.eventdata.targetUserName</same_field>
    <description>Multiple failed Windows login</description>
    <mitre>
      <id>T1110.001</id>
    </mitre>
  </rule>
</group>
```

The rule uses frequency `3`, a 60-second window, and
`win.eventdata.targetUserName` to group the `60122` alerts. The
[rule XML](../guest-config/wazuh/windows-auth-correlation.xml) is a
transcription of the custom group visible in the terminal view below. The
default SSH example above it in that screenshot is not part of this rule.

![Rule 100101 in local_rules.xml](images/incident-03/04-rule-source.png)

The correlated alert detail displayed:

| Field | Observed value |
| --- | --- |
| Agent | `soc-windows` |
| Rule ID | `100101` |
| Rule level | 10 |
| Rule frequency | 3 |
| MITRE ATT&CK | `T1110.001` - Password Guessing |
| Description | Multiple failed Windows login |

![Custom correlation rule detail](images/incident-03/01-custom-rule-details.png)

An individual authentication event displayed agent IP `10.77.0.40`, source
address `127.0.0.1`, logon type `2`, status `0xc000006d`, and substatus
`0xc000006a`. These are the fields visible in the selected screenshot; the
target username is not visible there.

![Windows authentication event fields](images/incident-03/02-authentication-event.png)

## Analyst takeaway

The rule grouped repeated failures for one account instead of making the
analyst inspect each `4625` event separately. For triage, I would check the
target username, logon type, source address, and whether a successful logon
followed. Here the source address and logon type identify a local test; the
saved evidence does not include a later successful logon or the full test
procedure.
