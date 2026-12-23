# Windows Registry Forensics and Sysmon Analysis

## Overview

This lab focuses on investigating Windows Registry artifacts commonly used during endpoint forensic investigations. The objective was to examine user activity records, removable storage references, mounted device mappings, and Registry modification telemetry.

The investigation also included a controlled Registry modification to validate whether the active Sysmon configuration captured the activity.

The work was performed on a Windows 10 Pro endpoint using PowerShell 7.7.1, native Windows Registry tools, and Sysmon.

## Lab Environment

| Attribute | Details |
|---|---|
| Hostname | `DESKTOP-9MMM37V` |
| Operating System | Windows 10 Pro |
| OS Build | 26300 |
| Architecture | 64-bit |
| PowerShell | 7.7.1 |
| Sysmon Service | Running |
| Wazuh Agent | Running |
| Microsoft Defender Service | Running |
| Workspace | `C:\EPP-EDR-Labs\Step03-Lab04` |
| Investigation Date | 23 December 2026 |

## Investigation Scope

The investigation covered:

- Enumeration of selected Registry hives.
- Examination of user activity artifacts.
- Inspection of removable storage and mounted-device references.
- Export of selected Registry keys using `reg.exe`.
- Review of Sysmon Registry events.
- Controlled Registry key creation and removal.
- Evidence inventory and SHA256 integrity hashing.

## Registry Artifacts Examined

| Artifact | Registry location | Purpose |
|---|---|---|
| RecentDocs | `HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\RecentDocs` | Recently referenced documents |
| TypedPaths | `HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\TypedPaths` | Paths entered through File Explorer |
| RunMRU | `HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\RunMRU` | Commands entered through the Run dialog |
| UserAssist | `HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\UserAssist` | Application execution-related artifacts |
| USBSTOR | `HKLM\SYSTEM\CurrentControlSet\Enum\USBSTOR` | USB storage device enumeration |
| MountedDevices | `HKLM\SYSTEM\MountedDevices` | Volume and device mappings |
| MountPoints2 | `HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\MountPoints2` | User-specific mounted volume references |

## Key Findings

### 1. User Activity Artifacts

- `TypedPaths` contained five entries referencing `D:\`, `D:\Rocky-Linux-Backup`, and Rocky Linux recovery-related paths.
- `RecentDocs` contained `MRUListEx` and 150 indexed entries.
- `RunMRU` was empty, with no recent Run dialog entries recorded in the examined artifact.
- UserAssist collection was not confirmed in the final evidence inventory.

The presence of these entries establishes that the artifacts were recorded in the examined user profile. It does not independently establish who performed each action or when every individual action occurred.

### 2. Removable Storage and Mounted Devices

- `MountedDevices` contained mappings for local volumes and virtual DVD-ROM devices.
- A mapping identified a SanDisk Cruzer Blade USB Mass Storage device.
- The queried `USBSTOR` Registry path was reported as unavailable.
- `MountPoints2` contained multiple volume-related entries.

The difference between the MountedDevices result and the unavailable USBSTOR path was retained as an investigative limitation. The two artifacts provide different types of information and should not be treated as interchangeable.

### 3. Sysmon Registry Telemetry

The collected Registry telemetry included Event IDs 12 and 13.

Observed activity included:

- Microsoft Edge Run key modification.
- McAfee-related Registry value modification.
- Windows service configuration value changes.
- Compatibility Assistant Registry activity.
- Microsoft Edge WebView cleanup RunOnce activity.
- Defender-related Image File Execution Options modification.

These events provide investigation leads. Their presence does not independently establish malicious activity.

### 4. Controlled Registry Test

A dedicated test key was created:

`HKCU\Software\LAB04_Registry_Forensics`

Three values were written:

- `LabName`
- `TestStatus`
- `TestNumber`

The key was exported successfully to a `.reg` file. No matching Sysmon events were captured for this custom Registry path under the active configuration.

The test key was subsequently removed, and cleanup verification confirmed its absence.

## Sysmon Event IDs

| Event ID | Description | Relevance |
|---|---|---|
| 12 | Registry object create/delete | Tracks Registry key and value creation or deletion |
| 13 | Registry value set | Tracks Registry value modifications |
| 14 | Registry key/value rename | Tracks Registry rename operations |

Sysmon visibility depends on the active configuration. Missing events do not establish that an operation did not occur.

## Evidence and Integrity

The investigation produced an evidence inventory containing 25 artifacts, including:

- System baseline information.
- Registry hive enumeration results.
- Registry exports.
- User activity artifact exports.
- Mounted-device information.
- Sysmon Registry event exports.
- Controlled-test evidence.
- Cleanup verification.

SHA256 hashes were generated for the collected evidence files.

The empty controlled-test Sysmon CSV had the SHA256 hash:

`E3B0C44298FC1C149AFBF4C8996FB92427AE41E4649B934CA495991B7852B855`

This is the SHA256 hash of an empty file.

## Investigation Limitations

- HKLM top-level enumeration encountered an access-denied error in the standard-user context.
- The queried USBSTOR path was unavailable, despite a SanDisk device mapping in MountedDevices.
- RecentDocs entries were counted but their individual filenames were not fully decoded and validated.
- UserAssist collection was not confirmed in the final evidence inventory.
- No Sysmon events matched the controlled Registry test key.
- Registry artifacts alone do not prove user identity, intent, or malicious activity.

## Skills Demonstrated

- Windows Registry artifact identification.
- User activity artifact examination.
- Removable storage and mounted-device analysis.
- Sysmon Registry event interpretation.
- Controlled Registry testing.
- Evidence collection and preservation.
- SHA256 integrity validation.
- Forensic documentation and limitation reporting.

## Conclusion

This investigation demonstrated how Windows Registry artifacts and Sysmon telemetry can support endpoint forensic analysis.

The findings provided useful user activity and device-related leads, along with examples of Registry modifications by installed software and Windows components. The controlled test also demonstrated an important monitoring limitation: a successful Registry modification does not guarantee that the active Sysmon configuration will record it.

The investigation therefore emphasizes correlating multiple artifacts, validating telemetry coverage, and distinguishing recorded evidence from assumptions.
