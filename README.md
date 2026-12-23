# BlueMoon Exploit Chain — Cybersecurity Research

**Researcher:** Suraj Kumar Dhoni  
**Assignment:** BlueMoon Cybersecurity Hiring Challenge — Round 2  
**Submission date:** 24 December 2026  
**Research approach:** Defensive vulnerability research and safe experimental validation.

## Project Overview

This project investigates three publicly disclosed vulnerabilities associated with the reported BlueMoon Chrome and Windows exploit chain.

The investigation focuses on vulnerability analysis, security boundaries, source verification, safe testing, Windows telemetry collection, behavioral detection and mitigation.

The project does not contain an independently developed weaponized exploit or claim successful reproduction of the complete attack chain.

## Vulnerabilities Investigated

| CVE | Component | Vulnerability | Severity |
| --- | --- | --- | --- |
| CVE-2026-85046 | Chrome V8 | Type confusion | High |
| CVE-2026-87491 | Chrome V8 | Out-of-bounds write | Medium |
| CVE-2026-85880 | Windows ALPC | Elevation of privilege | High — CVSS 7.8 |

Chrome severity ratings are based on Chromium classifications. The Windows severity is based on the Microsoft CVSS record.

## Main Research Deliverables

| Document | Description |
| --- | --- |
| [Final Research Report](research/final-report.md) | Consolidated research findings and conclusions |
| [Vulnerability Analysis](research/vulnerability-analysis.md) | Vulnerability classifications, affected versions and remediation |
| [Security Boundary Analysis](research/security-boundaries.md) | Browser isolation and operating system security boundaries |
| [Annotated Chain Diagram](research/annotated-chain-diagram.md) | Conceptual security boundaries and evidence confidence |
| [Experimental Validation](reproduction/test-results.md) | Testing methodology and observed experimental results |
| [Detection and Mitigation](detection/detection-and-mitigation.md) | Behavioral detection, mitigation and incident response recommendations |
| [Evidence](evidence/) | Supporting logs, metadata, checksums and experimental findings |

Readers should begin with the final research report.

## Research Environment

### Ubuntu Workstation

- Ubuntu 24.04.5 LTS
- Python 3.12.3
- Git 2.43.0

### Windows Workstation

- Windows 11 Home Single Language
- OS build 26300
- 64-bit architecture
- Google Chrome 159.0.8154.113
- Microsoft Sysmon

Ubuntu was used for source inspection, Python testing, evidence analysis and documentation.

Windows was used for genuine process creation telemetry collection.

## Experimental Results

| Experiment | Result |
| --- | --- |
| Initial Python testing | ImportError identified |
| Test compatibility correction | Documented and preserved |
| Corrected Python testing | 14 of 14 tests passed |
| Synthetic telemetry | 2 events analyzed, 1 heuristic alert |
| Genuine Windows telemetry | 1 benign event analyzed, 0 alerts |
| Windows evidence transfer | Matching SHA-256 hashes |
| Vendor CVE records | All three retrieved and hashed |
| V8 patch metadata | Commit identifier and changed files matched |

The synthetic alert represents behavioral rule activation rather than confirmed malicious activity.

The genuine Windows event represents a controlled benign command launched from PowerShell.

## Debugging Contribution

The reference repository initially failed to import a test module because the test referenced `time_near`, while the implementation exposed `near`.

The test reference was corrected without modifying the underlying detection implementation.

The original test file, modification diff and before-and-after test results were preserved.

## Reference Repository

Repository:

https://github.com/AmpedWasTaken/BlueMoon-Windows-Exploit-Chain

Reference commit:

`919a14e45da7bac4fa7dc8bc9d0ffe8e5fcd9b55`

The supplied repository is credited as reference material. Its original implementation and fixtures are not presented as independently authored work.

## Upstream V8 Patch

Commit:

`e0562d87ad9c17042b581582c99237d798572e67`

Source:

https://github.com/v8/v8/commit/e0562d87ad9c17042b581582c99237d798572e67

Commit metadata was retrieved from the GitHub API and preserved as supporting evidence.

## Reproducing the Defensive Tests

The following commands assume that the reference repository is available in the `reference-repo` directory and the documented test correction has been applied.

From the project root:

```bash
cd reference-repo
python3 -m unittest discover -s tests -v
```

Synthetic telemetry analysis:

```bash
python3 -m tools.hunt_chain fixtures/example-events.ndjson
```

Genuine Windows telemetry analysis:

```bash
python3 -m tools.hunt_chain ../evidence/windows/BlueMoon-Evidence/real-sysmon.ndjson
```

These experiments evaluate offline defensive detection behavior and do not execute the reported exploit chain.

## Evidence Preservation

Supporting evidence includes:

- Baseline and corrected test results.
- Test modification diff.
- Synthetic detection findings.
- Genuine Windows process creation telemetry.
- Windows environment and update information.
- Sysmon signature and service information.
- Vendor CVE records.
- Upstream V8 commit metadata.
- SHA-256 checksums.

The selected Windows telemetry event was exported with its username redacted.

## Limitations

- The complete BlueMoon exploit chain was not reproduced.
- The official V8 regression test was not executed.
- No independent browser sandbox escape or Windows privilege escalation was demonstrated.
- The native Windows observer was not independently compiled.
- No native debugger or sanitizer results were collected.
- Detection experiments used a limited sample and cannot establish general detection accuracy.
- Campaign-specific technical details remain dependent on published research.
- Complete Windows patch applicability was not independently verified.

## Ethical and Safety Considerations

All practical experiments were conducted for defensive research using benign commands, supplied synthetic fixtures and offline analysis.

No unauthorized systems were targeted.

## Conclusion

This project demonstrates a structured cybersecurity research workflow involving vulnerability investigation, source verification, debugging, evidence preservation, Windows telemetry analysis and defensive threat detection.

The results distinguish directly observed experimental evidence from source-based conclusions and unverified hypotheses.

---

**Researcher:** Suraj Kumar Dhoni

## Visual Security Boundary Model

![BlueMoon Security Boundary Model](research/images/security-boundary-model.webp)

See the [Annotated Chain Diagram](research/annotated-chain-diagram.md) for detailed evidence-confidence labels and limitations.


## Reviewer Setup and Validation Scope

The submitted Python tools were tested using Python 3.12.3 on Ubuntu 24.04.5 LTS.

The selected reference repository files, corrected tests and synthetic fixture are included in this archive. The offline validation commands documented above were successfully repeated from the submission directory.

The genuine Windows telemetry was collected using Microsoft Sysmon on a separate Windows 11 laptop through a controlled benign process creation experiment.

The Windows laptop was not an isolated virtual machine. No live vulnerability exploitation was attempted.

The native Windows observer and official upstream V8 regression test were not executed. The included Python patch-provenance tests must not be confused with execution of the official V8 regression test.

The included reference repository is a selected subset of the upstream project rather than a complete repository clone.

The final submission checksum manifest records the integrity of the packaged files after privacy redaction.
