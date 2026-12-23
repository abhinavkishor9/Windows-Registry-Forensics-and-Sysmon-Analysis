# Investigation Timeline – Windows Registry Forensics

**Host:** `DESKTOP-9MMM37V`  
**Date:** 23 December 2026  
**Workspace:** `C:\EPP-EDR-Labs\Step03-Lab04`

## 1. Investigation Timeline

| Time | Activity | Observation |
|---|---|---|
| 06:46:40 | Workspace preparation | Workspace structure created. |
| 06:47:27 | Investigation started | Start time recorded. |
| 06:47:35 | Baseline collection | System information, PowerShell version, user, and security service status collected. |
| 06:49:06 | Registry hive enumeration | HKCU and HKU subkeys collected; HKLM enumeration encountered an access-denied error. |
| 06:49:01 | Sysmon Registry event | Defender-related IFEO Registry value modification recorded. |
| 06:50:14 | Sysmon Registry event | Microsoft Edge WebView cleanup RunOnce value modification recorded. |
| 06:50:17–06:50:20 | Sysmon Registry events | Compatibility Assistant Registry value deletion and modifications recorded. |
| 06:50:21–06:50:51 | Sysmon Registry events | `IsolationSession\Start` Registry value modifications recorded. |
| 07:00:24 | User activity collection | RecentDocs and RunMRU text outputs written. |
| 07:01:42 | Sysmon Registry event | McAfee-related Registry value modification recorded. |
| 07:07:33 | Sysmon Registry event | Microsoft Edge auto-launch Run value modification recorded. |
| 07:10:50 | USB artifact examination | USBSTOR path reported as unavailable. |
| 07:10:56 | Mounted device examination | MountedDevices information collected. |
| 07:11:03 | MountPoints2 examination | User-specific mount point subkeys exported. |
| 07:12:02–07:12:03 | Registry exports | RecentDocs, TypedPaths, RunMRU, and MountedDevices exports completed successfully. |
| 07:13:06–07:13:11 | Sysmon event export | Registry event CSV and text exports generated. |
| 07:14:25 | Controlled test export | Dedicated Registry test key exported to `.reg` format. |
| 07:14:41 | Controlled test timestamp | Test creation timestamp recorded. |
| 07:15:28 | Sysmon test validation | No matching event records captured; CSV remained empty. |
| 07:16:27 | Cleanup verification | Controlled Registry test key confirmed removed. |
| 07:17:07 | Investigation ended | End time recorded. |

## 2. Timeline Interpretation

The investigation began with host baseline collection and Registry hive enumeration. The HKLM enumeration limitation was documented while the available HKCU and HKU results were retained.

User activity and device-related artifacts were subsequently examined. The TypedPaths export contained five path entries, while MountedDevices contained a SanDisk Cruzer Blade device mapping. The queried USBSTOR path was unavailable, so the device-related results were retained as separate observations.

Sysmon Registry telemetry included several application and system-related Registry modifications. These events were reviewed as investigation leads rather than confirmed malicious activity.

The controlled Registry test demonstrated that the key could be created and exported, but no corresponding Sysmon event was captured. The test key was then removed and cleanup was verified.

## 3. Timeline Limitations

- Sysmon event timestamps represent recorded event times, not necessarily the start of the underlying application activity.
- The timeline includes selected Registry events from the collected report, not every Registry operation on the host.
- UserAssist collection was not confirmed.
- The individual RecentDocs filenames were not fully decoded.
- The investigation report's recorded duration is retained as supplied; the start and end timestamps should be used when independently calculating elapsed time.

## 4. Conclusion

The timeline provides a chronological view of evidence acquisition, observed Registry activity, controlled testing, and cleanup. It helps separate host activity from investigator-generated test activity and supports later correlation with other endpoint telemetry.
