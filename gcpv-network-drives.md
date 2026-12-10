---
title: "GCPV and network drives"
description: "Point GCPV at the Photofinish directory when Windows hides a mapped network drive from programs running as administrator."
---

# GCPV and network drives

GCPV runs as administrator. Current versions of Windows keep a drive mapped in a normal user session separate from programs running as administrator, so a mapped drive such as `Z:` can be missing when you change the Photofinish directory in GCPV. File Explorer can still show that drive.

The current meet files are on the Analysis computer's `MEETS` share. That computer is `192.168.20.15` on the timing LAN; the address plan is in [E-Timing Router and LAN setup]({{ '/etiming-router-setup.html' | relative_url }}).

| Location | Path |
| --- | --- |
| Share | `\\192.168.20.15\MEETS` |
| Current day | `\\192.168.20.15\MEETS\current` |

## Type the UNC path

Type the current-day path into the Photofinish directory field:

```text
\\192.168.20.15\MEETS\current
```

GCPV can open that remote folder from the path itself. **Modify** opens a file chooser, and that chooser is where the missing drive letter shows up. Windows may ask for the Analysis computer's share credentials.

## Map Z: for the administrator session

Map the share from an administrator command prompt when GCPV needs the `Z:` drive letter. The mapping then belongs to the elevated session GCPV uses.

1. Open the Start menu and type `cmd`.
2. Right-click **Command Prompt** and select **Run as administrator**.
3. Map the share:

```bat
net use Z: \\192.168.20.15\MEETS /persistent:yes
```

4. Enter the share credentials if Windows asks for them.
5. Quit GCPV and start it again.
6. Confirm `Z:` is available when you set the Photofinish directory. The current day's folder on that drive is `Z:\current`.

`/persistent:yes` restores the mapping after a restart for the administrator account that created it. A drive mapped from a normal command prompt stays hidden from GCPV.
