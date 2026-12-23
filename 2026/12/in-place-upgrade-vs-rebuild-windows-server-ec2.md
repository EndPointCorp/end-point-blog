---
title: "In-place upgrade or rebuild? Upgrading Windows Server on AWS EC2"
author: "Juan Pablo Ventoso"
description: "Why we upgraded a Windows Server 2016 EC2 instance in place to 2025 on a clone instead of rebuilding it, and what slipped through."
featured:
  endpoint: true
  image_url: /blog/2026/12/in-place-upgrade-vs-rebuild-windows-server-ec2/cover.webp
date: 2026-12-07
github_issue_number: 2213
tags:
- aws
- windows
- sysadmin
---

![Forested, rocky hills under a heavy gray overcast sky, with green shrubs and flat granite rock in the foreground.](/blog/2026/12/in-place-upgrade-vs-rebuild-windows-server-ec2/cover.webp)

<!-- Photo by Juan Pablo Ventoso, 2021. -->

Windows Server 2016 reaches the end of its extended support on January 12, 2027. After that date, there won't be any security updates without paying for extended coverage. If you are still running one on AWS EC2, that deadline is getting closer, so it's time to act.

That's what we recently did with a client's EC2 instance: a single machine hosting a group of .NET web applications under IIS, a SQL Server instance used for staging, a group of Python scripts running on a schedule, and a VPN tunnel into the client's office network. The default answer to "this server needs upgrading" is usually to build a new instance and migrate everything across, but we looked at the in-place upgrade path instead, and it turned out to be meaningfully easier (and cheaper).

### The default plan

Building a replacement instance is the conventional approach, and it's reasonable: it produces a clean machine with no accumulated cruft, and it gives you a documented setup process. Our estimate for that route was **13 to 26 hours**: create the instance, configure networking, install and configure IIS, URL Rewrite, .NET runtime, SQL Server, restore databases, recreate logins, install Python and libraries, set up the scheduled tasks, install some supporting tools, replicate the VPN tunnel, then test everything and cut over.

When we look closely at that list, one thing stands out: most of the hours are spent recreating configuration that already exists, not doing anything new.

### The in-place alternative

An in-place upgrade replaces the operating system while leaving settings, roles and installed applications intact. Applied to the same list, most of those items merge into a verification step.

IIS sites, bindings, application pools and URL Rewrite rules survive. SQL Server stays installed with its databases attached. Python, its libraries, and the scheduled tasks all remain intact, as well as any supporting tools.

The VPN tunnel is the most interesting one: in the rebuild estimate it was the single largest source of variance, budgeted at 1 to 6 hours precisely because of configuration uncertainties on both ends. An in-place upgrade carries that configuration.

That is the strongest argument for this approach, and it is not really about hours: a rebuild estimate assumes you know everything that is on the machine. In practice, what causes a rebuild to overrun is the undocumented material, like a firewall rule, a registry tweak, an ODBC DSN, a compatibility problem, a certificate in the store, or a scheduled task nobody remembers creating.

Our revised estimate for the in-place route was **8 to 15 hours**, against 13 to 26 for the rebuild.

### Working on a clone

We did not upgrade the live server directly. AWS Systems Manager provides an automation runbook, `AWSEC2-CloneInstanceAndUpgradeWindows`, which creates an AMI from a running instance, launches a copy, and performs the Windows upgrade on the new instance. The original keeps serving traffic throughout, changing the risk considerably:

* **Production stays up** for the entire duration of the work
* **Rollback is trivial.** If the upgrade does not go cleanly, you simply do not cut over
* **The clone is your test environment**, so any compatibility questions can be answered empirically

The cutover is then a matter of swapping the Elastic IP or updating DNS, plus a final data sync if needed.

For this migration, the obvious candidates were Windows Server 2022 and Windows Server 2025. Our first instinct was that 2022 would be the easier and cheaper hop, but that was wrong.

Historically, Windows Server supported in-place upgrades from up to two versions back. Starting with Windows Server 2025, **non-clustered systems can upgrade up to four versions at once**, so you can go directly to 2025 from Windows Server 2012 R2 or later. From Server 2016, both 2022 and 2025 are a single upgrade step, with identical effort. With the effort equal, we chose Windows Server 2025, which is supported until 2034, three years longer than 2022.

### Verifying compatibility

Before recommending this, we wanted to resolve the compatibility questions:

**Is your SQL Server version supported on the target OS?** Microsoft publishes a compatibility matrix under "Version Requirements for SQL Server in Windows Operating System." Ours was SQL Server 2019, listed as supported on Windows Server 2025 at base release, with no minimum service pack or cumulative update.

**Is the upgrade path supported?** Microsoft's "Plan Your Windows Server Upgrade Path" article carries the table of supported source and target combinations.

**Does AWS support it, and does your instance qualify?** The runbook has its own prerequisites. Read them in the Systems Manager reference page for `AWSEC2-CloneInstanceAndUpgradeWindows` rather than the EC2 user guide page on upgrading Windows instances: the user guide page is the better introduction, but it stops at Windows Server 2019 and omits several of the requirements below. The runbook needs the SSM Agent installed, PowerShell 3.0 or later, TLS 1.2, an IAM instance profile carrying the Systems Manager policies, a subnet with outbound connectivity to the internet, 20 GB of free space on the boot disk, and, for a 2025 target, a Nitro-based source instance. AWS also recommends at least 2 vCPUs and 4 GB of RAM, and the runbook does not support instances running some Remote Desktop Services roles. If your instance is BYOL rather than License Included, the runbook still handles it, but you have to supply an EBS snapshot holding Windows Server 2012 R2 installation media, whatever version you are upgrading from.

**Is the machine a domain controller or part of a cluster?** Neither is supported by the automated upgrade. You can check both with a single command on the server:

```powershell
$cs = Get-CimInstance Win32_ComputerSystem
$roles = @('Standalone Workstation','Member Workstation','Standalone Server',
           'Member Server','Backup Domain Controller','Primary Domain Controller')

[PSCustomObject]@{
    DomainRole         = $roles[$cs.DomainRole]
    IsDomainController = ($cs.DomainRole -ge 4)
    ADDSFeature        = (Get-WindowsFeature AD-Domain-Services -ErrorAction SilentlyContinue).InstallState
    NTDSService        = (Get-Service NTDS -ErrorAction SilentlyContinue).Status
    ClusterService     = (Get-Service ClusSvc -ErrorAction SilentlyContinue).Status
} | Format-List
```

A `DomainRole` of Backup Domain Controller or Primary Domain Controller (values 4 and 5) means the machine is a domain controller. `IsDomainController`, `ADDSFeature` and `NTDSService` corroborate that answer, so if they all agree you have certainty rather than a reasonable guess. `ClusterService` covers the second question: if it comes back empty, the Failover Clustering service isn't installed.

Answering these questions is mostly documentation work. I used Claude Code to find the relevant Microsoft and AWS pages for each one, then read the cited sources myself before acting on them. That was much faster than hunting down each compatibility matrix by hand, and it suits narrow factual questions that have a documented answer somewhere.

### Something always escapes the plan

The argument for in-place is that it preserves everything. That is also its sharpest edge, and it caught me about two weeks after the cutover. The server renews its TLS certificate with win-acme, driven by a scheduled task. The clone carried that forward exactly as designed: same scheduled task, same configuration, same `C:\ProgramData\win-acme` folder. That folder holds more than the renewal settings, though. It also holds the ACME account key and a cached copy of the current certificate.

So during the short window where both machines were running, two servers were renewing the same certificate, under the same ACME account, **each believing it owned the renewal**. win-acme uses ACME Renewal Information (ARI), so each renewal order names the certificate it replaces, and Let's Encrypt lets a certificate be replaced only once. The old server got there first and won. The new server received a 409 Conflict (`alreadyReplaced`) on every daily attempt afterwards, and since a failed renewal is logged rather than alerted, nothing noticed for seventeen days. The site kept serving the existing certificate, which was still valid, so nothing broke, but it would have expired about a month later.

The fix was small once it was clear: remove the cached certificate, so win-acme no longer claims to be replacing it, and force a renewal. The lesson is the larger part: a clone duplicates the machine identity, not just the configuration, and anything that tracks state with an outside service now exists twice, like a cached certificate that only one machine can renew. The same applies to any scheduled task that writes data or sends email: until cutover, disable scheduled tasks on the clone so only one machine is acting on them. And turn on win-acme's email notifications, so a failed renewal reaches a person instead of only a log file.

### Considerations

In-place is not always the right call. We would build a fresh instance if the machine was a domain controller, if it was part of a failover cluster, if the upgrade path required more hops than the version matrix allows, or if the server had accumulated enough problems that carrying its configuration forward is a liability rather than a benefit.

A rebuild costs more hours but gives you a clean, documented machine. An in-place upgrade costs fewer hours and preserves everything. On a long-lived server that is working well as it is, that preservation is worth more than the tidiness.

Whichever route you take, capture the current state first, so you have something to compare against afterwards: service startup types, SQL database states, IIS configuration, running app pools, installed features. The upgrade itself rarely destroys anything, and the usual failure modes are milder: a service that comes back set to Manual, or an application that needs a repair install. A recorded state turns "something feels off" into a diff you can work with.

And keep the original instance around for a while after the cutover. Stop it rather than terminate it. While it's stopped you pay only for its EBS storage (plus its Elastic IP, if it still holds one), and it's your rollback.

### Conclusion

The in-place route took 13 hours in total, including the unforeseen certificate problem, against an estimate of 8 to 15. The rebuild estimate **started** at 13 hours and ran up to 26.

What I would carry into the next one is that the savings are real, but they are not entirely free: an in-place upgrade moves the work from "rebuild the server" to "verify the server", and there is always something you didn't anticipate. With a good plan, that something stays small, like a TLS certificate that quietly stopped renewing itself, and took a few commands to fix.

Still running Windows Server 2016 on AWS? [Get in touch with us](/contact/) to discuss your upgrade options, assess potential risks, and determine whether an in-place upgrade or rebuild makes sense for your environment.