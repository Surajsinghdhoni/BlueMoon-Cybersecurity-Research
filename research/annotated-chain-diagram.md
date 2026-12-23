# BlueMoon Research — Annotated Security Boundary Diagram

**Researcher:** Suraj Kumar Dhoni  
**Date:** 24 December 2026

## 1. Conceptual Security Boundary Model

```text
+------------------------------------------+
| Untrusted Web Content                    |
| External input and browser attack surface|
+------------------------------------------+
                     |
                     v
+------------------------------------------+
| V8 JavaScript and WebAssembly Engine     |
| CVE-2026-85046: Type confusion            |
| CVE-2026-87491: Out-of-bounds write       |
| Evidence: Vendor vulnerability records   |
+------------------------------------------+
                     |
                     v
+------------------------------------------+
| Browser Security Boundaries              |
| V8 sandbox, renderer isolation,          |
| Site Isolation and browser broker        |
| Boundary transitions: Not reproduced     |
+------------------------------------------+
                     |
                     v
+------------------------------------------+
| Windows Security Boundary                |
| CVE-2026-85880: ALPC privilege issue     |
| Evidence: Microsoft vulnerability record |
| Privilege escalation: Not reproduced     |
+------------------------------------------+

         INDEPENDENT DEFENSIVE VALIDATION

+------------------------------------------+
| Python unit tests: 14/14 passed          |
| Synthetic telemetry: 2 events, 1 alert   |
| Genuine benign telemetry: 1 event        |
| Genuine telemetry alerts: 0              |
| SHA-256 evidence verification            |
+------------------------------------------+
```

The arrows represent conceptual relationships between security layers. They do not demonstrate a successful exploit chain.

## 2. Evidence Confidence

| Research claim | Evidence basis | Confidence |
| --- | --- | --- |
| CVE classifications | Retrieved vendor CVE records | High |
| V8 patch metadata | Retrieved upstream commit metadata | High |
| Campaign-specific relationships | Referenced incident research | Source-dependent |
| Browser boundary compromise | Not independently reproduced | Unverified |
| Windows privilege escalation | Not independently reproduced | Unverified |
| Corrected Python test results | Recorded test output | High within tested scope |
| Synthetic detection behavior | Recorded fixture analysis | High within tested scope |
| Genuine benign process telemetry | Recorded Sysmon event | High within tested scope |

## 3. Security Controls

Site Isolation separates web content into renderer processes according to browser isolation policies. Renderer sandboxing restricts access to operating system resources. Browser broker controls mediate permitted operations across process boundaries.

Windows access tokens, integrity levels, process isolation and kernel security controls provide additional protection.

These controls represent distinct security boundaries. Compromise of one boundary does not automatically prove compromise of another.

## 4. Defensive Telemetry

Relevant defensive evidence includes browser process relationships, Windows process creation events, endpoint security alerts, browser version inventory and operating system update information.

Only the documented process creation telemetry and offline detection experiments were independently evaluated in this research.

## 5. Limitations

The complete exploit chain was not reproduced. No live sandbox escape or kernel privilege escalation was attempted.

The diagram is a conceptual threat model supported by vendor vulnerability records and referenced campaign research. It is not an execution trace.

See `vulnerability-analysis.md`, `security-boundaries.md` and `final-report.md` for supporting analysis and references.

## 6. Visual Representation

![BlueMoon Conceptual Security Boundary Model](images/security-boundary-model.webp)

Figure 1: Conceptual security boundaries and independently observed defensive validation results. This illustration is not proof of successful exploitation.
