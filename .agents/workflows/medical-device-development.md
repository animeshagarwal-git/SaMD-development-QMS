---
description: Medical Device Development Workflow for Software and SaMD
---

This workflow is meticulously structured to ensure that every software change or new application development generates and updates the exhaustive documentation required by the **FDA for Class II Medical Devices requiring Enhanced Documentation**, as well as compliance with ISO 13485:2016, IEC 62304, ISO 14971, IEC 62366-1, and FDA Cybersecurity requirements.

Every automated run **must** complete these steps and thoroughly document the output without placeholders.

### 1. Software Development Environment & Configuration Management
For every change or project:
// turbo-all
1. Ensure the project is initialized with a Git repository conforming to **SOP-01**.
2. Initialize or update a strictly controlled `CHANGELOG.md` and `BACKLOG.md` (Jira-like tracking) per **WI-01**.
3. Update the **Software Development Environment Description** (`Environment/Dev_Environment.md`). Document the configuration management (version control tools), build tools, testing tools, compilers, OS, and cloud environments used. 
4. Store all AI prompts and interactions in a `.gemini/prompts/` directory to document AI-assisted development history.

### 2. Software Description & Clinical Context
// turbo-all
1. Create or update the **Software Description Document** (`Description/Software_Description.md`). 
   - Detail the intended use, indications for use, operational context, and core features.
   - Describe the end-user (e.g., clinician, patient) and the clinical environment.

### 3. Requirements Documentation (SRS)
// turbo-all
1. Update the **User Needs Document** (`Requirements/User_Needs.md`) using **FRM-03-01 (Project Plan Form)**. Assign a unique ID (`UN-XXX`) to each.
2. Draft a comprehensive **Software Requirements Specification (SRS / Design Inputs)** (`Requirements/SRS.md`) per **SOP-03**. 
   - Assign a unique ID (`SRS-XXX`) mapped to `UN-XXX`.
   - Explicitly define: Hardware constraints, programming language requirements, operating system/platform, performance bounds, boundary conditions, error handling, cybersecurity/safety features, and network/cloud dependencies.

### 4. System and Software Architecture
// turbo-all
1. Generate detailed **Architecture Diagrams** (`Design/Architecture/`) using the `generate_image` tool (specifying the "nano banana model" aesthetic). Produce PNGs.
2. Update the **Architecture Description** (`Design/Architecture_Description.md`) detailing:
   - External hardware and software dependencies.
   - System-level interactions, APIs, and SOUP/OTS integration points.
   - Distinct data flows (continuous vs. discrete data).
   - Network protocols, cybersecurity boundaries, and user interfaces.

### 5. Risk Management (Clinical, Usability, & Cyber)
// turbo-all
1. Update the **Risk Management Plan** (`Risk/Risk_Management_Plan.md`) via **FRM-04-01**.
2. Complete a highly detailed **Comprehensive Risk Analysis** (`Risk/Risk_Analysis.md`), following **SOP-04**:
   - **DFMEA (Design FMEA)**: Software component failures, logical errors, hardware interface failures.
   - **UFMEA (Use FMEA)**: User errors, interface ambiguities, per IEC 62366-1.
3. Produce the final **Clinical Risk Management Report** (`Risk/Risk_Management_Report.md`) via **FRM-04-02**, ensuring all risks are mitigated to acceptable levels.

### 6. Cybersecurity Management (FDA Sec 524B)
// turbo-all
1. Conduct a rigorous **Cybersecurity Risk Analysis and Threat Model** (`Cybersecurity/Threat_Model.md`) in alignment with **SOP-27**. 
   - Identify vulnerabilities, threat vectors, attack surfaces, and mitigations (Security by Design).
2. Generate a fully updated, human-readable **Software Bill of Materials (SBOM)** (`Cybersecurity/SBOM.md`), listing all SOUP/OTS, open-source libraries, versions, and known CVEs.
3. Output the **Cybersecurity Risk Management Report** (`Cybersecurity/Cyber_Risk_Report.md`).

### 7. Software Design Specification (SDS)
// turbo-all
1. Draft the **Software Design Specifications (SDS)** (`Design/SDS.md`) tracking to IEC 62304.
   - Break down the architecture into specific software units/modules.
   - Map `SRS-XXX` to `SDS-XXX` modules.
   - Include state machines, database schemas, object models, and memory management strategies as applicable.

### 8. Labeling & Instructions for Use (IFU)
// turbo-all
1. Write/Update the **User Instructions for Use (IFU)** (`Labeling/IFU.md`) ensuring all residual risks requiring user mitigation (from the UFMEA) are explicitly documented as WARNINGS or CAUTIONS per FDA labeling rules.

### 9. Verification & Validation (V&V)
// turbo-all
1. **Verification**: Create detailed **Test Protocols** (`Verification/Test_Protocols/`) using **FRM-03-04**. Tests must cover Unit, Integration, and System levels based on the SRS and SDS.
2. Execute tests and generate **Test Reports** (`Verification/Test_Reports/`) using **FRM-03-05**. Document explicit Pass/Fail criteria, test environment, and objective evidence.
3. **User Validation**: Update the **User Validation Test Protocol** (`Validation/Validation_Protocol.md`) using **SOP-03**. 
4. Produce a **User Validation Test Data Sheet** (`Validation/Validation_Data_Sheet.md`) by actively running the app and using browser tools (screenshot, click, type) to simulate user actions and capture compliance.
5. Summarize findings in the **User Validation Test Report** (`Validation/Validation_Report.md`).

### 10. Unresolved Anomalies (Known Bugs)
// turbo-all
1. Maintain an exhaustive **Unresolved Anomalies List** (`Verification/Unresolved_Anomalies.md`).
   - List every known bug, root cause, impact on safety/effectiveness, and a detailed clinical/engineering rationale for why it is acceptable to release the device with the anomaly.

### 11. Traceability
// turbo-all
1. Construct the complete **Design Traceability Matrix (DTM)** (`Traceability/DTM.md`) referencing **FRM-09-01**.
   - Ensure a continuous, unbroken thread: **User Needs (`UN-XXX`) -> Risk Controls -> SRS (`SRS-XXX`) -> SDS (`SDS-XXX`) -> Verification Tests -> Validation Tests -> Unresolved Anomalies**.

### 12. Version History and Release
// turbo-all
1. Document the exact changes in the **Revision Level History** (`Release/Revision_History.md`), tying Git commit hashes to newly added `UN-XXX` or fixed `Anomalies`.
2. Commit all artifacts to the Git repository.
3. Tag the version release (`vX.Y.Z`) via Git and push to the remote repository. 

*NO placeholders may be used in any generated documents. Documentation must be exhaustive and immediately ready for regulatory submission or audit review.*
