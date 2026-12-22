# Bitdefender scans on this workstation: how they work and how to stop them

27/11/2026

This computer runs **Bitdefender Endpoint Security Tools (BEST) for Linux**, version 7.10.0.200346, managed centrally from **GravityZone**. Some scans can be controlled from this computer and others cannot. It depends on who started the scan. A scan started locally with `bduitool` can be paused, resumed or stopped here. A scan started by the administrator from GravityZone can only be stopped from GravityZone. Today's full scan, running since 12:00, is of the second kind.

Facts marked *(observed)* were checked on this computer today. Steps marked *(GravityZone console, not verified here)* follow the usual layout of the GravityZone web console and may differ slightly by version.

## How Bitdefender works on this computer

The product runs as background services, mainly `bdsecd`. It protects the computer in two independent ways:

- **On-access protection.** Each file is checked when a program opens or runs it. This adds a small cost to each file access but does not read the whole disk.
- **On-demand scans.** These read every file in a scope:
  - **Full:** the whole system.
  - **Quick:** common locations only.
  - **Custom:** paths you choose.

  A full scan is what loads the disk and processor heavily.

`bduitool get ps` shows these components *(observed)*:

| Component | Status |
|---|---|
| Antimalware (on-access and on-demand scanning) | On |
| Behavioral scan (ATC), EventCorrelator, AntiExploit | On |
| Kernel probes for EDR and anti-exploit | Attached |
| Network monitor, firewall, sandbox analyzer, vulnerability assessment | On |
| Scan type installed and in use | Full |

The product also updates itself. Today the product updated at 13:37 and the security content at 13:38 *(observed)*.

## What today's scan looks like

```
$ sudo /opt/bitdefender-security-tools/bin/bduitool get scantasks
TaskId                                | Type | State   | Start/Last Run time
dcf483c4-26d0-4e6f-ba28-6a53a00adae1    full   running   2026-11-27-12:00:00 GMT-3
```

While it runs *(observed)*:
- load average stays at 32 to 37, because 32 `bdsecd` threads are blocked waiting for the disk
- 34 % to 46 % of CPU time is spent waiting for disk (iowait)
- the disk serves about 840 reads per second

`get scanstatus` reports only "running", with no percentage or estimated end, so the remaining time cannot be estimated.

## Commands available on this computer

All commands need root: `sudo /opt/bitdefender-security-tools/bin/bduitool <command>`.

| Goal | Command | Works on administrator scans? |
|---|---|---|
| List running scans | `get scantasks` | Yes (read only) |
| Status of one scan | `get scanstatus <taskID>` | Yes (read only) |
| Result of the last finished scan | `get scanlog [<taskID>]` | Yes (read only) |
| Product status and components | `get ps` | Yes (read only) |
| Settings of a scan profile | `get scanprof full\|quick\|custom` | Yes (read only) |
| Pause all running scans | `scan -p` | **No** *(observed: "1 task(s) failed to pause. Scan(s) started by your Administrator.")* |
| Resume paused scans | `scan -r` | No |
| Stop all running or paused scans | `scan -q` | No, according to the tool's own help |
| Start a scan | `scan -s full\|quick\|custom <paths>` | Not applicable |

Being root does not change this. The restriction comes from GravityZone, not from Linux permissions, so switching to another local account with `su` does not help either.

## How to stop or reschedule administrator scans

These steps require a **GravityZone administrator account** (web console). They are *(GravityZone console, not verified here)*.

**Stop the scan that is running now.**
1. Sign in to the GravityZone Control Center.
2. Open **Tasks**.
3. Find the scan task for this computer, a full scan that started at 12:00 on 27/11/2026.
4. Stop or cancel it.

On this computer, `bduitool get scantasks` should then show no running task.

**Stop full scans from running during working hours.**
1. Go to **Policies** and open the policy assigned to this computer.
2. Open **Antimalware > On-Demand**.
3. Edit the scheduled full scan so that it runs outside working hours, for example at night or on weekends, or disable it for this computer.
4. Keep in mind that a policy is shared by every computer assigned to it. To change only this machine, create a copy of the policy, adjust it, and assign it to this computer.

**Allow local control.** Some GravityZone versions have policy options that let local users pause scans. If yours has them, enabling them for this computer would make `scan -p` and `scan -r` work for administrator scans. Check the Antimalware section of the policy.

## What not to do

Do not stop the Bitdefender services (`systemctl stop`), kill `bdsecd`, or uninstall the product to get a quiet window. The product protects itself against this. Either action also leaves the computer unprotected, and it may break your organization's security policy. Use the GravityZone console, or ask the IT team, instead.

## Checking that the machine is quiet before a measurement

Measure only when all three checks pass:

```
sudo /opt/bitdefender-security-tools/bin/bduitool get scantasks   # expect: no running tasks
uptime                                                            # expect: load average well below 4
top -bn2 -d2 | grep '^%Cpu' | tail -1                             # expect: iowait ("wa") near 0
```
