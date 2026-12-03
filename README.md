# SOC Incident Response Lab

**A four-VM Wazuh lab that follows security events from endpoint telemetry to
investigation and a timed response.** Built with VirtualBox, Linux, and Windows
to practice SOC analysis on systems controlled by the lab operator.

[Results](#results-at-a-glance) · [Investigations](#documented-investigations) ·
[Architecture](#lab-architecture) · [Setup](docs/setup.md)

## Results at a glance

| Investigation | Observed result | Evidence |
| --- | --- | --- |
| SSH authentication | 12 controlled failures produced individual alerts and a level-10 brute-force alert (`5763`). | [Incident 01](docs/incident-report.md) |
| Automated containment | Wazuh logged a block (`651`) and automatic unblock (`652`); the observed interval was about 182 seconds. | [Incident 02](docs/incident-response-02.md) |
| Windows authentication | Local failed logons produced individual alerts (`60122`) and one level-10 correlation alert (`100101`). | [Incident 03](docs/incident-03-windows-authentication.md) |
| Suspicious PowerShell | A controlled `-EncodedCommand` test produced a Sysmon event and a level-12 Wazuh alert (`92057`). | [Incident 04](docs/incident-04-suspicious-powershell.md) |
| Antivirus telemetry | Defender reported the harmless EICAR test file; Wazuh displayed the event and a quarantine action. | [Incident 07](docs/incident-07-malware-detection.md) |
| Vulnerability inventory | Wazuh displayed package-to-CVE matches for both the Linux target and Windows endpoint. | [Incident 08](docs/incident-08-vulnerability-management.md) |

**Featured evidence — the full Active Response lifecycle:** detection, block,
and unblock appear together in the Wazuh dashboard.

![Wazuh detection, automatic block, and unblock](docs/images/incident-02/07-full-response-lifecycle.png)

These are controlled lab tests, not observations of an external intrusion.

## Lab Architecture

| Virtual machine | Role | IP address |
| --- | --- | --- |
| `SOC-Kali` | Controlled security testing and event generation | `10.77.0.10` |
| `SOC-Target` | Monitored Ubuntu Server and SSH service | `10.77.0.20` |
| `SOC-Wazuh` | SIEM manager, indexer, dashboard, and log analysis | `10.77.0.30` |
| `SOC-Windows` | Monitored Windows endpoint and authentication events | `10.77.0.40` |

```mermaid
flowchart LR
    K["SOC-Kali<br/>10.77.0.10"]
    T["SOC-Target<br/>10.77.0.20"]
    LA["Linux Wazuh agent"]
    WA["Windows Wazuh agent"]
    W["SOC-Wazuh<br/>10.77.0.30"]
    X["SOC-Windows<br/>10.77.0.40"]
    D["Analyst Dashboard"]

    K -->|"Controlled SSH activity"| T
    T -->|"System and SSH logs"| LA
    LA -->|"Events"| W
    X -->|"Windows Security events"| WA
    X -->|"Sysmon and Defender events"| WA
    WA -->|"Events"| W
    W -->|"Alerts and correlation"| D
```

All four virtual machines use the VirtualBox Internal Network `soc-lab`.
Only `SOC-Wazuh` has outbound NAT on `eth1`; `eth0` stays on `soc-lab`.
There is no VirtualBox port forwarding. NAT can still reach other networks
outbound, so the Wazuh VM is not fully isolated.

## Security Controls

The environment was configured with the following controls:

- Static IP addressing on the dedicated `10.77.0.0/24` lab subnet.
- VirtualBox internal network `soc-lab` for communication between lab VMs.
- A separate NAT adapter on `SOC-Wazuh` for outbound traffic, without port forwarding.
- UFW permits SSH access only from the internal lab subnet.
- Direct SSH root login is disabled on the Ubuntu target.
- Wazuh agents forward endpoint telemetry from the monitored lab VMs.
- Baseline snapshots allow the environment to be restored after testing.
- VM startup is controlled to account for the host's 16 GB RAM limit.

## Documented investigations

Each case links to its evidence and limitations. The summaries below describe
what was observed in the lab, not a general detection guarantee.

### 01 · SSH authentication failures

`SOC-Kali` generated exactly 12 failed SSH logons against `SOC-Target`. Wazuh
recorded 11 individual alerts under rule `5760` and one correlated brute-force
alert under rule `5763` (level 10). No successful authentication was observed
in that test. [Read the investigation and view the evidence](docs/incident-report.md).

### 02 · Automated SSH containment

The second scenario extended the SSH detection with a time-limited Wazuh
Active Response. When rule `5763` detected brute-force activity, the
`firewall-drop` action blocked `10.77.0.10` on the monitored endpoint for 180
seconds.

The dashboard recorded the block under rule `651` and the automatic unblock
under rule `652`. During containment, ICMP traffic had 100% packet loss and
SSH/22 timed out; both recovered without a manual firewall change. The observed
block interval was about 182 seconds. [Read the response report and view the
evidence](docs/incident-response-02.md).

### 03 · Windows authentication correlation

On December 2, 2026, the `soc-windows` agent reported repeated failed Windows
logons. Wazuh displayed individual alerts under rule `60122` and one correlated
alert under custom rule `100101` (level 10, frequency 3). The observed sequence
contains failures at 15:55:32.488 and 15:55:34.306, followed by the correlated
alert at 15:55:36.752. These are dashboard display times; their time zone is
not established by the screenshots.

![Windows failed-logon alerts and correlated rule](docs/images/incident-03/03-correlation-timeline.png)

The underlying event details show source address `127.0.0.1` and logon type 2,
so this evidence describes a local controlled test, not a remote intrusion.
The [Windows authentication report](docs/incident-03-windows-authentication.md)
records the fields, rule metadata, screenshots, and limits of the finding.

### 04 · Suspicious PowerShell

A controlled PowerShell command with `-EncodedCommand` appeared in the
`soc-windows` Sysmon telemetry. Wazuh showed a generic process event and a
level-12 alert under rule `92057`, mapped to MITRE ATT&CK `T1059.001`.
The [PowerShell report](docs/incident-04-suspicious-powershell.md) includes
the query, event details, and limits; the screenshots do not prove malicious
intent or establish the decoded script.

### 07 · Defender and EICAR detection

The Windows endpoint generated a **harmless EICAR antivirus test**. Defender
recorded the file path, Wazuh ingested the event, and a separate event showed
the `Quarantine` action. The [antivirus report](docs/incident-07-malware-detection.md)
documents the observed fields. It is not evidence that the lab captured or
executed real malware.

### 08 · Vulnerability inventory

Wazuh's Vulnerability Detection inventory listed package-to-CVE matches for
both `soc-target` and `soc-windows`. The
[vulnerability report](docs/incident-08-vulnerability-management.md) shows
selected package versions, a CVE detail view, and the limits of inventory
matching. No remediation or exploitability validation is claimed.

## What this project demonstrates

- Collecting Linux and Windows authentication telemetry with Wazuh agents.
- Correlating related alerts into an incident timeline and checking the
  underlying event fields before drawing a conclusion.
- Validating both the enforcement and the automatic rollback of a timed
  endpoint response.
- Keeping the test network and its outbound NAT path explicit in the lab design.
- Tracing Windows process and antivirus events from the endpoint into Wazuh.
- Reviewing vulnerability inventory without treating every CVE match as a
  confirmed exploitable exposure.

## Explore the repository

| Resource | What it contains |
| --- | --- |
| [Lab setup](docs/setup.md) | VM roles, network configuration, and addressing |
| [SSH detection report](docs/incident-report.md) | Authentication evidence and rule analysis |
| [Active Response report](docs/incident-response-02.md) | Block, recovery, and connectivity checks |
| [Windows authentication report](docs/incident-03-windows-authentication.md) | Custom-rule evidence and its limits |
| [PowerShell report](docs/incident-04-suspicious-powershell.md) | Sysmon process event and encoded-command alert |
| [Antivirus report](docs/incident-07-malware-detection.md) | Defender and EICAR test evidence |
| [Vulnerability report](docs/incident-08-vulnerability-management.md) | Linux and Windows CVE inventory evidence |
| [Screenshots](docs/images/) | Selected Wazuh evidence organized by investigation |
| [Scenario procedures](scenarios/) | Controlled SSH test instructions |
| [Guest configuration](guest-config/) | Network files used inside the VMs |

## Reproduce safely

1. Follow the [setup guide](docs/setup.md) and take baseline snapshots.
2. Verify the endpoint agent for the chosen scenario. Only `SOC-Wazuh` should
   have the outbound NAT route described in the setup guide.
3. Use the bounded [SSH authentication test](scenarios/01-ssh-auth-failures/README.md).
4. Review the extra safeguards before the
   [Active Response test](scenarios/02-ssh-active-response/README.md).

The helper scripts in [`scripts/`](scripts/) do not replace the manual checks.

## Safety and Authorization

The event-generation script is intentionally restricted to source
`10.77.0.10` and destination `10.77.0.20`. It stops when a default route is
detected and performs exactly 12 attempts. These safeguards should not be
removed.

All activity documented in this repository was performed against systems owned
and controlled by the lab operator. The scripts and scenarios must not be used
against external or unauthorized systems.

## Next evidence to add

- Archive the exact XML for Windows rule `100101` and a repeatable test procedure.
- Archive the exact PowerShell test command, rule XML, and repeatable procedure.
- Record the complete Defender/EICAR event timeline and exact Wazuh rule IDs.
- Validate selected CVE matches against installed packages and document
  prioritization and remediation decisions.
- Test Active Response allowlisting and false-positive handling, then compare
  alerts after SSH hardening.
