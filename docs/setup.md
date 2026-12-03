# Lab Setup

## Host System

- Windows 11
- 16 GB RAM
- Oracle VirtualBox 7.2.6
- Hyper-V and VBS disabled to provide native VT-x access

Baseline virtual machine resources:

| VM | vCPU | RAM |
| --- | ---: | ---: |
| Wazuh | 4 | 8192 MB |
| Target | 2 | 2048 MB |
| Kali | 2 | 2048 MB |

Because the host has 16 GB of RAM, only two virtual machines are normally
started at the same time. For the complete scenario, a temporary
`7168 + 1536 + 1536 MB` profile was used while available host memory was
monitored before each VM was started.

## Network Topology

The lab interfaces use the following VirtualBox configuration:

```text
SOC-Wazuh adapter 1: NAT (guest eth1)
SOC-Wazuh adapter 2: Internal Network soc-lab (guest eth0)
Other lab VMs: Internal Network soc-lab; no NAT adapter
```

The internal interfaces have no gateway. `SOC-Wazuh` obtains its default route
and DNS through DHCP on `eth1`; the other lab VMs have no default route.
The guest's interface names do not follow the VirtualBox adapter numbers;
check MAC addresses before changing an adapter assignment. NAT permits outbound
connections, including to reachable private networks, unless separately filtered.

## Ubuntu Target

Ubuntu Server 26.04 was installed from an ISO image with the following
configuration:

- Static address `10.77.0.20/24`
- OpenSSH Server enabled
- Root login disabled with `PermitRootLogin no`
- UFW permits TCP/22 only from `10.77.0.0/24`
- Wazuh agent 4.14.6 connected to manager `10.77.0.30`

The Netplan file is available at
[`guest-config/target/01-netplan.yaml`](../guest-config/target/01-netplan.yaml).

## Wazuh Server

The Wazuh 4.14.6 official OVA was used. The appliance was assigned
`10.77.0.30/24` and provides the Wazuh manager, indexer, dashboard, and
Filebeat services.

Its network configuration is stored in
[`guest-config/wazuh/20-eth0.network`](../guest-config/wazuh/20-eth0.network)
and [`guest-config/wazuh/21-eth1.network`](../guest-config/wazuh/21-eth1.network).
`eth0` remains on the `soc-lab` internal network; `eth1` uses VirtualBox NAT
with DHCP for outbound access.

## Kali Linux

Kali uses the static address `10.77.0.10/24` and has no default route. The
controlled test script is stored at:

```text
guest-config/kali/simulate-ssh-failures.sh
```

The script validates the exact source and destination, generates 12 attempts,
and exits automatically.

## Windows Endpoint

`SOC-Windows` uses the `soc-lab` internal network at `10.77.0.40` and has no
NAT adapter. Its Wazuh agent was observed as Active on the manager after the
network correction. The December 2026 failed-logon exercise and its evidence
are documented in [Incident 03](incident-03-windows-authentication.md).
