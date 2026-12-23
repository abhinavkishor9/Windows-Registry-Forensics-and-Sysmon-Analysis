# Investigation Timeline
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

