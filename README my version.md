# Windows-Registry-Forensics-and-Sysmon-Analysis
## Overview
### 1. What Is the Windows Registry?

The Windows Registry is a hierarchical database used by Windows to store operating system, hardware, user, application, and service configuration.

It is an important source of forensic information because Windows and installed applications continuously read and modify Registry values during normal operation.

During an endpoint investigation, Registry artifacts can help reconstruct aspects of system configuration, user activity, application behavior, and device history.

### 2. Registry Structure

The Registry is organized into keys, subkeys, and values.

- **Key:** A container for Registry values and other subkeys.
- **Subkey:** A nested key within another key.
- **Value:** Stores a particular configuration item or data.
- **Data:** The actual content associated with a Registry value.

Common Registry hives include:

| Hive | Purpose |
|---|---|
| HKLM | System-wide configuration |
| HKCU | Current user's configuration |
| HKU | Loaded user profiles |
| HKCR | File associations and COM configuration |
| HKCC | Current hardware profile |

### 3. Registry Artifacts in Digital Forensics

Different Registry locations provide different types of investigative context.

#### User Activity

- **RecentDocs:** May contain recently referenced document names and associated metadata.
- **TypedPaths:** May record paths entered through File Explorer.
- **RunMRU:** May contain commands entered through the Windows Run dialog.
- **UserAssist:** May contain application execution-related records associated with Windows Explorer.

These artifacts do not independently prove successful execution or access.

#### Device History

- **USBSTOR:** Can contain enumeration information for USB storage devices.
- **MountedDevices:** Stores mappings between volume identifiers and device-related information.
- **MountPoints2:** Can contain user-specific references to mounted volumes.

Device artifacts should be correlated. A missing entry in one Registry location does not prove that a device was never connected.

### 4. Registry Data Types

Common Registry data types include:

| Type | Description |
|---|---|
| REG_SZ | String |
| REG_EXPAND_SZ | Expandable string |
| REG_BINARY | Binary data |
| REG_DWORD | 32-bit integer |
| REG_QWORD | 64-bit integer |
| REG_MULTI_SZ | Multiple strings |

Understanding the value type helps an investigator interpret the stored data correctly.

### 5. Registry LastWrite Time

A Registry key can have a LastWrite timestamp representing the last recorded modification to that key.

Important distinctions:

- A key's LastWrite time is not an individual value's creation time.
- Reading a key does not normally update its LastWrite time.
- A key modification timestamp does not identify the user or process responsible.
- Exporting a `.reg` file does not preserve all original Registry forensic metadata.

For deeper forensic work, original Registry hive files and appropriate forensic tooling may be necessary.

### 6. Sysmon Registry Monitoring

Sysmon can provide event-based visibility into selected Registry operations.

| Event ID | Description |
|---|---|
| 12 | Registry object creation and deletion |
| 13 | Registry value set |
| 14 | Registry key/value rename |

These events can help correlate Registry changes with the process responsible for the operation.

For example, an Event ID 13 record may provide:

- Event timestamp.
- Process image.
- Process ID.
- Target Registry object.
- Registry value name.
- Recorded value details.

However, Sysmon does not automatically capture every Registry operation. Visibility depends on the active configuration and its include/exclude rules.

### 7. Registry Forensics and Threat Detection

Registry activity may be relevant to investigations involving:

- Persistence mechanisms.
- Application installation and configuration.
- Security product configuration changes.
- User activity reconstruction.
- Removable storage usage.
- Application compatibility behavior.
- System and service configuration changes.

The same Registry operation may be legitimate or suspicious depending on context.

For example, a Run key modification by an installed application may be expected. The same type of modification by an unknown executable in an unusual location may deserve investigation.

### 8. Evidence Preservation

Registry evidence should be collected and handled carefully.

Common approaches include:

- PowerShell Registry provider for targeted inspection.
- `reg.exe export` for selected Registry key exports.
- Original Registry hive acquisition for deeper forensic analysis.
- SHA256 hashing to document file integrity.
- Separate evidence, analysis, and reporting directories.

A `.reg` export is useful for preserving selected key data, but it is not a complete forensic image of the original Registry hive.

### 9. Evidence Versus Assumption

A sound Registry investigation distinguishes between:

- **Confirmed:** Directly supported by the collected artifact or event.
- **Plausible:** Consistent with the available evidence but requiring further validation.
- **Unknown:** Not established by the collected evidence.

Examples:

- A MountedDevices mapping identifies a device-related reference; it does not prove that a particular user copied files.
- A RecentDocs entry indicates a recorded document reference; it does not prove successful access at a specific time.
- A Sysmon Registry event records an operation; it does not automatically establish malicious intent.
- A missing Registry key does not prove that the associated activity never occurred.

### Conclusion

Windows Registry forensics provides valuable context for endpoint investigations, but Registry artifacts must be interpreted carefully.

The strongest analysis comes from correlating user activity artifacts, device mappings, Registry exports, process information, and Sysmon telemetry while documenting collection gaps and evidentiary limitations.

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

## Lab Objectives

### Primary Objectives

1. **Understand Windows Registry structure**
   - Identify the major Registry hives and their purposes.
   - Understand the relationship between keys, subkeys, values, and data types.

2. **Examine user activity artifacts**
   - Inspect RecentDocs, TypedPaths, RunMRU, and UserAssist.
   - Identify what each artifact can reveal and understand its forensic limitations.

3. **Investigate removable storage references**
   - Examine USBSTOR, MountedDevices, and MountPoints2.
   - Identify device-related information and understand why multiple artifacts should be correlated.

4. **Collect and preserve Registry evidence**
   - Use PowerShell and `reg.exe` to inspect and export selected Registry data.
   - Maintain a structured evidence directory.
   - Generate SHA256 hashes for collected files.

5. **Analyze Registry modification telemetry**
   - Review Sysmon Event IDs 12, 13, and 14.
   - Interpret process and Registry target information.
   - Distinguish normal application activity from events requiring additional investigation.

6. **Validate Registry monitoring**
   - Perform a controlled Registry modification in a dedicated test location.
   - Export and verify the test values.
   - Check whether Sysmon captures the operation.
   - Remove the test key and verify cleanup.

7. **Apply forensic reasoning**
   - Distinguish direct evidence from assumptions.
   - Document access restrictions, missing artifacts, and telemetry gaps.
   - Avoid classifying Registry activity as malicious without supporting context.

### Expected Learning Outcomes

By completing this lab, the learner should be able to:

- Identify common Windows Registry forensic artifacts.
- Explain how user activity and device-related Registry locations support investigations.
- Examine Registry modification events using Sysmon.
- Preserve selected Registry evidence and verify file integrity.
- Recognize the limitations of Registry exports and event-based telemetry.
- Produce an evidence-based investigation report with clear findings and unresolved questions.

## Lab Scenario

### Scenario

A Windows endpoint is being reviewed as part of a routine endpoint forensic investigation. The objective is to understand what useful historical information can be recovered from the Windows Registry and whether the available Registry telemetry provides sufficient visibility into system and user activity.

The investigator has access to the endpoint and its existing Sysmon Operational event log. No confirmed malware infection or security incident has been established.

The investigation focuses on user activity records, mounted-device references, and Registry modifications made by Windows components and installed applications.

### Investigation Requirements

The investigator must:

1. Examine selected Registry hives and document any access restrictions.
2. Review user activity artifacts to identify recorded paths, document references, and Run dialog history.
3. Examine removable storage and mounted-device Registry locations.
4. Export selected Registry keys to preserve the collected information.
5. Review Sysmon Registry events and identify the processes responsible for recorded changes.
6. Perform a harmless Registry modification in a dedicated test location to validate monitoring coverage.
7. Remove the controlled test key and verify cleanup.
8. Generate an evidence inventory and SHA256 hash manifest.

### Investigation Considerations

The presence of a Registry artifact does not automatically establish malicious activity. A recorded path does not prove that a file was opened, and a device mapping does not prove that a user transferred data.

Similarly, a Sysmon detection label should not be treated as a confirmed threat classification. The investigator must consider the process, target Registry location, operation, and surrounding context.

Missing artifacts and telemetry gaps must also be documented. An unavailable Registry path or an empty event export should not be interpreted as proof that the corresponding activity never occurred.

### Expected Deliverable

The investigation should produce a structured evidence collection, selected Registry exports, Sysmon event analysis, controlled-test results, cleanup verification, and an investigation report.

The final assessment should distinguish confirmed observations from potential leads and unresolved questions, demonstrating a careful and evidence-driven approach to Windows Registry forensics.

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

