# Investigation Notes – Windows Registry Forensics

## 1. Investigation Details

| Field | Value |
|---|---|
| Lab | Step 03 – Lab 04 |
| Investigation | Windows Registry Forensics |
| Hostname | `DESKTOP-9MMM37V` |
| User | `desktop-9mmm37v\dell` |
| Operating System | Windows 10 Pro |
| Build | 26300 |
| PowerShell | 7.7.1 |
| Investigation Date | 23 December 2026 |
| Start Time | 06:47:27 |
| Baseline Timestamp | 06:47:35 |
| Controlled Test | 07:14:41 |
| End Time | 07:17:07 |
| Recorded Duration | 00:29:39.8325003 |

The reported duration is retained as recorded in the investigation report.

## 2. Host Baseline

The following security services were running during baseline collection:

| Service | Status | Startup Type |
|---|---|---|
| Sysmon64 | Running | Automatic |
| WazuhSvc | Running | Automatic |
| WinDefend | Running | Automatic |

The workspace was created under:

`C:\EPP-EDR-Labs\Step03-Lab04`

Evidence was organized into baseline, Registry hive, user activity, USB artifact, event log, and controlled-test directories.

## 3. Registry Hive Enumeration

The investigation enumerated the following hives:

- `HKEY_CURRENT_USER`
- `HKEY_LOCAL_MACHINE`
- `HKEY_USERS`

### Results

**HKCU**

Top-level subkeys were successfully enumerated. The output included `Software`, `System`, `Environment`, `Microsoft`, `Network`, and other user configuration areas.

**HKLM**

Enumeration encountered:

`Requested registry access is not allowed.`

The error was preserved in `hklm-error.txt`. The output should not be interpreted as a complete HKLM inventory.

**HKU**

Loaded user and system profile subkeys were returned, including `.DEFAULT`, service-related SIDs, and the current user's SID.

## 4. User Activity Artifacts

### RecentDocs

Registry path:

`HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\RecentDocs`

Findings:

- `MRUListEx` was present.
- 150 indexed entries were identified.
- The exported `.reg` file was approximately 4.97 MB.
- The readable text export was approximately 5.7 KB.

The entries were counted, but the individual encoded filenames were not fully decoded and validated during this investigation.

### TypedPaths

Registry path:

`HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\TypedPaths`

Five values were identified:

| Value | Recorded path |
|---|---|
| url1 | `D:\Rocky-Linux-Backup` |
| url2 | `D:\` |
| url3 | `D:\Rocky-Recovery-Copy` |
| url4 | `D:\Rocky-Recovery-Copy\Rocky Linux 64-bit.vmx` |
| url5 | `D:\Rocky Linux 64-bit.vmx.lck` |

These entries indicate paths recorded in the current user's TypedPaths artifact. They do not independently establish file access, copying, or execution.

### RunMRU

Registry path:

`HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\RunMRU`

The examined artifact was empty. No recent Run dialog entries were identified in the collected output.

### UserAssist

The initial collection attempt experienced delays while enumerating Registry artifacts. The final evidence inventory did not contain a UserAssist output file.

**Assessment:** UserAssist collection remains incomplete. No conclusion about its contents should be made.

## 5. Removable Storage and Mounted Device Analysis

### MountedDevices

Registry path:

`HKLM\SYSTEM\MountedDevices`

The exported data contained mappings associated with:

- Local fixed disk partitions `C:` and `D:`.
- A virtual DVD-ROM mapped to `F:`.
- Two virtual DVD-ROM volume GUIDs.
- A volume GUID associated with a SanDisk Cruzer Blade USB Mass Storage device.

The SanDisk mapping was identified as:

`USBSTOR#Disk&Ven_SanDisk&Prod_Cruzer_Blade&Rev_1.27#4C530001250320107264&0`

### USBSTOR

The queried path:

`HKLM\SYSTEM\CurrentControlSet\Enum\USBSTOR`

was reported as not found. A separate Registry query also returned an error indicating that the specified key or value could not be found.

This result does not negate the SanDisk mapping found in MountedDevices. The two artifacts are separate sources of device-related information.

### MountPoints2

Registry path:

`HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\MountPoints2`

The collected subkey listing included multiple volume GUID-related entries.

The available evidence does not establish the exact user actions associated with each volume.

## 6. Sysmon Registry Telemetry

The investigation collected Registry-related Sysmon events from the Operational channel.

Observed records included:

| Time | Event ID | Process | Registry activity |
|---|---:|---|---|
| 06:49:01 | 13 | `MsMpEng.exe` | Defender-related IFEO mitigation value modification |
| 06:50:14 | 13 | `setup.exe` | Microsoft Edge WebView cleanup RunOnce value |
| 06:50:17 | 12 | `svchost.exe` | Compatibility Assistant value deletion |
| 06:50:17 | 13 | `svchost.exe` | Compatibility Assistant value modification |
| 06:50:20 | 13 | `svchost.exe` | Compatibility Assistant value modification |
| 06:50:21 | 13 | `services.exe` | `IsolationSession\Start` value modification |
| 06:50:51 | 13 | `services.exe` | `IsolationSession\Start` value modification |
| 07:01:42 | 13 | McAfee `mc-fw-host.exe` | McAfee ETW volatile Registry value modification |
| 07:07:33 | 13 | `msedge.exe` | Microsoft Edge auto-launch Run value modification |

The table summarizes the selected records included in the investigation report. It is not a claim that these are every Registry event generated by the host.

### Interpretation

**Microsoft Edge**

The collected telemetry showed a Run key value associated with Microsoft Edge auto-launch and a separate RunOnce cleanup entry. These are consistent with application startup and cleanup configuration, but the event records alone do not establish whether the configuration was expected.

**McAfee**

A Registry value under the McAfee product path was modified by `mc-fw-host.exe`. The path and process association suggest product-related activity. The event label alone does not establish malicious behavior.

**Windows services**

Two changes to the `IsolationSession\Start` value were recorded. The value changed from `2` to `3` in the collected records. The underlying service purpose and reason for the changes were not independently established in this lab.

**Compatibility Assistant**

A value associated with `copilotapp_proxy.exe` was deleted and subsequently set. This is a Registry modification lead, not proof of application compromise.

**Defender-related IFEO**

A modification was recorded under:

`HKLM\...\Image File Execution Options\DefenderAgentScan.exe\MitigationOptions`

The event should be retained for contextual review. Its presence alone does not establish Defender tampering or evasion.

## 7. Controlled Registry Test

A dedicated test key was created:

`HKCU\Software\LAB04_Registry_Forensics`

Values:

| Value name | Type | Data |
|---|---|---|
| LabName | String | `LAB04_Registry_Forensics` |
| TestStatus | String | `Controlled Registry Test` |
| TestNumber | DWORD | `404` |

The test key was exported to:

`evidence\controlled-test\LAB04-test-registry.reg`

The export confirmed the three values were present.

### Sysmon validation

The controlled-test Sysmon CSV was zero bytes. No matching events were captured for the custom test path under the active Sysmon configuration.

This does not mean the Registry modification failed. The exported Registry file confirms that the key and values existed at the time of export.

### Cleanup

The test key was removed. The cleanup status file confirmed:

`Controlled test Registry key successfully removed.`

No existing Registry entries were intentionally modified or deleted as part of the controlled test.

## 8. Evidence Integrity

The investigation report records 25 evidence artifacts with file sizes, timestamps, and SHA256 hashes.

Selected examples:

| Evidence file | SHA256 |
|---|---|
| `RecentDocs.reg` | `E91E0A854DD82221BE754508B9ED500BCF05942136BC47C5021EBA5036EFAB05` |
| `TypedPaths.reg` | `012A46C5E352E758A4F1F595A376E6E4C34FCDD59310937AAC90834475D6F19F` |
| `MountedDevices.reg` | `50EB8413C829E2096A5329819C734087B949804895593A313BF7067955733E71` |
| `sysmon-registry-events.csv` | `51056712DF09C4E1F9AB19A46EE45E77F22363AE37918A88671C4B2F9052FA90` |
| `LAB04-test-registry.reg` | `28A1ED12C35216881EAE53DE91288FE640D527D0A8B57C2D509A65861E974508` |
| `sysmon-test-events.csv` | `E3B0C44298FC1C149AFBF4C8996FB92427AE41E4649B934CA495991B7852B855` |

The last hash is the standard SHA256 value for an empty file.

The complete evidence inventory and hash manifest should be retained with the original lab evidence.

## 9. Investigation Assessment

### Confirmed observations

- HKCU and HKU top-level enumeration returned results.
- HKLM enumeration encountered an access-denied error.
- RecentDocs contained 150 indexed entries.
- TypedPaths contained five recorded path values.
- RunMRU was empty in the examined artifact.
- MountedDevices contained a SanDisk Cruzer Blade USB storage mapping.
- The queried USBSTOR path was unavailable.
- Sysmon recorded multiple Registry modifications.
- The controlled Registry key was exported and subsequently removed.
- No matching Sysmon event was captured for the controlled test key.

### Leads requiring further validation

- Decode and validate the RecentDocs entries.
- Correlate the SanDisk MountedDevices mapping with other available device artifacts.
- Review the purpose and context of the `IsolationSession` Registry changes.
- Validate the McAfee and Defender-related Registry modifications against expected product behavior.
- Complete UserAssist collection if it is required for the investigation.

### Not established

- That any of the observed Registry changes were malicious.
- That a specific user copied data to or from the SanDisk device.
- That the RecentDocs entries represent successful file access.
- That Sysmon captured every Registry operation.
- That the controlled-test telemetry gap was caused by a specific Sysmon configuration rule.

## 10. Conclusion

The investigation demonstrated how Registry artifacts can provide useful context about user activity, mounted volumes, installed applications, and system configuration changes.

The strongest practical lesson was the importance of correlating different Registry sources. The SanDisk device mapping in MountedDevices, despite the unavailable USBSTOR path, illustrates why one missing artifact should not be treated as conclusive evidence.

The Sysmon review also demonstrated that Registry telemetry must be interpreted in process and configuration context. A successful controlled Registry modification without a corresponding Sysmon event highlights the need to validate monitoring coverage rather than assume it.
