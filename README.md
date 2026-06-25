# Windows Server RDS Learning Path 01 — Plan the DC and RDS Topology

**Level:** Beginner · **Phase:** Domain foundation · **Module:** 1/70

## Goal
Plan a three-server lab with DC01, RDS01 and CL01, plus an expansion path for Broker, Gateway, Licensing and a second Session Host.

## Reference lab
`DC01` `10.30.30.10` · `RDS01` `10.30.30.20` · `CL01` `10.30.30.100` · domain `corp.lab` · gateway `10.30.30.1`.

## Prerequisites
- A hypervisor
- Windows Server 2025 media
- Windows 11 Pro/Enterprise media
- At least 16 GB usable RAM and 220 GB free storage

## Setup
1. Choose the forest name `corp.lab` and NetBIOS name `CORP`.
2. Reserve `10.30.30.0/24` with gateway `10.30.30.1`.
3. Reserve `10.30.30.10` for DC01, `10.30.30.20` for RDS01 and `10.30.30.100` for CL01.
4. Document CPU, RAM, disk, DNS, certificate, licensing and rollback requirements.
5. Draw the initial topology and the later multi-server design.

## Commands and validation
```powershell
Get-NetRoute -AddressFamily IPv4
Get-NetIPConfiguration
Get-ComputerInfo | Select-Object CsTotalPhysicalMemory,HyperVisorPresent
```

## Completion evidence
- Topology diagram
- IP and naming table
- Host capacity check
- Risk and rollback notes

Create `evidence/` locally and save `01-before-state.txt`, `02-implementation.txt`, `03-validation.txt`, relevant event exports/screenshots, and `findings.md`. Record expected versus observed state, exact errors/event IDs, root cause, corrective action, post-fix validation, security observations, and **Passed / Passed with deviation / Failed**. Never present expected output as observed evidence.

## Troubleshooting
Capture the exact error and timestamp first. Verify DNS, time, routing, group membership, GPO scope, service state, certificates/licensing where relevant, and matching Windows/RDS event logs. Compare with a known-good user, host or path; make one supported change and retest.

## Security
Keep the lab isolated, use internal AD DNS for domain members, use separate standard and administrative identities, and never commit passwords, product keys, tokens, DSRM credentials or customer data.

## Rollback
Restore the recorded baseline or remove only disposable objects created by this activity. Confirm dependent modules and user data before cleanup.

## References
- https://learn.microsoft.com/en-us/windows-server/remote/remote-desktop-services/overview
- https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/get-started/virtual-dc/active-directory-domain-services-overview

## Next
`Windows-Server-RDS-Learning-Path-02-Create-the-Isolated-RDS-Lab-Network`
