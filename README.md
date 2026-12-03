# SOC Incident Response Lab

A practical Security Operations Center lab built in VirtualBox to develop
hands-on experience with endpoint monitoring, alert triage, log correlation,
incident investigation, and security hardening.

The environment contains an event-generation system, monitored Linux and Windows
endpoints, and a Wazuh SIEM platform. The lab VMs communicate over a dedicated
VirtualBox internal network. The Wazuh VM also has outbound NAT access for updates and
threat intelligence, so that VM is not fully isolated from external networks.

## Project Objectives

- Build a small but functional SOC monitoring environment.
- Understand how endpoint activity becomes a SIEM alert.
- Practice investigating authentication-related security events.
- Map observed activity to the MITRE ATT&CK framework.
- Document evidence, findings, and recommended remediation.
- Maintain a safe environment for repeatable attack-and-defense exercises.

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
    A["Wazuh Agent"]
    W["SOC-Wazuh<br/>10.77.0.30"]
    X["SOC-Windows<br/>10.77.0.40"]
    D["Analyst Dashboard"]

    K -->|"Controlled SSH activity"| T
    T -->|"System and authentication logs"| A
    A -->|"Event forwarding"| W
    X -->|"Windows Security events"| W
    W -->|"Alerts and correlation"| D
```

All four virtual machines use the VirtualBox Internal Network `soc-lab`.
Only `SOC-Wazuh` has a second, outbound NAT adapter. The NAT adapter has no
VirtualBox port forwarding; outbound connections may still reach other networks.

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

## Attack Vectors and Detection Coverage

The table separates scenarios documented with evidence in this repository from
future exercises. The Windows authentication evidence was added in December 2026.

| Attack vector or use case | Security risk | Detection source | MITRE ATT&CK | Status |
| --- | --- | --- | --- | --- |
| Repeated SSH password attempts | Credential guessing against a remote service | `sshd`, PAM, Wazuh correlation | `T1110 — Brute Force` | Completed |
| Automated containment of SSH brute force | Continued access attempts after detection | Wazuh Active Response and endpoint firewall | Response to `T1110` | Completed |
| Repeated failed Windows logons | Password guessing on a Windows endpoint | Windows Security event 4625 and Wazuh custom rule `100101` | `T1110.001 — Password Guessing` | Documented controlled test |
| Access with valid SSH credentials | Unauthorized remote access using a compromised account | `sshd`, authentication logs | `T1078 — Valid Accounts`, `T1021.004 — SSH` | Planned |
| Unauthorized system file changes | Persistence or configuration tampering | Wazuh File Integrity Monitoring | Mapping will be validated during the exercise | Planned |
| Suspicious shell activity | Post-authentication command execution | Linux audit and endpoint logs | Mapping will be validated during the exercise | Planned |

## Completed Scenario: SSH Authentication Failures

The first scenario generated exactly 12 failed SSH login attempts from
`SOC-Kali` against the `soc-test` account on `SOC-Target`.

### Event Flow

1. Kali initiated controlled SSH authentication attempts.
2. The Ubuntu target recorded the failures through `sshd` and PAM.
3. The Wazuh agent forwarded the endpoint events to the manager.
4. Wazuh created individual authentication alerts and a correlated
   brute-force alert.
5. The events were filtered and reviewed in the Wazuh dashboard.
6. The investigation confirmed that no login attempt was successful.

### Detection Results

| Rule | Level | Detection |
| --- | ---: | --- |
| `5760` | 5 | SSH authentication failed |
| `5551` | 10 | Multiple PAM authentication failures in a short period |
| `5763` | 10 | SSH brute-force activity detected |

The 12 attempts appeared as 11 events under rule `5760` and one correlated
event under rule `5763`.

```text
11 × rule 5760 + 1 × rule 5763 = 12 authentication attempts
```

### Investigation Findings

| Field | Observed value |
| --- | --- |
| Source | `SOC-Kali`, `10.77.0.10` |
| Destination | `SOC-Target`, `10.77.0.20` |
| Target account | `soc-test` |
| Service | SSH |
| Authentication attempts | 12 |
| Successful authentication | No |
| Assessment | True positive generated by an authorized simulation |

![Wazuh rule 5763 alert](docs/images/incident-01/06-rule-5763-dashboard.png)

The detailed analysis and supporting screenshots are available in the
[incident report](docs/incident-report.md).

## Completed Scenario: Automated SSH Containment

The second scenario extended the SSH detection with a time-limited Wazuh
Active Response. When rule `5763` detected brute-force activity, the
`firewall-drop` action blocked `10.77.0.10` on the monitored endpoint for 180
seconds.

| Stage | Rule | Result |
| --- | ---: | --- |
| Detection | `5763` | SSH brute-force activity identified |
| Containment | `651` | Source host blocked by `firewall-drop` |
| Recovery | `652` | Source host automatically unblocked |

During containment, ICMP traffic had 100% packet loss and SSH/22 timed out.
After the timeout, ICMP and SSH connectivity returned without manual firewall
changes.

![Wazuh automated response lifecycle](docs/images/incident-02/07-full-response-lifecycle.png)

The configuration, validation steps, and response analysis are documented in
the [Active Response report](docs/incident-response-02.md).

## Completed Scenario: Windows Authentication Correlation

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

The discussion also reported PowerShell/Sysmon, Defender/EICAR, and vulnerability
management exercises. Their supporting screenshots and configuration were not
present in the reviewed chat, so they are not claimed as verified outcomes here.

## Skills Demonstrated

- VirtualBox network segmentation and virtual machine configuration.
- Linux static network configuration and basic SSH hardening.
- Host firewall configuration with UFW.
- Wazuh agent enrollment and endpoint monitoring.
- Windows failed-logon triage and custom-rule correlation.
- SIEM filtering, alert triage, and event correlation.
- Rule-driven containment with Wazuh Active Response.
- Verification of temporary firewall enforcement and automatic rollback.
- Interpretation of SSH and PAM authentication telemetry.
- MITRE ATT&CK mapping and incident documentation.
- Evidence collection and validation of investigation findings.

## Repository Structure

```text
README.md                      Project overview and results
docs/setup.md                  Lab configuration overview
docs/incident-report.md        Analysis of the first detection scenario
docs/incident-response-02.md   Automated response validation report
docs/incident-03-windows-authentication.md   Windows logon correlation report
docs/images/                   Selected Wazuh evidence
guest-config/                  Network configuration used inside the VMs
scenarios/                     Controlled test procedures
scripts/                       Host-side helper scripts and usage notes
```

## Reproducing the Lab

1. Review the [setup documentation](docs/setup.md).
2. Create the lab VMs and connect their `soc-lab` internal adapters. Wazuh may
   also use a separate outbound NAT adapter as described in the setup guide.
3. Apply the guest network configurations from `guest-config/`.
4. Confirm that only `SOC-Wazuh` has a default route through NAT; the other lab
   VMs have no external network adapter.
5. Start the endpoint VM for the chosen scenario and verify its Wazuh agent is active.
6. Take baseline snapshots before generating test activity.
7. Follow the
   [SSH authentication failure scenario](scenarios/01-ssh-auth-failures/README.md).
8. Review the additional safety requirements before running the
   [SSH Active Response scenario](scenarios/02-ssh-active-response/README.md).

The scripts in `scripts/` are documented helper tools. They do not replace the
manual setup and verification steps.

## Safety and Authorization

The event-generation script is intentionally restricted to source
`10.77.0.10` and destination `10.77.0.20`. It stops when a default route is
detected and performs exactly 12 attempts. These safeguards should not be
removed.

All activity documented in this repository was performed against systems owned
and controlled by the lab operator. The scripts and scenarios must not be used
against external or unauthorized systems.

## Planned Improvements

- Replace any remaining default credentials with unique passwords.
- Configure SSH key-based authentication.
- Disable SSH password authentication.
- Repeat the authentication scenario after hardening and compare the alerts.
- Add a Wazuh File Integrity Monitoring scenario.
- Add a controlled valid-account detection scenario.
- Test Active Response allowlisting and false-positive handling.
- Create a concise incident-response checklist for future investigations.
