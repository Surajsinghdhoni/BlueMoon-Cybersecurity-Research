# Evidence Redaction and Integrity Notes

**Researcher:** Suraj Kumar Dhoni  
**Date:** 24 December 2026

## Purpose

Submission evidence was reviewed to reduce unnecessary disclosure of personal workstation information.

Original research artifacts were retained separately from the submission copies.

## Redacted Files

The following submission files were modified to replace local workstation paths and identifiers with neutral placeholders:

- `synthetic-sha256.txt`
- `windows-transfer-verification.txt`
- `baseline-tests.txt`
- `v8-patch-sha256.txt`

## Replacement Values

- Local project directory: `PROJECT_ROOT`
- Personal home directory: `REDACTED_HOME`
- Workstation hostname: `REDACTED_HOST`

## Windows Telemetry

The username field in the selected Windows Sysmon event was redacted during the original export process.

## Evidence Integrity

The redactions did not intentionally change recorded test outcomes, alert counts or recorded checksum values.

The original artifacts were preserved separately.

Redacted checksum documents may contain placeholder paths and therefore should not be treated as directly executable checksum manifests.

A separate submission checksum manifest will be generated after final packaging preparation.

## Limitations

Redaction reduces unnecessary disclosure but does not independently establish evidence authenticity or guarantee complete anonymization.

The evidence supports the documented defensive experiments and does not demonstrate successful exploitation of the reported vulnerabilities.

### Additional pre-publication privacy review

A UTF-16-aware privacy scan identified personal Windows
file paths in the following checksum records:

- sysmon-sha256.txt
- real-sysmon-sha256.txt

The paths were replaced with REDACTED_WINDOWS_PATH.
The original SHA-256 digest values were preserved.
The underlying telemetry was not modified.
Original research evidence remains preserved separately.
