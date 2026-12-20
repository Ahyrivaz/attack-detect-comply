# Stage 01 — GCP Infrastructure, Active Directory, and Sysmon

| Field | Details |
| :--- | :--- |
| Status | In progress — verification pending |
| Last updated | 2026-12-20 |
| GCP network | `lab-vpc` — `10.10.10.0/24` |
| GCP region / zone | `europe-central2` / `europe-central2-a` |
| Active Directory domain | `office.local` |
| Next stage | Stage 02 — Wazuh SIEM |

## 1. Overview

This stage sets up an isolated, enterprise-style lab in Google Cloud Platform (GCP). It provides the network, Active Directory services, file sharing, and endpoint telemetry required before connecting the environment to Wazuh in Stage 02.

The administrator's public IP is intentionally not included in this report. Restrict management access to the authorized `/32` address or to Identity-Aware Proxy (IAP), as appropriate.

Five planned screenshots are embedded beside the relevant topics below. Add the image files to the `images/` folder when ready. Sysmon screenshots are intentionally omitted for now.

## 2. Network topology

```mermaid
flowchart TB
    Admin["Administrator<br/>Authorized source only"]

    subgraph VPC["GCP VPC: lab-vpc — 10.10.10.0/24"]
        direction LR
        DC["dc-01 — 10.10.10.10<br/>Domain controller<br/>AD DS, DNS, Sysmon"]
        FS["fs-01 — 10.10.10.11<br/>File server<br/>SMB, Sysmon"]
        WS["ws-01 — 10.10.10.12<br/>Domain-joined workstation<br/>Sysmon"]
        SIEM["siem-01 — 10.10.10.20 (static)<br/>Network tag: siem-server<br/>Wazuh — Stage 02"]

        FS -->|"AD, DNS, LDAP, Kerberos"| DC
        WS -->|"AD, DNS, LDAP, Kerberos"| DC
        WS -->|"SMB"| FS
        DC -.->|"Wazuh agent: TCP 1514 / 1515"| SIEM
        FS -.->|"Wazuh agent: TCP 1514 / 1515"| SIEM
        WS -.->|"Wazuh agent: TCP 1514 / 1515"| SIEM
    end

    Admin -->|"RDP: TCP 3389"| DC
    Admin -->|"RDP: TCP 3389"| FS
    Admin -->|"RDP: TCP 3389"| WS
    Admin -->|"SSH: TCP 22; HTTPS: TCP 443"| SIEM
```

All inter-host communication is intended to use internal addresses. DNS for domain members points to `10.10.10.10`; Wazuh agent traffic is intended to reach `10.10.10.20` over the VPC.

## 3. Host inventory

| Host | Internal IP | Role and components |
| :--- | :--- | :--- |
| `dc-01` | `10.10.10.10` | Windows domain controller; AD DS, DNS, Sysmon |
| `fs-01` | `10.10.10.11` | Windows file server; SMB, Sysmon |
| `ws-01` | `10.10.10.12` | Windows domain-joined workstation; Sysmon |
| `siem-01` | `10.10.10.20` (static) | Wazuh server for Stage 02; network tag `siem-server` |

Operating-system builds, VM sizes, and GCP project ID are not shown in the supplied evidence.

![GCP VM instances: dc-01, fs-01, ws-01, and siem-01](images/03-gcp-vm-instances.png)

Before sharing this screenshot, redact the External IP column. Keep the internal `10.10.10.x` addresses visible.

## 4. Network and service configuration

### VPC and subnet

The lab uses the custom VPC `lab-vpc` and subnet `lab-subnet` (`10.10.10.0/24`) in `europe-central2`. The intended internal addresses are `10.10.10.10` for `dc-01` and `10.10.10.20` for `siem-01`.

![GCP VPC lab-vpc and subnet 10.10.10.0/24](images/01-gcp-vpc-subnet.png)

### Firewall and service access

The intended access paths are:

| Traffic | Source → target | Ports / protocols | Configuration status |
| :--- | :--- | :--- | :--- |
| Internal AD and name resolution | `10.10.10.0/24` → lab hosts | DNS 53, LDAP 389, Kerberos 88, RPC | Rule `allow-internal` is visible; verify full protocols, ports, source, and targets |
| File sharing | `ws-01` → `fs-01` | SMB TCP 445 | Verify the applicable firewall rule and share permissions |
| Wazuh agents | `10.10.10.0/24` → `siem-01` | TCP 1514 (events), TCP 1515 (enrollment) | Verify the applicable firewall rule |
| Dashboard and SSH administration | Authorized administrator → `siem-01` | TCP 22 and 443 | Rule `allow-siem-ssh` shows both ports; verify the source and target and whether 443 should be separate |
| RDP administration | Authorized administrator or IAP → Windows hosts | TCP 3389 | Rules `allow-rdp-two-hosts` and `allow-iap-rdp-ssh` are visible; verify sources and target tags |

The `siem-01` instance uses the `siem-server` network tag. The firewall screenshot does not show the full source and target details; verify them in GCP before treating the rules as confirmed.

![Firewall rules for lab-vpc](images/02-gcp-firewall-rules.png)

Before sharing this screenshot, redact real public IP addresses shown in Source filters.

### Active Directory

- Configure AD DS and DNS on `dc-01`.
- The AD screenshot shows the `office.local` domain and computer objects `FS-01` and `WS-01`.
- Configure `fs-01` and `ws-01` to use `10.10.10.10` for DNS and confirm their domain membership.
- Create the required OUs and test accounts.

![Active Directory Users and Computers on dc-01](images/04-ad-domain-computers.png)

If real names were used for test accounts, redact personal information before sharing.

### File services

- Configure SMB shares and appropriate NTFS permissions on `fs-01`.
- The supplied `Get-SmbShare` screenshot shows the `FinanceDocs` share at `C:\Shares\FinanceDocs`, in addition to the default administrative shares.
- Verify that `FinanceDocs` is accessible from `ws-01`. The screenshot can be omitted if the share is removed or not in use.

![SMB shares on fs-01](images/05-fs-smb-shares.png)

## 5. Sysmon and Wazuh agent

Sysmon is intended to run on `dc-01`, `fs-01`, and `ws-01`, writing to the `Microsoft-Windows-Sysmon/Operational` event channel. The supplied notes do not identify the Sysmon build or configuration source. Sysmon screenshots are not included at this stage; the report can be extended with Sysmon details later.

One Windows endpoint's Wazuh agent log recorded the following message on 2026-12-20 at 13:12:13 and 13:13:53:

```text
INFO: (1951): Analyzing event log: 'Microsoft-Windows-Sysmon/Operational'
```

This is partial evidence only: the host is not identified, and the other two endpoints still need verification.

## 6. Verification status

The stage remains **In progress — verification pending**. Screenshots provide partial evidence for some items, but the checks below still need to be completed.

| Check | Status | Suggested verification |
| :--- | :--- | :--- |
| VPC, subnet, and static IP `10.10.10.20` | Partially evidenced; confirm static reservation | `gcloud compute addresses list`; `gcloud compute instances list` |
| Firewall rules, allowed sources, and target tags | Partially evidenced; source and target details need confirmation | `gcloud compute firewall-rules list --filter="network:lab-vpc"` |
| AD health, domain membership, and DNS | Partially evidenced; verify health and DNS | `Get-ADDomain`; `Get-ADComputer -Filter *`; `Test-ComputerSecureChannel -Verbose` |
| SMB share and access from `ws-01` | Share is evidenced; access test is pending | `Get-SmbShare`; test access from `ws-01` |
| Sysmon service and version on all Windows hosts | Pending | `Get-Service Sysmon*`; `(Get-Item "C:\Windows\Sysmon64.exe").VersionInfo.FileVersion`; `C:\Windows\Sysmon64.exe -c` |
| Recent Sysmon events on all Windows hosts | Pending | `Get-WinEvent -LogName 'Microsoft-Windows-Sysmon/Operational' -MaxEvents 5` |
| Connectivity to Wazuh ports from all Windows hosts | Pending | `Test-NetConnection 10.10.10.20 -Port 1515` and repeat for port `1514` |
| Wazuh agent reading the Sysmon channel on all Windows hosts | Partial on one unidentified host | `Select-String -Path "C:\Program Files (x86)\ossec-agent\ossec.log" -Pattern "Sysmon"` |

Record the command output or attach evidence for each check before changing its status. For screenshots, redact public IP addresses and other sensitive details before publishing.
