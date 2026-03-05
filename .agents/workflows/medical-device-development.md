---
description: Medical Device Development Workflow for Software and SaMD
---

This workflow is meticulously structured to ensure that every software change or new application development generates and updates the exhaustive documentation required by the **FDA for Class II Medical Devices requiring Enhanced Documentation**, as well as compliance with ISO 13485:2016, IEC 62304, ISO 14971, IEC 62366-1, and FDA Cybersecurity requirements.

Every automated run **must** complete these steps and thoroughly document the output without placeholders.

> **CRITICAL RULE FOR ALL DOCUMENTS**: NO placeholders, TODO markers, TBD entries, or "to be determined" content may appear in any generated document. Every field must contain real, specific, verifiable content derived from the actual codebase. If information is genuinely unavailable, state "Not applicable — [specific reason]" instead of a placeholder.

---

## Pre-Work: Codebase Analysis

Before generating any documentation, the LLM **must** perform a thorough analysis of the target codebase:

// turbo-all
1. **Scan the entire project directory tree** — Run `find` or equivalent to capture all source files, configuration files, and existing documentation.
2. **Read `package.json`** (or equivalent manifest) — Extract:
   - All production dependencies with exact versions
   - All development dependencies with exact versions
   - All scripts (build, test, dev, deploy commands)
   - Project name, version, description
3. **Identify the tech stack** — Framework (Next.js, React, Vue, etc.), language (TypeScript, Python, etc.), runtime (Node.js, Python, .NET), and any desktop/mobile packaging (Electron, React Native, etc.).
4. **Read the main source code files** — Pay special attention to:
   - Entry points (e.g., `main.js`, `app/page.tsx`, `index.ts`)
   - Data ingestion layers (WebSocket, REST API, file I/O)
   - Core algorithms and business logic
   - State management patterns
   - UI component structure
5. **Read existing documentation** — If any `.md` files exist in the repo, read them fully. They contain critical domain knowledge that must be preserved and formalized.
6. **Identify all external interfaces** — Network protocols, ports, APIs, file formats, hardware connections.
7. **Identify all configurable parameters** — Thresholds, timeouts, buffer sizes, feature flags — with their default values and valid ranges.

**Store your analysis mentally before proceeding. Every subsequent document must reference specific files, functions, interfaces, and values from the actual codebase.**

---

### 1. Software Development Environment & Configuration Management

For every change or project:
// turbo-all
1. Ensure the project is initialized with a Git repository conforming to **SOP-01**.
2. Initialize or update a strictly controlled `CHANGELOG.md` and `BACKLOG.md` (Jira-like tracking) per **WI-01**.
3. Update the **Software Development Environment Description** (`Environment/Dev_Environment.md`).
4. Store all AI prompts and interactions in a `.gemini/prompts/` directory to document AI-assisted development history.

#### Dev_Environment.md — Required Content (minimum)

The document **must** contain ALL of the following sections with real data:

**Section 1: Document Control Table**
- Document ID, version, date, author, status

**Section 2: Configuration Management**
| Field | Required Content |
|---|---|
| Version Control System | Git, SVN, etc. |
| Remote Repository | Full URL (redact tokens) |
| Primary Branch | `main`, `master`, etc. |
| Versioning Scheme | Semantic Versioning, CalVer, etc. |
| Change Management | Reference to SOP-01 |

**Section 3: Development Stack** — A table for EVERY component:
| Column | Description |
|---|---|
| Component | e.g., "Web Framework", "UI Library", "Language" |
| Technology | e.g., "Next.js", "React", "TypeScript" |
| Version | Exact version from package.json (e.g., "15.1.7", NOT "latest") |

Include separate sub-sections for:
- Application framework and UI
- Rendering/visualization technologies (Canvas, WebGL, SVG, etc.)
- Signal processing / core algorithms (describe what runs where — client-side, server-side, Web Worker)
- Database / storage technologies

**Section 4: Build Tools & Pipeline**
- Table of every build tool with version and purpose
- Table of every build command (`npm run build`, `make`, etc.) with description
- Build output format and location

**Section 5: Testing Tools**
- Table of every test framework/library with version
- Table of every test command with description
- Coverage, linting, and static analysis tools

**Section 6: Production Environment Configuration**
- Document ALL environment variables set in production (e.g., `NODE_ENV=production`)
- File inclusion/exclusion rules for packaged builds
- Security lockdown measures (what is stripped from production)

**Section 7: Operating System & Hardware Targets**
- Target platform(s), architecture(s), packaging format(s)
- Minimum display resolution
- Network requirements

---

### 2. Software Description & Clinical Context

// turbo-all
1. Create or update the **Software Description Document** (`Description/Software_Description.md`).

#### Software_Description.md — Required Content (minimum)

**Section 1: Document Control Table**

**Section 2: Intended Use** — A clear, specific statement of what the software does and what it does NOT do. Use the exact phrasing from any existing documentation (e.g., "decision-support tool", "clinical workflow assistant", "diagnostic aid"). State the safety classification explicitly.

**Section 3: Indications for Use** — Bulleted list of specific clinical/operational tasks the software is indicated for. Be concrete (e.g., "Display 5 channels of real-time ECG and intracardiac EGM signals" NOT "Display medical signals").

**Section 4: Contraindicated Use** — Explicit list of what the software must NOT be used for. Include at minimum:
- "Not a sole diagnostic tool"
- "Not a primary monitoring system"
- "Does not replace clinical judgment"
- Any device-control limitations

**Section 5: Core Features** — Organized by functional area. For EACH feature:
- What it does (1-2 sentences)
- Key technical parameters (thresholds, ranges, speeds, resolutions)
- Literature references if applicable (author, journal, year)

**Section 6: User Profile** — Primary and secondary users with role descriptions.

**Section 7: Clinical Environment** — Table of use settings with descriptions.

**Section 8: System Context** — System boundaries diagram text. What is in scope vs. out of scope. External interfaces (protocols, ports, directions).

**Section 9: Regulatory Classification** — IEC 62304 class, device type, risk class, and a detailed rationale paragraph explaining why this classification was chosen.

---

### 3. Requirements Documentation (SRS)

// turbo-all
1. Update the **User Needs Document** (`Requirements/User_Needs.md`) using **FRM-03-01 (Project Plan Form)**.
2. Draft a comprehensive **Software Requirements Specification (SRS / Design Inputs)** (`Requirements/SRS.md`) per **SOP-03**.

#### User_Needs.md — Required Content (minimum)

**Section 1: Document Control Table**

**Section 2: User Needs Table** — Organized by functional category. For EACH need:

| Column | Description |
|---|---|
| **ID** | `UN-001` through `UN-NNN` — sequential, never reused |
| **User Need Description** | Starts with "The user needs..." — specific, measurable, and testable |
| **Priority** | High / Medium / Low |
| **Rationale** | WHY this need exists — include clinical references where applicable |

**Minimum categories to cover:**
- Real-Time Monitoring / Data Display
- Measurement & Analysis
- Display & Usability
- Safety & Alerts
- Education & Reference
- System & Integration

**Quality gate**: Every User Need must be traceable to at least one SRS requirement. If you identify a gap, add the requirement.

#### SRS.md — Required Content (minimum)

**Section 1: Document Control Table** — Include IEC 62304 class.

**Functional Requirements** — Organized by category. For EACH requirement:

| Column | Description |
|---|---|
| **SRS ID** | `SRS-001` through `SRS-NNN` |
| **Requirement Description** | "The system shall..." — specific, measurable, and testable. Include exact values (thresholds, ranges, data types, units). |
| **Mapping** | Which `UN-XXX` this satisfies |
| **Verification** | How this will be tested (unit test, integration test, manual, or inspection) |

**You MUST include functional requirements for:**
- Every data ingestion pathway (WebSocket, REST, file I/O, etc.)
- Every algorithm with its key parameters and acceptance criteria
- Every safety-critical feature (alerts, warnings, connection monitoring)
- Every UI interaction that affects clinical interpretation (gain, speed, freeze, calipers)
- Every external interface (protocol, port, data format)

**Non-Functional Requirements** — Performance, cybersecurity, usability, reliability, maintainability. For each:
- Specific numeric targets (e.g., "60 FPS", "< 16ms latency", "~400KB memory")
- Reference standard (e.g., "per IEC 62366-1")
- Verification method

**Clinical Criteria Reference Table** — If the application encodes clinical thresholds, document every threshold with:
| Criterion | Threshold | Clinical Reference (Author, Journal, Year) |

---

### 4. System and Software Architecture

// turbo-all
1. Generate detailed **Architecture Diagrams** (`Design/Architecture/`) using the `generate_image` tool. Produce PNGs.
2. Update the **Architecture Description** (`Design/Architecture_Description.md`).

#### Architecture_Description.md — Required Content (minimum)

This should be the FULL original architecture document if one exists. At minimum:

**Section 1: High-Level Architecture** — Describe the tier/layer model (data reception, processing, presentation).

**Section 2: Technology Stack** — Table of every technology with version and purpose.

**Section 3: Directory Structure** — The actual `tree` output of the source directory with annotations for key files.

**Section 4: External Dependencies & Interfaces** — Table of every external system with protocol, port, direction.

**Section 5: Deployment Architecture** — How the app is packaged, distributed, and run. Include entry points, server initialization, and environment setup.

**Section 6: Key Architectural Decisions** — Document major choices with rationale (e.g., "Web Worker for data ingestion because..."; "Client-side processing because...").

---

### 5. Risk Management (Clinical, Usability, & Cyber)

// turbo-all
1. Update the **Risk Management Plan** (`Risk/Risk_Management_Plan.md`) via **FRM-04-01**.
2. Complete the **Design FMEA** (`Risk/DFMEA.md`) following **SOP-04**.
3. Complete the **Use FMEA** (`Risk/UFMEA.md`) following **IEC 62366-1**.
4. Produce the **Risk Analysis Summary** (`Risk/Risk_Analysis.md`).

#### Risk_Management_Plan.md — Required Content (minimum)

**Section 1: Document Control Table** — Reference ISO 14971:2019.

**Section 2: Scope** — What the plan covers, IEC 62304 class.

**Section 3: Applicable Standards** — Table of all referenced standards.

**Section 4: Risk Acceptability Matrix** — Three complete scoring scales:

| Scale | Scores | Description per Score |
|---|---|---|
| Severity (S) | 1–10 | Define each score from "No effect" to "Patient death or permanent injury" |
| Occurrence (O) | 1–10 | Define each score from "Remote" to "Inevitable" |
| Detection (D) | 1–10 | Define each score from "Always detected" to "No detection mechanism" |

**RPN Classification:**
| Classification | RPN Range | Action Required |
|---|---|---|
| Critical | ≥ 300 | Mandatory design change |
| High | 200–299 | Design control required |
| Medium | 100–199 | Monitored |
| Low | < 100 | Acceptable |

**Section 5: Risk Management Activities** — Hazard identification methods, risk evaluation process, risk control types, verification approach.

**Section 6: Residual Risk Summary** — Overall acceptability statement with rationale.

**Section 7: Review Schedule** — When and under what conditions the plan is reviewed.

#### DFMEA.md — Required Content (minimum)

> **THIS IS THE MOST CRITICAL DOCUMENT. It must be exhaustive.**

**Section 1: Document Control Table** — Include Document ID, version, date, author, status.

**Section 2: Scoring Criteria** — Full severity, occurrence, and detection scales (same as Risk Management Plan — duplicated for standalone readability).

**Section 3: FMEA Tables** — Organized by subsystem. **You MUST create separate tables for each of the following categories** (where applicable):

| Category | What to Analyze |
|---|---|
| **Signal Processing** | Buffer overflow/underflow, sampling errors, aliasing, gain errors, channel mismapping |
| **Communication** | Disconnection (silent and explicit), message ordering, reconnection, parsing, bandwidth, concurrency |
| **Algorithm Accuracy** | False positives, false negatives for EVERY algorithm. Template drift. Onset/peak detection errors. |
| **Rendering Pipeline** | Frame drops, downsampling artifacts, timing drift, color accessibility |
| **Data Source Integration** | Format incompatibility, sampling rate mismatch, missing channels, corrupt files |
| **State Management** | Race conditions, memory leaks, buffer corruption, state carry-over |
| **Architecture** | Single point of failure, input validation gaps, unhandled exceptions, hardcoded configuration |
| **Security/Privacy** | Unencrypted data, persistent storage, access control, data integrity |
| **Performance** | GC pauses, CPU blocking, memory exhaustion, rendering degradation |
| **Interoperability** | Browser compatibility, screen resolution, network variability, touch devices |

For EACH failure mode, the table must have:

| Column | Description |
|---|---|
| ID | Unique ID (e.g., `D-SP-01`, `D-WS-01`, `D-AA-01`) |
| Component/Function | Specific file or module name |
| Potential Failure Mode | What goes wrong (1 sentence) |
| Potential Effect | Impact on patient/system (1 sentence) |
| S | Severity score (1–10) |
| O | Occurrence score (1–10) |
| D | Detection score (1–10) |
| RPN | S × O × D |
| Design Controls | Current mitigation (specific, not generic) |
| Recommended Action | What else should be done |

**Section 4: Complete RPN Ranking** — All failure modes sorted by RPN descending.

**Section 5: Top 10–15 Risk Details** — For each top risk:
- Failure mode description (paragraph)
- Recommended action (specific design changes)
- Verification method (how to confirm the fix works)

**Section 6: Review and Approval** — Signature table (roles, names, dates).

**Minimum failure mode count**: Aim for **30–50 failure modes** for a medium-complexity application. For a simple CRUD app, aim for 15–20.

#### UFMEA.md — Required Content (minimum)

Same structure as DFMEA, but focused on **use errors** (how users can make mistakes with the software). For each use step the user performs:

| Column | Description |
|---|---|
| ID | Unique ID (e.g., `U-SV-01`, `U-LC-01`) |
| Use Step | What the user is doing (e.g., "Adjusting gain", "Reading capture confirmation") |
| Potential Use Error | What could go wrong (1 sentence) |
| Potential Harm | Clinical consequence (1 sentence) |
| S | Severity (1–10) |
| P | Probability of the use error occurring (1–10) |
| D | Detectability — likelihood the error goes undetected (1–10) |
| RPN | S × P × D |
| Mitigation | Design control for this use error |
| Residual Risk | Risk level after mitigation |

**Categories to cover:**
- Signal viewing / data display interactions
- Clinical assessment / interpretation
- Data streaming / connection management
- Source/scenario selection
- Freeze/review mode
- Algorithm result interpretation
- Educational content usage
- General UI (color blindness, information density, alert fatigue, touch targets)
- Measurement tools (calipers, etc.)

**Minimum use error count**: Aim for **20–30 use errors** for a medium-complexity application.

#### Risk_Analysis.md — Required Content (minimum)

This is a **summary document** that ties DFMEA and UFMEA together:
- Overview referencing both documents with line counts
- Risk acceptability criteria (repeated for standalone readability)
- **Top 10 Combined Risks** table (merged and ranked from both DFMEA and UFMEA by RPN)
- Residual risk acceptability statement
- References

---

### 6. Cybersecurity Management (FDA Sec 524B)

// turbo-all
1. Conduct a rigorous **Cybersecurity Risk Analysis and Threat Model** (`Cybersecurity/Threat_Model.md`) in alignment with **SOP-27**.
2. Generate a fully updated **Software Bill of Materials (SBOM)** (`Cybersecurity/SBOM.md`).

#### Threat_Model.md — Required Content (minimum)

**Section 1: Document Control Table** — Reference SOP-27 and FDA Sec 524B.

**Section 2: System Boundary** — 
- Network interfaces table (protocol, port, direction)
- Data classification table (data type, classification, persistence)

**Section 3: Threat Analysis** — For EVERY network interface and data store:

| Column | Description |
|---|---|
| ID | `CT-001` through `CT-NNN` |
| Threat Source | Who/what poses the threat (e.g., "Local Malicious App", "Remote Attacker", "Supply Chain") |
| Attack Vector | How the attack would be carried out |
| Impact | What happens if successful |
| Likelihood | Low / Medium / High |
| Severity | 1–10 |
| Mitigation | Specific control (implemented or recommended) |

**Categorize threats into:**
- Network Threats (interception, injection, MITM, remote access)
- Application Threats (supply chain, tampering, extensions)
- Data Threats (physical access, multi-user, persistence)

**Section 4: Mitigations** — 
- Current controls (what IS implemented today — be specific)
- Production recommendations (what SHOULD be implemented for clinical deployment)

#### SBOM.md — Required Content (minimum)

**Section 1: Document Control Table**

**Section 2: SOUP Identification** — Reference IEC 62304 §8.

**Section 3: Production Dependencies Table:**
| Component | Version | License | Description | Risk Assessment |

**Section 4: Development Dependencies Table:**
| Component | Version | License | Description |

**Section 5: License Summary** — Count of licenses by type. Explicitly state whether copyleft licenses exist.

**Section 6: Vulnerability Management** — Current CVE status, monitoring cadence table, dependency integrity controls.

**CRITICAL**: Versions must be EXACT (from the lock file), NOT approximate. Do NOT use "latest", "^", "~", or ranges.

---

### 7. Software Design Specification (SDS)

// turbo-all
1. Draft the **Software Design Specifications (SDS)** (`Design/SDS.md`) tracking to IEC 62304.

#### SDS.md — Required Content (minimum)

> **This is typically the LONGEST document (500–2000+ lines). Do not summarize. Include every detail.**

**Section 1: Document Control** — Document ID, version, revision history, approval signatures, referenced standards.

**Section 2: Purpose and Scope** — 
- Software system purpose (paragraph)
- Intended use and intended users (detailed)
- Safety classification with rationale paragraph
- System boundaries and interfaces (what is in/out of scope)

**Section 3: Software Architecture** — 
- High-level architecture (tier model)
- **Software Item Decomposition** (IEC 62304 §5.4.1) — ASCII tree showing ALL Software Items (SI) and Software Units (SU) with their file paths:
  ```
  Application
  ├── SI-01: Component Name    [path/to/file.tsx]
  │   └── SU-01a: Sub-unit     [path/to/hook.ts]
  ├── SI-02: Component Name    [path/to/file.tsx]
  ...
  ```
- SOUP Components table (name, version, purpose, risk)

**Section 4: Software Items — Detailed Design** — For EACH Software Item and Software Unit:

1. **Header**: File path, purpose (1 sentence)
2. **TypeScript/Python/etc. interfaces**: The actual interface definitions from the code
3. **Algorithm specifications**: 
   - Step-by-step pseudocode or actual algorithm description
   - Mathematical formulas (use LaTeX notation)
   - Decision tables (input conditions → output classification)
   - Threshold values with clinical references
4. **State machines**: Connection states, application modes
5. **Configuration parameters**: Name, location, default, range
6. **Performance characteristics**: Time complexity, memory usage
7. **Limitations and known edge cases**: What the algorithm can't handle
8. **Risk references**: Which DFMEA/UFMEA items this component relates to

**Section 5: Interface Specifications** —
- Internal interfaces table (from → to → mechanism)
- External interfaces (protocol, encoding, data rate, message format with JSON examples)
- Algorithm plugin interfaces (method signatures, input/output types)

**Section 6: Data Flow** —
- End-to-end data flow diagram (ASCII art)
- Analysis pipeline data flow (ASCII art)
- Timing requirements table (metric, requirement, verification method)

**Section 7: State Management** —
- Performance-critical state (useRef, mutable buffers)
- Render-triggering state (useState, Redux, etc.)
- Data persistence (or explicit "None — ephemeral")
- Buffer management table (buffer name, location, max size, eviction policy)

**Section 8: Algorithm Specifications Summary** —
- Index table linking all algorithms to their sections and key formulas
- Clinical Criteria Reference table (criterion, threshold, literature reference)

**Section 9: Performance Requirements** — 
- Table with specific numeric targets and verification methods

**Section 10: Security Considerations** —
- Data classification
- Network exposure table
- Risk assessment table
- Production security recommendations

**Section 11: Configuration Management** —
- Version control, build, deployment
- Configurable parameters table (parameter, location, default, range)

**Section 12: Verification and Validation Traceability** —
- Software Item → Design Section → Risk Reference → Test Reference matrix
- Risk → Design → Mitigation mapping

**Section 13: Known Limitations** — Numbered list of every known limitation.

**Section 14+: Version-Specific Sections** — If the application has gone through architectural changes, document each version's architecture with rationale for why the change was made.

**Appendices**: Glossary, abbreviations, referenced diagrams.

---

### 8. Labeling & Instructions for Use (IFU)

// turbo-all
1. Write/Update the **User Instructions for Use (IFU)** (`Labeling/IFU.md`) ensuring all residual risks requiring user mitigation (from the UFMEA) are explicitly documented as WARNINGS or CAUTIONS per FDA labeling rules.

#### IFU.md — Required Content (minimum)

For each application feature/page, document:
- How to use it (step-by-step)
- What each control does
- What each indicator means
- Any parameters with their valid ranges
- WARNINGS for safety-critical interactions (from top UFMEA items)
- CAUTIONS for non-safety interactions that could cause confusion

---

### 9. Verification & Validation (V&V)

// turbo-all
1. **Verification**: Create detailed **Test Protocols** (`Verification/Test_Protocols/`) using **FRM-03-04**. Tests must cover Unit, Integration, and System levels based on the SRS and SDS.
2. Execute tests and generate **Test Reports** (`Verification/Test_Reports/`) using **FRM-03-05**. Document explicit Pass/Fail criteria, test environment, and objective evidence.
3. **User Validation**: Update the **User Validation Test Protocol** (`Validation/Validation_Protocol.md`) using **SOP-03**.
4. Produce a **User Validation Test Data Sheet** (`Validation/Validation_Data_Sheet.md`) by actively running the app and using browser tools (screenshot, click, type) to simulate user actions and capture compliance.
5. Summarize findings in the **User Validation Test Report** (`Validation/Validation_Report.md`).

#### Test Protocol Template

For each test case:
| Field | Description |
|---|---|
| Test ID | `TC-001` through `TC-NNN` |
| SRS Reference | Which `SRS-XXX` this verifies |
| Test Description | What is being tested |
| Pre-conditions | System state before test |
| Test Steps | Numbered step-by-step procedure |
| Expected Result | Specific, measurable expected outcome |
| Pass/Fail Criteria | How to determine pass or fail |
| Test Environment | OS, browser, hardware used |

---

### 10. Unresolved Anomalies (Known Bugs)

// turbo-all
1. Maintain an exhaustive **Unresolved Anomalies List** (`Verification/Unresolved_Anomalies.md`).
   - List every known bug, root cause, impact on safety/effectiveness, and a detailed clinical/engineering rationale for why it is acceptable to release the device with the anomaly.

---

### 11. Traceability

// turbo-all
1. Construct the complete **Design Traceability Matrix (DTM)** (`Traceability/DTM.md`) referencing **FRM-09-01**.

#### DTM.md — Required Content (minimum)

**Section 1: Document Control Table**

**Section 2: Purpose** — Reference IEC 62304 §5.1.1 and ISO 13485:2016 §7.3.

**Section 3: Traceability Matrix** — Organized by requirement category. For EACH row:

| Column | Description |
|---|---|
| User Need | `UN-XXX` + brief description |
| SRS ID | `SRS-XXX` |
| Design Item (SDS) | Specific SI/SU name + key technical detail |
| Verification | Test type and description |
| Validation | Clinical review / user testing method |
| Risk Controls | Specific DFMEA/UFMEA IDs that apply |

**Every User Need must appear at least once. Every SRS requirement must appear at least once. Every high-RPN risk must be traced to a design control.**

**Section 4: Software Item Traceability** — Map every SI/SU to its SDS section, risk references, and test references.

**Section 5: Risk Control Effectiveness Summary** — For the top 10 risks, document:
| Risk ID (RPN) | Design Element | Mitigation | Status (Implemented / Planned) |

---

### 12. Version History and Release

// turbo-all
1. Document the exact changes in the **Revision Level History** (`Release/Revision_History.md`), tying Git commit hashes to newly added `UN-XXX` or fixed `Anomalies`.
2. Commit all artifacts to the Git repository.
3. Tag the version release (`vX.Y.Z`) via Git and push to the remote repository.

---

## Quality Gates — Self-Check Before Commit

Before committing, verify:

- [ ] **No placeholders**: Search all documents for "TBD", "TODO", "placeholder", "to be determined", "XXX", "NNN". None should exist.
- [ ] **Traceability completeness**: Every `UN-XXX` maps to at least one `SRS-XXX`. Every `SRS-XXX` maps to at least one `SDS` item. Every high-RPN risk maps to a design control.
- [ ] **Version accuracy**: All dependency versions match `package.json` / lock file exactly.
- [ ] **Clinical references**: All clinical thresholds cite their source (Author, Journal, Year).
- [ ] **Risk coverage**: DFMEA has ≥ 30 failure modes. UFMEA has ≥ 20 use errors. All RPN > 200 have recommended actions.
- [ ] **SDS completeness**: SDS includes TypeScript/code interfaces, algorithm pseudocode, data flow diagrams, and performance requirements.
- [ ] **File paths**: All file references in SDS use actual paths that exist in the codebase.

---

## Document Line Count Expectations

For a medium-complexity medical software application:

| Document | Expected Lines | Guideline |
|---|---|---|
| `Design/SDS.md` | 500–2000+ | The most detailed document; includes all code interfaces and algorithm specs |
| `Risk/DFMEA.md` | 200–400 | 30–50 failure modes with full scoring |
| `Risk/UFMEA.md` | 150–300 | 20–30 use errors with full scoring |
| `Requirements/SRS.md` | 100–200 | 20–40 requirements with verification |
| `Requirements/User_Needs.md` | 50–100 | 10–20 user needs with rationale |
| `Cybersecurity/Threat_Model.md` | 60–120 | 10–15 threats with mitigations |
| `Cybersecurity/SBOM.md` | 50–100 | All dependencies with licenses |
| `Traceability/DTM.md` | 80–150 | Complete end-to-end mapping |
| `Risk/Risk_Management_Plan.md` | 80–120 | Full scoring criteria |
| `Environment/Dev_Environment.md` | 80–150 | Full tech stack with versions |
| `Description/Software_Description.md` | 60–120 | Complete clinical context |

Documents significantly shorter than these minimums likely lack required detail.

---

*NO placeholders may be used in any generated documents. Documentation must be exhaustive and immediately ready for regulatory submission or audit review.*
