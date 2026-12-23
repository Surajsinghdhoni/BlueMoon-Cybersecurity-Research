# BlueMoon Exploit Chain — Cybersecurity Research Report

**Researcher:** Suraj Kumar Dhoni  
**Submission date:** 24 December 2026  
**Assignment:** BlueMoon Cybersecurity Hiring Challenge — Round 2  
**Research scope:** Vulnerability research, safe experimental validation, security boundary analysis, detection and mitigation.

---

## 1. Executive Summary

This research investigates three publicly disclosed vulnerabilities associated with the reported BlueMoon Chrome and Windows exploit chain.

The investigation combines vendor-provided vulnerability records, upstream V8 patch metadata, reference repository inspection, Python unit testing, synthetic process telemetry and genuine Windows Sysmon evidence.

The experimental work identified and corrected a test compatibility issue in the reference repository. Following the correction, all 14 Python unit tests passed.

Behavioral detection was evaluated against two synthetic process creation events and one genuine benign Windows process creation event. The synthetic dataset generated one heuristic alert, while the genuine benign event generated no alerts.

The research demonstrates defensive analysis and evidence-based validation without executing weaponized exploits or compromising operating system security boundaries.

## 2. Research Objectives

- Investigate the three vulnerabilities associated with BlueMoon.
- Identify vulnerability classifications, affected versions and remediation requirements.
- Examine browser and operating system security boundaries.
- Perform safe and reproducible experimental validation.
- Evaluate behavioral detection opportunities.
- Preserve evidence integrity and document research limitations.

## 3. Research Environment

### Ubuntu Research Workstation

- Operating system: Ubuntu 24.04.5 LTS
- Python: 3.12.3
- Git: 2.43.0
- Purpose: Source inspection, unit testing, evidence analysis and documentation.

### Windows Telemetry Workstation

- Operating system: Windows 11 Home Single Language
- OS build: 26300
- Architecture: 64-bit
- Browser: Google Chrome 159.0.8154.113
- Telemetry provider: Microsoft Sysmon
- Event category: Process Creation, Event ID 1

Chrome reported that it was up to date at the time of observation. Windows update information was collected separately. Complete Windows patch applicability was not independently established.

## 4. Vulnerability Research Summary

### CVE-2026-85046

- Component: Google Chrome V8
- Vulnerability: Type confusion
- Classification: CWE-843
- Chromium severity: High
- Affected Chrome versions: Prior to 152.0.7977.82
- Publication date: 3 September 2026

The vendor CVE record describes arbitrary code execution inside the sandbox through crafted web content.

The referenced upstream V8 patch addresses unsafe optimization assumptions involving Array.prototype.sort and mixed array element representations.

The upstream commit metadata was independently retrieved through the GitHub API.

Commit:

`e0562d87ad9c17042b581582c99237d798572e67`

The returned metadata identified compiler changes in TurboFan and Maglev, together with an upstream regression test.

Confidence: High for vendor classification and retrieved commit metadata. Runtime reproduction was not performed.

### CVE-2026-87491

- Component: Google Chrome V8
- Vulnerability: Out-of-bounds write
- Classification: CWE-787
- Chromium severity: Medium
- Affected Chrome versions: Prior to 153.0.8010.36
- Publication date: 9 September 2026

The vendor record describes arbitrary code execution inside the sandbox through crafted web content.

The reference repository associates this vulnerability with a separate WebAssembly-related security boundary in the reported campaign.

The vendor vulnerability classification was retrieved directly. Detailed campaign-specific mechanisms remain dependent on referenced research.

Confidence: High for vendor classification; source-dependent for campaign-specific technical details.

### CVE-2026-85880

- Component: Windows Advanced Local Procedure Call (ALPC)
- Vulnerability: Local elevation of privilege
- Classifications: CWE-122 and CWE-908
- CVSS 3.1 base score: 7.8
- Severity: High
- Publication date: 8 September 2026

The Microsoft CVE record describes a heap-based buffer overflow allowing an authorized attacker to elevate privileges locally.

Affected products include specified Windows 10 and Windows Server releases. Exact affected version ranges are documented in the detailed vulnerability analysis.

Confidence: High for vendor-provided vulnerability classification and affected-product information.

## 5. Security Boundary Analysis

The reported campaign illustrates the importance of multiple independent security controls:

1. JavaScript engine memory safety.
2. V8 internal isolation mechanisms.
3. Browser renderer process isolation.
4. Browser broker access controls.
5. Windows process and operating system privilege boundaries.

A vulnerability affecting one layer does not automatically demonstrate compromise of every subsequent layer.

The campaign-specific chain is treated as reported research rather than an independently reproduced attack.

Detailed analysis is available in `research/security-boundaries.md`.

## 6. Experimental Validation

### Experiment 1 — Reference Repository Testing

Reference repository:

https://github.com/AmpedWasTaken/BlueMoon-Windows-Exploit-Chain

Reference commit:

`919a14e45da7bac4fa7dc8bc9d0ffe8e5fcd9b55`

The initial unit test execution encountered an ImportError because a test referenced a function name that was unavailable in the implementation.

The test reference was corrected from `time_near` to `near`. The original test and modification diff were preserved.

Following the correction:

- Tests executed: 14
- Tests passed: 14
- Failures: 0
- Errors: 0
- Execution time: 0.053 seconds

This correction addressed test compatibility rather than modifying the underlying vulnerability or detection implementation.

Evidence:

- `evidence/baseline-tests.txt`
- `evidence/corrected-tests.txt`
- `evidence/test-fix.diff`
- `evidence/test_hunt_chain.original.py`

### Experiment 2 — Synthetic Telemetry

The supplied synthetic fixture contained two process creation events.

Results:

- Events analyzed: 2
- Alerts generated: 1
- Classification: Heuristic requiring review
- CVE exploitation proven: False

The alert identified an unusual browser-to-command-interpreter relationship.

The fixture contained a benign test command. The alert therefore demonstrates behavioral rule activation, not malicious activity or confirmed exploitation.

Evidence:

- `evidence/synthetic-findings.json`
- `evidence/synthetic-sha256.txt`

### Experiment 3 — Genuine Windows Telemetry

Microsoft Sysmon was installed after verifying the executable's digital signature.

A controlled benign command generated a genuine Windows process creation event.

Observed information included:

- Event ID: 1
- Event Record ID: 138
- Process image: cmd.exe
- Parent process: powershell.exe
- Integrity level: High

The high integrity level was consistent with execution from an administrative PowerShell session and was not evidence of privilege escalation.

The selected event was exported with the username redacted and transferred to Ubuntu for analysis.

Results:

- Events analyzed: 1
- Alerts generated: 0

The absence of an alert was consistent with the tested browser-child detection condition.

Evidence:

- `evidence/windows/BlueMoon-Evidence/real-sysmon.ndjson`
- `evidence/real-findings.json`
- `evidence/windows-transfer-verification.txt`

### Experiment 4 — Upstream Patch Metadata Verification

The V8 upstream commit metadata was retrieved using the GitHub API.

The returned commit identifier, commit title and changed file paths matched the reference repository documentation.

The downloaded JSON was preserved and hashed.

This experiment verifies retrieved source metadata. It does not establish successful execution of the official V8 regression test.

Evidence:

- `evidence/v8-upstream-commit.json`
- `evidence/v8-patch-sha256.txt`

## 7. Detection and Mitigation

The evaluated detection methodology focuses on unusual browser-child process creation.

Recommended defensive controls include:

- Collecting Windows process creation telemetry.
- Correlating process identifiers and parent-child relationships.
- Investigating unexpected browser-initiated command interpreters.
- Maintaining supported and updated browser versions.
- Applying applicable Windows security updates.
- Enforcing least privilege.
- Using endpoint detection and response monitoring.
- Preserving relevant evidence during incident investigation.

Behavioral alerts should be reviewed alongside additional endpoint, browser and network evidence.

A process relationship alone cannot establish exploitation of a specific CVE.

Detailed recommendations are available in `detection/detection-and-mitigation.md`.

## 8. Evidence Integrity

SHA-256 hashing was used to support evidence integrity verification.

Preserved evidence includes:

- Original and corrected unit test results.
- Reference repository commit identifier.
- Test modification diff.
- Synthetic detection results.
- Genuine Windows telemetry.
- Windows environment information.
- Sysmon signature and service information.
- Retrieved vendor CVE records.
- Upstream V8 commit metadata.

The Windows telemetry file produced matching SHA-256 values before and after transfer to Ubuntu.

Matching hashes demonstrate consistency of the compared file contents, not independent proof of every claim contained within those files.

## 9. Limitations

- The complete BlueMoon exploit chain was not reproduced.
- No vulnerable browser or Windows kernel was intentionally exploited.
- The official V8 regression test was not executed.
- No native V8 debug build or debugger trace was produced.
- The reference repository's native Windows observer was not independently compiled.
- No independent renderer compromise, sandbox escape or privilege escalation was demonstrated.
- The detection evaluation used a limited sample of three total events.
- Detection accuracy and false-positive rates cannot be generalized from this sample.
- Campaign-specific technical claims require independent review of the original incident research.
- Windows patch applicability requires additional vendor-specific verification.

These limitations distinguish directly observed results from source-based conclusions and untested hypotheses.

## 10. Conclusion

The research established a documented defensive investigation of the reported BlueMoon vulnerabilities.

The practical results include successful Python unit testing after a documented compatibility correction, retrieval of vendor CVE records, upstream patch metadata verification, synthetic behavioral detection and genuine Windows Sysmon telemetry analysis.

The investigation demonstrates vulnerability research, debugging, evidence preservation, cross-platform analysis and defensive detection methodology.

The results support the evaluated detection behavior within the limited experimental scope. They do not establish successful exploitation or complete reproduction of the reported attack chain.

## 11. References

1. CVE-2026-85046  
   https://www.cve.org/CVERecord?id=CVE-2026-85046

2. CVE-2026-87491  
   https://www.cve.org/CVERecord?id=CVE-2026-87491

3. CVE-2026-85880  
   https://www.cve.org/CVERecord?id=CVE-2026-85880

4. Microsoft Security Response Center  
   https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-85880

5. V8 upstream patch  
   https://github.com/v8/v8/commit/e0562d87ad9c17042b581582c99237d798572e67

6. Proofpoint campaign research, as referenced by the supplied repository  
   https://www.proofpoint.com/us/blog/threat-insight/once-bluemoon-multiple-state-aligned-threat-actors-rapidly-adopt-novel-exploit

7. Volexity campaign research, as referenced by the supplied repository  
   https://www.volexity.com/blog/2026/09/09/mind-the-patch-gap-multiple-chinese-threat-actors-chain-0-day-exploits-in-chrome-windows/

8. Microsoft Sysmon documentation  
   https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon

9. Reference research repository  
   https://github.com/AmpedWasTaken/BlueMoon-Windows-Exploit-Chain

---

**End of Report**
