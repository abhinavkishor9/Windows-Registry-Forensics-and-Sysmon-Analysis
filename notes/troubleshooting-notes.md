# Troubleshooting Notes – Windows Registry Forensics

This document records the issues encountered during Step 03 – Lab 04, along with the resolution or investigative handling used.

## 1. Registry Hive Enumeration – Access Denied

### Issue

The following command returned:

```text
Get-ChildItem: Requested registry access is not allowed.
```

The error occurred during top-level Registry hive enumeration.

### Affected hive

The final investigation report recorded the access error for HKLM enumeration.

### Handling

- The error was preserved in `hklm-error.txt`.
- HKCU and HKU enumeration results were retained.
- The HKLM output was not treated as a complete inventory.
- Registry permissions were not modified to force access.

### Lesson

Registry access depends on the current security context and the permissions applied to individual keys. Running PowerShell as Administrator may provide access to additional locations, but elevation does not guarantee access to every protected Registry object.

Record access errors as collection limitations instead of silently treating inaccessible keys as empty.

## 2. User Activity Collection – Long Execution Time

### Issue

The original collection script used:

```powershell
Get-ChildItem -Path $Artifact.Value -Recurse
```

The command took a long time to complete, particularly while processing user activity Registry artifacts.

### Initial handling

The recursive enumeration was stopped with `Ctrl + C`.

The collection logic was then simplified to inspect the immediate Registry key and its direct subkeys instead of recursively traversing the entire tree.

### Lesson

Recursive Registry enumeration can be unnecessarily expensive for initial triage.

A more efficient approach is:

1. Check whether the Registry key exists.
2. Inspect its direct values.
3. Enumerate only immediate subkeys.
4. Expand into deeper locations only when the investigation requires it.

This reduces unnecessary traversal and makes it easier to identify which artifact causes delays.

## 3. UserAssist Collection – Incomplete Evidence

### Issue

The UserAssist artifact was included in the original collection plan, but the final evidence inventory did not contain a corresponding UserAssist output file.

### Handling

- The missing artifact was not interpreted as an empty UserAssist key.
- No conclusions were drawn about application execution from UserAssist.
- The collection was documented as incomplete.

### Lesson

A collection script being started does not prove that every artifact was successfully collected. Verify the output files and their contents before marking an artifact as acquired.

## 4. USBSTOR Path Not Found

### Issue

The queried Registry path:

```text
HKLM\SYSTEM\CurrentControlSet\Enum\USBSTOR
```

was reported as unavailable.

A separate Registry query also returned an error indicating that the specified key or value could not be found.

### Important observation

The MountedDevices export contained a volume mapping associated with:

```text
SanDisk Cruzer Blade USB Mass Storage
```

### Handling

Both results were retained.

The unavailable USBSTOR path was not used to conclude that no USB storage device had been associated with the endpoint.

### Lesson

Different Registry artifacts provide different views of device activity.

Correlate USBSTOR, MountedDevices, MountPoints2, and other available evidence. A missing key in one location does not invalidate a device reference in another.

## 5. Controlled Registry Test – No Sysmon Event

### Issue

The controlled Registry key was successfully created and exported, but:

```text
sysmon-test-events.csv
```

was zero bytes.

### Validation

The exported `.reg` file confirmed the following values:

- `LabName`
- `TestStatus`
- `TestNumber`

The cleanup verification also confirmed that the test key was removed.

### Interpretation

The Registry operation was completed, but no matching Sysmon event was captured for the custom test path under the active configuration.

Possible areas for further validation include:

- Whether the active Sysmon configuration monitors the tested Registry path.
- Whether the relevant Registry event rules include the operation.
- Whether event filtering excludes the target path.
- Whether the event query and collection window cover the test activity.

The investigation did not establish which of these explains the missing event.

### Lesson

Successful Registry modification and successful telemetry capture are two separate outcomes. Validate both independently.

## 6. Sysmon Event Labels and MITRE ATT&CK Tags

### Issue

Some collected Sysmon events contained rule labels associated with MITRE ATT&CK techniques, including:

- `T1060`
- `T1031`
- `T1050`
- `T1183`

### Handling

The events were reviewed using their process image, target Registry path, value name, and operation details.

The rule labels were treated as detection context rather than proof of malicious behavior.

### Lesson

A detection rule label or ATT&CK mapping is not a verdict. Investigate the process, Registry target, command line, software context, and surrounding activity before classifying an event.

## 7. Evidence Inventory and Empty Files

### Issue

The controlled-test Sysmon CSV was present in the evidence inventory but contained zero bytes.

### Validation

Its SHA256 hash was:

```text
E3B0C44298FC1C149AFBF4C8996FB92427AE41E4649B934CA495991B7852B855
```

This is the standard SHA256 hash of an empty file.

### Lesson

An exported file can exist even when the query returns no records. Record both file existence and file content status. Do not describe an empty event export as proof that no activity occurred.

## 8. General Forensic Handling

The following practices were reinforced during this lab:

- Preserve collection errors rather than hiding them.
- Avoid changing Registry permissions during evidence acquisition.
- Prefer targeted Registry enumeration over unnecessary recursion.
- Keep original `.reg` exports separate from analysis notes.
- Verify that each expected output file exists and contains data.
- Hash evidence after collection.
- Distinguish missing artifacts from empty artifacts.
- Correlate Registry evidence with process and event telemetry.
- Avoid treating detection labels as confirmation of malicious activity.

## Conclusion

The main challenges in this investigation involved Registry access restrictions, slow recursive enumeration, an unavailable USBSTOR path, and missing Sysmon telemetry for the controlled test.

These issues reinforced an important DFIR principle: collection limitations are part of the findings. Documenting what could not be collected is just as important as documenting what was successfully acquired.
