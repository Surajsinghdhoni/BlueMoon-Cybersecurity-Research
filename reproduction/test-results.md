# BlueMoon Research — Experimental Validation

**Researcher:** Suraj Kumar Dhoni  
**Date:** 23 December 2026  
**Purpose:** Safe cybersecurity research and defensive detection validation.

## 1. Research Environment

### Ubuntu Research Workstation

- Operating system: Ubuntu 24.04.5 LTS
- Python version: 3.12.3
- Git version: 2.43.0
- Purpose: Source inspection, unit testing, evidence analysis and documentation.

### Windows Research Workstation

- Operating system: Windows 11 Home Single Language
- OS build: 26300
- Architecture: 64-bit
- Google Chrome: 159.0.8154.113
- Sysmon: Installed, signature verified and service running.
- Purpose: Collection of genuine process creation telemetry.

## 2. Safety and Research Scope

The experiments were limited to source inspection, offline unit testing, synthetic telemetry analysis and benign Windows process creation.

No vulnerable browser was deliberately installed, no security updates were removed, and no exploit payload, process injection or privilege escalation was executed.

## 3. Reference Repository

Repository:

https://github.com/AmpedWasTaken/BlueMoon-Windows-Exploit-Chain

Reference commit:

`919a14e45da7bac4fa7dc8bc9d0ffe8e5fcd9b55`

The original repository commit was recorded to support reproducibility.

## 4. Baseline Testing and Debugging

The initial Python unit test execution produced an ImportError.

The test module attempted to import a function named `time_near`, whereas the implementation defined the function as `near`.

### Root Cause

An inconsistent function name between the implementation and its corresponding test module prevented the detection test suite from loading.

### Corrective Action

The original test file was preserved. Two references to `time_near` were replaced with `near` in `tests/test_hunt_chain.py`.

The detection implementation was not modified.

### Results

| Metric | Baseline | Corrected |
|---|---|---|
| Tests reported | 4 | 14 |
| Successful tests | 3 | 14 |
| Errors | 1 | 0 |
| Overall result | FAILED | OK |

The corrected test suite completed in 0.053 seconds.

### Supporting Evidence

- evidence/reference-commit.txt
- evidence/baseline-tests.txt
- evidence/test_hunt_chain.original.py
- evidence/test-fix.diff
- evidence/corrected-tests.txt

## 5. Synthetic Telemetry Validation

The repository-supplied NDJSON fixture was analysed using the offline Python detection tool.

The fixture contained two synthetic process creation events:

- A browser launching a command interpreter.
- Windows Explorer launching Notepad.

### Observed Results

- Events analysed: 2
- Alerts generated: 1
- Classification: heuristic_requires_review
- CVE exploitation proven: False

The result demonstrated that the detection tool identified the intended browser-to-shell relationship while ignoring the unrelated Notepad event.

Supporting evidence:

- evidence/synthetic-findings.json
- evidence/synthetic-sha256.txt

## 6. Genuine Windows Telemetry Validation

Microsoft Sysmon was installed after verifying the executable's digital signature.

A controlled benign command was executed from Administrator PowerShell:

`cmd.exe /c echo BlueMoon-Lab-Validation`

### Observed Event

| Field | Value |
|---|---|
| Event ID | 1 |
| Event Record ID | 138 |
| Date | 23 December 2026 |
| Process | cmd.exe |
| Parent process | powershell.exe |
| Process ID | 15044 |
| Parent process ID | 22332 |
| Integrity level | High |

The High integrity level was expected because the parent PowerShell session was already elevated. It does not demonstrate privilege escalation.

The selected event was exported into NDJSON format with the username redacted.

### Detection Results

- Events analysed: 1
- Alerts generated: 0

The result matched the expected negative control because the parent process was PowerShell rather than a browser.

## 7. Evidence Integrity

SHA-256 hashing was used to record the integrity of the synthetic fixture, detection results and exported Windows telemetry.

The Windows telemetry hash was calculated before transfer and recalculated after extraction on Ubuntu.

Both values matched:

`b5e2ad556da7c129eb36da05495f9a276832c0765805642a653c9d21cca5adc2`

Supporting evidence:

- evidence/windows-transfer-verification.txt
- evidence/windows/BlueMoon-Evidence/real-sysmon-sha256.txt
- evidence/real-findings.json

## 8. V8 Patch Metadata Verification

The GitHub API was used to retrieve metadata for the upstream V8 commit:

`e0562d87ad9c17042b581582c99237d798572e67`

Commit subject:

[compiler] Don't inline Array.prototype.sort on mixed elements kinds

Author timestamp: 2026-08-07T06:52:18Z

The returned metadata contained the three expected compiler and regression test file paths.

This confirms the retrieved commit metadata and its consistency with the reference documentation. It does not constitute execution of the official V8 regression test or independent verification through a local V8 Git object database.

Supporting evidence:

- evidence/v8-upstream-commit.json
- evidence/v8-patch-sha256.txt

## 9. Experimental Comparison

| Parameter | Synthetic | Genuine Windows |
|---|---|---|
| Events analysed | 2 | 1 |
| Alerts generated | 1 | 0 |
| Expected result achieved | Yes | Yes |
| CVE exploitation demonstrated | No | No |

## 10. Limitations

- The complete BlueMoon exploit chain was not reproduced.
- The official V8 regression test was not executed.
- Native Windows observer compilation was not performed.
- No debugger or sanitizer crash evidence was collected.
- The Sigma rule was not independently deployed or tested in a SIEM.
- The genuine telemetry sample contains only one controlled benign event.
- Detection accuracy against real BlueMoon attacks cannot be established from these experiments.
- Specific CVE patch status requires separate vendor advisory verification.

## 11. Conclusion

The experiments successfully validated the reference Python detection tool against synthetic data and a genuine benign Windows event. A test-suite naming defect was identified, documented and corrected.

The results demonstrate practical debugging, defensive telemetry collection, process relationship analysis and evidence integrity verification without executing the original exploit chain.
