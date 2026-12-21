# Stage 01 — GCP Infrastructure, Active Directory, and Sysmon

| Field | Details |
| :--- | :--- |
| Status | In progress — verification pending |
| Last updated | 2026-12-21 |
| GCP network | `lab-vpc` — `10.10.10.0/24` |
| GCP region / zone | `europe-central2` / `europe-central2-a` |
| Active Directory domain | `office.local` |
| Next stage | Stage 02 — Wazuh SIEM |

## 1. Overview

This stage sets up an isolated, enterprise-style lab in Google Cloud Platform (GCP). It provides the network, Active Directory services, file sharing, and endpoint telemetry required before connecting the environment to Wazuh in Stage 02.

The administrator's public IP is intentionally not included in this report. Restrict management access to the authorized `/32` address or to Identity-Aware Proxy (IAP), as appropriate.

Eight screenshots are embedded beside the relevant topics below.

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

### Overview and telemetry scope

**Sysmon** (System Monitor) is deployed and running across all three Windows hosts in the `office.local` (`OFFICE`) domain: `dc-01`, `fs-01`, and `ws-01`. Installed on `2026-12-20`, it writes detailed endpoint activity to the `Microsoft-Windows-Sysmon/Operational` event channel, extending native Windows logs with process, network, file, registry, and DNS visibility for centralized monitoring in Stage 02 (`02-wazuh-siem`).

Key Sysmon event IDs relevant to Active Directory and workstation monitoring:

| Event ID | Category | Security monitoring use |
| :--- | :--- | :--- |
| `1` | Process creation | Inspect command lines, parent processes, integrity levels, and file hashes |
| `3` | Network connection | Link outbound and internal connections to the initiating process |
| `10` | Process access | Investigate unexpected access to sensitive processes |
| `11` | File creation | Spot newly written executables, scripts, and staging artifacts |
| `12`, `13`, `14` | Registry events | Track persistence changes across keys and values |
| `22` | DNS query | Correlate domain lookups with the originating process |

### Deployment and configuration summary

| Field | Details |
| :--- | :--- |
| Deployment date | `2026-12-20` |
| Target hosts | `dc-01` (`dc-01.office.local`), `fs-01`, `ws-01` |
| Deployment method | Local install on `dc-01`; PowerShell Remoting rollout from `dc-01` to `fs-01` and `ws-01` |
| Staging directory | `C:\Tools\Sysmon\` |
| Binary and version | `C:\Tools\Sysmon\Sysmon64.exe` (`15.31.0.0`) |
| Windows service and driver | Service `Sysmon64` (`Running`) / driver `SysmonDrv` |
| Event channel | `Microsoft-Windows-Sysmon/Operational` |
| Configuration file | `C:\Tools\Sysmon\sysmonconfig.xml` |
| Configuration source | [SwiftOnSecurity/sysmon-config](https://github.com/SwiftOnSecurity/sysmon-config) (Version `74`, `2021-07-08`, CC BY 4.0) |
| Active rule schema | `4.50` |
| Key active options | Hashing: `MD5,SHA256,IMPHASH`; Network connection: `enabled`; DNS lookup: `enabled`; CRL checking: `enabled`; Image loading: `disabled`; Archive directory: `-` |

### Deployment script

The rollout was executed from `dc-01` using a PowerShell script. If the `Sysmon64` service already exists, the script reloads `sysmonconfig.xml` (`-c`); otherwise, it installs Sysmon with EULA acceptance (`-accepteula -i`). It then copies the binary and configuration to `fs-01` and `ws-01` over PowerShell Remoting (`New-PSSession`, `Copy-Item -ToSession`, and `Invoke-Command`) and applies the same logic remotely. The existing-service branch updates the configuration; it does not upgrade the installed Sysmon binary:

```powershell
# Install or update configuration locally on dc-01
if (Get-Service Sysmon64 -ErrorAction SilentlyContinue) {
    & "C:\Tools\Sysmon\Sysmon64.exe" -c "C:\Tools\Sysmon\sysmonconfig.xml"
} else {
    & "C:\Tools\Sysmon\Sysmon64.exe" -accepteula -i "C:\Tools\Sysmon\sysmonconfig.xml"
}

# Copy files and install/update remotely on fs-01 and ws-01
foreach ($target in @("fs-01", "ws-01")) {
    Write-Host "=== Deploying to $target ===" -ForegroundColor Cyan
    $s = New-PSSession -ComputerName $target
    Invoke-Command -Session $s -ScriptBlock {
        New-Item -Path "C:\Tools\Sysmon" -ItemType Directory -Force | Out-Null
    }
    Copy-Item -Path "C:\Tools\Sysmon\Sysmon64.exe", "C:\Tools\Sysmon\sysmonconfig.xml" `
              -Destination "C:\Tools\Sysmon\" -ToSession $s -Force
    Invoke-Command -Session $s -ScriptBlock {
        if (Get-Service Sysmon64 -ErrorAction SilentlyContinue) {
            & "C:\Tools\Sysmon\Sysmon64.exe" -c "C:\Tools\Sysmon\sysmonconfig.xml"
        } else {
            & "C:\Tools\Sysmon\Sysmon64.exe" -accepteula -i "C:\Tools\Sysmon\sysmonconfig.xml"
        }
    }
    Remove-PSSession $s
}
```

### Per-host status and service verification

| Host | Role | Deployment method | Installed date | Sysmon version | Service status | Collection pipeline |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `dc-01` | Domain controller (`office.local`, Windows Server 2022 build `20348`) | Local execution | `2026-12-20` | `15.31.0.0` | `Sysmon64` (`Running`) | Wazuh agent (`default` group) → `siem-01` (`10.10.10.20`) |
| `fs-01` | File server (`FinanceDocs` SMB share) | PowerShell Remoting from `dc-01` | `2026-12-20` | `15.31.0.0` | `Sysmon64` (`Running`) | Wazuh agent (`default` group) → `siem-01` (`10.10.10.20`) |
| `ws-01` | Domain-joined workstation | PowerShell Remoting from `dc-01` | `2026-12-20` | `15.31.0.0` | `Sysmon64` (`Running`) | Wazuh agent (`default` group) → `siem-01` (`10.10.10.20`) |

The remote inventory from `dc-01` confirmed `Sysmon64` (`Running`, version `15.31.0.0`) on all three hosts. The accompanying configuration output shows the `SysmonDrv` driver, rule schema `4.50`, and the active options listed above; collect equivalent output from each host to confirm that their configurations match:

![Sysmon service status across dc-01, fs-01, and ws-01, version 15.31.0.0, and active configuration](images/06-sysmon-service-config.jpg)

### Operational event generation

In Event Viewer on `dc-01.office.local`, the `Microsoft-Windows-Sysmon/Operational` channel displayed `3,705` events, with `5` new events available. The latest visible entries were timestamped `2026-12-21 12:14:35 PM` (as displayed in Event Viewer). The list includes Event IDs `1` (`Process Create`), `3` (`Network connection detected`), `11` (`File created`), and `22` (`DNS query`).

In a separate inspection, an Event ID `1` entry from `2026-12-21 11:46:40.252 UTC` showed the following details, which are not visible in the attached Event Viewer screenshot:

- **Process lineage:** `ParentImage: C:\Tools\Sysmon\Sysmon64.exe` (`"C:\Tools\Sysmon\Sysmon64.exe" -c`) spawning `C:\Windows\System32\conhost.exe`
- **Security context:** `User: OFFICE\Administrator`, `IntegrityLevel: High`, with unique `ProcessGuid`, `ParentProcessGuid`, and `LogonGuid` values
- **Cryptographic hashes:** both `SHA256` and `IMPHASH` recorded per the active configuration

![Windows Event Viewer on dc-01.office.local showing the Sysmon Operational channel and recent events](images/07-sysmon-event-viewer.jpg)

### Centralized Wazuh agent collection

Windows event collection is managed centrally through the `default` group configuration (`agent.conf`) on the Wazuh server. Both Sysmon and PowerShell Operational channels are collected in `eventchannel` format:

```xml
<agent_config os="Windows">
  <localfile>
    <location>Microsoft-Windows-Sysmon/Operational</location>
    <log_format>eventchannel</log_format>
  </localfile>
  <localfile>
    <location>Microsoft-Windows-PowerShell/Operational</location>
    <log_format>eventchannel</log_format>
  </localfile>
</agent_config>
```

Querying `C:\Program Files (x86)\ossec-agent\ossec.log` across all three Windows hosts via PowerShell Remoting confirmed that each agent was monitoring the Sysmon event channel:

| Host | Log lines and timestamps | Message |
| :--- | :--- | :--- |
| `dc-01` | Line `187` — `2026-12-20 13:15:28`; line `415` — `2026-12-21 11:24:06` | `wazuh-agent: INFO: (1951): Analyzing event log: 'Microsoft-Windows-Sysmon/Operational'.` |
| `fs-01` | Line `223` — `2026-12-20 13:16:48`; line `411` — `2026-12-21 11:24:08` | `wazuh-agent: INFO: (1951): Analyzing event log: 'Microsoft-Windows-Sysmon/Operational'.` |
| `ws-01` | Line `222` — `2026-12-20 13:13:53`; line `452` — `2026-12-21 11:24:08` | `wazuh-agent: INFO: (1951): Analyzing event log: 'Microsoft-Windows-Sysmon/Operational'.` |

These messages confirm channel monitoring by the agents; they do not, on their own, prove that individual events reached or were indexed by the Wazuh server.

![Wazuh agent logs across dc-01, fs-01, and ws-01 confirming active monitoring of the Sysmon event channel](images/08-ossec-log-sysmon.jpg)
