# SOC Incident Response Lab

I built a four-VM lab to follow security events from an endpoint to a Wazuh
alert, investigate the underlying log, and test a timed response. The lab
combines Ubuntu, Windows 11, Sysmon, Defender, and Wazuh on a private
VirtualBox network. **All scenarios below are controlled exercises on systems
owned by the lab operator; they are not records of an external intrusion.**

## Technologies

Wazuh · Sysmon · Windows 11 · Microsoft Defender Antivirus · Ubuntu ·
Kali Linux · VirtualBox · MITRE ATT&CK

## Lab Architecture

| VM | Role | Lab IP |
| --- | --- | --- |
| `SOC-Kali` | Generates bounded test activity | `10.77.0.10` |
| `SOC-Target` | Ubuntu SSH target with Wazuh agent | `10.77.0.20` |
| `SOC-Wazuh` | Manager, indexer, dashboard | `10.77.0.30` |
| `SOC-Windows` | Windows endpoint with Sysmon, Defender, and Wazuh agent | `10.77.0.40` |

```mermaid
flowchart LR
    K["SOC-Kali"] -->|"SSH test"| T["SOC-Target"]
    T -->|"Linux logs"| W["SOC-Wazuh"]
    X["SOC-Windows"] -->|"Security, Sysmon, Defender events"| W
    W --> D["Wazuh dashboard"]
```

The VMs communicate over VirtualBox Internal Network `soc-lab`
(`10.77.0.0/24`). Only `SOC-Wazuh` has a second, outbound NAT adapter;
there is no port forwarding. [Network setup](docs/setup.md).

I kept event generation inside this subnet. The SSH script checks both
addresses and stops if Kali has a default route. The Ubuntu target rejects
direct root SSH logins; its firewall permits SSH from the lab subnet.
Baseline VM snapshots provide a way to restore the test environment.

## Security Scenarios

| # | Scenario | What I observed | Report |
| --- | --- | --- | --- |
| 01 | SSH Brute Force | Twelve failed logons produced individual alerts and one level-10 correlation alert (`5763`). | [Investigation](docs/incident-report.md) |
| 02 | Automated Active Response | Wazuh blocked the test IP (`651`) and unblocked it (`652`) about 182 seconds later. | [Investigation](docs/incident-response-02.md) |
| 03 | Windows Authentication | Failed local logons triggered my rule `100101` at level 10. | [Investigation](docs/incident-03-windows-authentication.md) |
| 04 | Suspicious PowerShell | Sysmon recorded an encoded `whoami` command; Wazuh raised rule `92057` at level 12. | [Investigation](docs/incident-04-suspicious-powershell.md) |
| 05 | Malware Detection | Defender detected the harmless EICAR test file, and Wazuh received the quarantine event. | [Investigation](docs/incident-05-malware-detection.md) |
| 06 | Vulnerability Management | Wazuh matched endpoint inventory to CVEs; a separate BitLocker check found protection off on Windows. | [Investigation](docs/incident-06-vulnerability-management.md) |

For each scenario I started with the endpoint event, found its Wazuh alert,
and checked the fields that explain the rule: source and username for logons,
parent and child process for PowerShell, Defender action for EICAR, and
package version for a CVE match. I kept the original screenshots beside the
case reports so the conclusion can be checked against the event.

## Key Results

- **Response time:** the measured block started 1.024 seconds after the SSH
  alert and ended about 182 seconds later. ICMP and SSH failed during the
  block and recovered after the automatic unblock.
- **Custom detection:** rule `100101` correlates three Windows failed-logon
  alerts for the same username within 60 seconds. The
  [rule XML](guest-config/wazuh/windows-auth-correlation.xml) is transcribed
  from the saved terminal view.
  In the recorded exercise, individual failures appeared at 15:55:32.488
  and 15:55:34.306, followed by the level-10 correlation at 15:55:36.752.
  The source address was `127.0.0.1`, which helped classify the test as a
  local logon sequence.
- **Endpoint visibility:** Sysmon and Defender events from `SOC-Windows`
  reached the same Wazuh dashboard used for Linux authentication events.
  The PowerShell query returned a process event (`67027`) and an encoded
  command alert (`92057`); decoding the argument yielded `whoami`.
  Defender then provided separate detection and quarantine records for
  the EICAR test file at `C:\Users\Public\eicar.com`.
- **Inventory review:** the vulnerability dashboard showed a general
  865-hit view with visible `soc-target` rows, plus a separate Windows CVE
  entry. That number is not a verified Linux-only count.
  The Windows detail listed `CVE-2026-45585` with CVSS 3.1 base score `6.8`;
  I treated it as a lead for package and configuration review.
- **Configuration finding:** BitLocker on the Windows OS volume reported
  `100.0%` encrypted but `Protection Off` and `Key Protectors: None Found`.
  I recorded this separately from CVE matches because it needs a different
  verification and remediation path.

| SSH response event | Dashboard time | Rule |
| --- | --- | ---: |
| Correlated detection | 21:53:13.393 | `5763` |
| Firewall block | 21:53:14.417 | `651` |
| Automatic unblock | 21:56:16.320 | `652` |

**Detection → block → unblock** in Wazuh:

![SSH detection and full Active Response lifecycle](docs/images/incident-02/07-full-response-lifecycle.png)

**Encoded PowerShell command** in Threat Hunting:

![PowerShell process and Wazuh alert](docs/images/incident-04/01-wazuh-query.png)

**CVE detail** from the Windows inventory:

![Windows vulnerability detail](docs/images/incident-06/03-cve-details.png)

## Skills Developed

| Skill | Applied in this lab |
| --- | --- |
| SIEM and log analysis | Traced Linux and Windows endpoint events into Wazuh |
| Detection engineering | Wrote rule `100101` with a time window and same-user correlation |
| Threat hunting | Queried Wazuh by agent, rule ID, and PowerShell command line |
| Endpoint investigation | Compared Sysmon process ancestry with Defender actions |
| Incident response | Checked the block and automatic rollback of `firewall-drop` |
| Vulnerability management | Reviewed package versions, CVE details, and BitLocker state |
| MITRE ATT&CK | Mapped password guessing and PowerShell execution alerts |

## Setup & Documentation

| Resource | Contents |
| --- | --- |
| [Lab setup](docs/setup.md) | VM roles, network configuration, and addressing |
| [Rule `100101`](guest-config/wazuh/windows-auth-correlation.xml) | Custom failed-logon correlation XML |
| [SSH test](scenarios/01-ssh-auth-failures/README.md) | Bounded event generation |
| [Active Response test](scenarios/02-ssh-active-response/README.md) | Timed block and recovery procedure |
| [Windows authentication](docs/incident-03-windows-authentication.md) | Event timeline and custom rule |
| [PowerShell investigation](docs/incident-04-suspicious-powershell.md) | Encoded command and Sysmon process chain |
| [Defender investigation](docs/incident-05-malware-detection.md) | EICAR detection and quarantine event |
| [Vulnerability review](docs/incident-06-vulnerability-management.md) | CVE inventory and BitLocker check |
| [Screenshots](docs/images/) | Evidence grouped by scenario |

The SSH test script is restricted to source `10.77.0.10` and destination
`10.77.0.20`; it stops if it detects a default route. Review the
[setup guide](docs/setup.md) before reproducing a scenario.

The reports identify what still needs direct verification: a complete
Defender action timeline, repeatable PowerShell and EICAR procedures, and
package-level review of selected CVEs. No additional scenario is needed to
make those checks.
