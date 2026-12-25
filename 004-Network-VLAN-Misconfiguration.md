# 004 — DHCP Connectivity Failure Caused by Switch VLAN Misconfiguration

> Simulated IT support training case. All systems, diagnostic results
> and authorization described below are fictional. Troubleshooting was
> performed through an AI-assisted interactive exercise, not on
> production equipment.

## Incident information

- Technician: Daniel Fregoso
- Date: December 24, 2026
- Workstation: OFFICE-PC03
- Switch: OFFICE-SW01, port 3
- Status: Resolved (simulation)
- Technical assessment: 90/100; documentation: 85/100 (informal training
  scores)

## Problem and impact

An employee reported inability to access websites, internal applications
and shared folders. Other workstations remained operational. The
incident disrupted the employee’s normal duties.

## Initial findings

Windows 11 Pro, Intel Ethernet Controller I219-V, active 1 Gbps Ethernet
link, automatic IPv4 and DNS configuration. `ipconfig /all` showed APIPA
address `169.254.87.42`, subnet mask `255.255.0.0`, and no default
gateway or DNS server. DHCP renewal timed out.

## Diagnostic procedures

| Test                                                                                 | Simulated result                                                                     | Conclusion                                                  |
|--------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------|-------------------------------------------------------------|
| `ipconfig /release`, `ipconfig /renew`                                               | DHCP request timed out                                                               | No DHCP lease obtained                                      |
| `sc query Dhcp`, `Get-Service Dhcp`                                                  | Service running                                                                      | DHCP Client was not stopped                                 |
| `Restart-NetAdapter -Name "Ethernet"`                                                | No improvement                                                                       | Adapter reset did not resolve issue                         |
| Adapter properties and Windows troubleshooter                                        | Automatic addressing enabled; invalid IP configuration                               | No obvious client configuration error                       |
| Authorized static IP `192.168.10.240/24`, gateway `192.168.10.1`, DNS `192.168.10.5` | Loopback succeeded; local and external pings failed                                  | Problem likely extended beyond DHCP alone                   |
| `Restart-Service Dhcp`; restore automatic IP and DNS; renew                          | DHCP still timed out                                                                 | Service restart did not resolve issue                       |
| Connect same cable to known-working test laptop                                      | Same APIPA and DHCP failure                                                          | Fault likely outside original workstation                   |
| Move same cable to authorized working port 4                                         | DHCP and network access restored                                                     | Fault isolated to original switch port or its configuration |
| Inspect managed switch                                                               | Port 3 on VLAN 99 (ISOLATED); employee ports on VLAN 10; hardware diagnostics passed | Incorrect VLAN assignment identified                        |

## Root cause

Port 3 was assigned to VLAN 99, which had no DHCP service available,
rather than its intended employee VLAN 10. The physical link remained
active, but the workstation could not reach the intended logical
network. This also explained why a static IP did not restore
connectivity.

## Resolution

After simulated administrator confirmation and authorization, reassigned
access port 3 from VLAN 99 to VLAN 10. Restored automatic IPv4 and DNS
settings, removed the temporary static configuration, and reconnected
the original workstation using the original cable and repaired port. No
hardware replacement was required.

## Post-repair validation

- `ipconfig /renew` and `ipconfig /all`: valid DHCP lease, IPv4
  `192.168.10.42/24`, gateway `192.168.10.1`, DHCP/DNS server
  `192.168.10.5`.
- Pings to gateway, server, local workstation and external IP: 0% packet
  loss.
- `nslookup microsoft.com`: successful DNS resolution.
- `Get-NetAdapterStatistics -Name Ethernet`: zero inbound and outbound
  packet errors.
- Internal applications, shared folders and websites accessible.
- Restart and retest passed; employee confirmed normal operation.

## Follow-up and lessons learned

The reason for the original VLAN assignment was not established. Review
authorized switch configuration records if the issue recurs. Verify
intended VLAN membership before changing any port; isolation may be
intentional. Consider testing unused ports 5 and 6 during scheduled
maintenance, subject to authorization. A down link on an unused port
does not indicate a fault.

Key lessons: distinguish physical link from logical connectivity, use
controlled one-variable isolation tests, restore temporary settings,
document measurable validation, and distinguish service restoration from
root-cause repair.
