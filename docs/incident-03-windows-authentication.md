# Incident 03 - Windows Failed-Logon Correlation

## Summary

On December 2, 2026, the lab's `soc-windows` Wazuh agent (`10.77.0.40`)
reported failed Windows logons. The dashboard showed individual alerts under
rule `60122` and one correlated alert under custom rule `100101`. This was a
controlled lab observation. The event-detail screenshot records `127.0.0.1`
as the source address, so it does not demonstrate a remote attack.

The images below were selected from the December 3 documentation review.
Times are transcribed as displayed in the dashboard; the screenshots do not
establish a time zone.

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
The screenshot also contains three earlier `60122` events around 01:17; it
does not explain why those did not produce a visible `100101` alert.

![Individual and correlated Windows authentication alerts](images/incident-03/03-correlation-timeline.png)

## Rule and Event Details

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

## Assessment and Limits

The screenshots support a narrow result: Windows failed-logon telemetry reached
Wazuh and a level-10 correlation alert was generated during the observed test.
They do not show the exact XML definition of rule `100101`, its configured time
window, the complete test procedure, or a successful remote intrusion. Those
items need source configuration or additional evidence before the exercise can
be reproduced or extended into a broader detection claim.
