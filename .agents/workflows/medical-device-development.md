---
description: Medical Device Development Workflow for Software and SaMD
---

This workflow ensures that every software change or new application development follows the required medical device documentation and compliance standards (ISO 13485:2016, IEC 62304, ISO 14971, IEC 62366-1, and FDA Cybersecurity/Labeling requirements).

### 1. Project Initialization and Management
For every change or project:
// turbo
1. Ensure the project is initialized with a Git repository as per **SOP-01 (Document and Change Management)**.
2. Initialize or update a `CHANGELOG.md` and `BACKLOG.md` (Jira-like project management) as per **WI-01 (Document and Change Management Work Instruction)**.
3. Store all prompts used during development and testing in a `.gemini/prompts/` directory.

### 2. Requirements Documentation
// turbo
1. Create or update the **User Needs Document** (`Requirements/User_Needs.md`) using the structure in **FRM-03-01 (Project Plan Form)**.
   - Assign a unique ID (e.g., `UN-001`) to each user need.
2. Create or update the **Product Requirements Specification (PRS / Design Inputs)** (`Requirements/Design_Inputs.md`) as per **SOP-03 (Design and Development Procedure)**.
   - Assign a unique ID (e.g., `DI-001`) to each design input.
   - Ensure explicit tracing from User Needs to Design Inputs.

### 3. Risk Management
// turbo
1. Update the **Risk Management Plan** (`Risk/Risk_Management_Plan.md`) using **FRM-04-01 (Risk Management Plan Form)** as per **SOP-04 (Risk Management Procedure)**.
2. Update the **Risk Analysis** (`Risk/Risk_Analysis.md`), including:
   - **DFMEA** (Design Failure Mode and Effects Analysis) for software modules.
   - **UFMEA** (Use Failure Mode and Effects Analysis) for user interfaces.
   - Follow the severity and probability ratings defined in **SOP-04**.
3. Produce a **Risk Management Report** (`Risk/Risk_Management_Report.md`) using **FRM-04-02 (Risk Management Report Form)**.

### 4. Software Design and Architecture
1. Create/Update **Software Design Specifications (SDS)** (`Design/SDS.md`) in compliance with **IEC 62304** as referenced in **SOP-03**.
   - Include detailed descriptions of software modules and interfaces.
2. Use the `generate_image` tool (specifying the "nano banana model" style) to create/update **Architecture Diagrams**.
   - Save these as `.png` files in the `Design/Architecture/` directory.

### 5. Cybersecurity
// turbo
1. Perform a **Cybersecurity Risk Analysis** and build/update a **Threat Model** (`Cybersecurity/Threat_Model.md`) as per **SOP-27 (Cybersecurity Management Procedure)**.
2. Generate a **Cybersecurity Risk Management Report** (`Cybersecurity/Cyber_Risk_Report.md`).
3. Generate a human-readable **Software Bill of Materials (SBOM)** (`Cybersecurity/SBOM.md`).

### 6. Usability and Human Factors
// turbo
1. Prepare or update **Usability Study Questionnaires** (`Usability/Questionnaire.md`) as per **IEC 62366-1** requirements.
2. Ensure the study covers critical tasks identified in the Risk Analysis.

### 7. Labeling (Instructions for Use)
1. Write or update the **User Instructions for Use (IFU)** (`Labeling/IFU.md`) in compliance with FDA labeling requirements.

### 8. Verification (Testing)
// turbo
1. Create **Test Protocols** using **FRM-03-04 (Test Protocol Form)** for each level of testing (`Verification/Unit_Testing/`, `Verification/Integration_Testing/`, `Verification/System_Testing/`).
2. Execute tests and produce **Test Reports** using **FRM-03-05 (Test Report Form)**.

### 9. User Validation
1. Write/Update the **User Validation Test Protocol** (`Validation/Validation_Protocol.md`) as per **SOP-03**.
2. Produce a **User Validation Test Data Sheet** (`Validation/Validation_Data_Sheet.md`):
   - Run the application.
   - Use browser tools (`open_browser_url`, `click`, `screenshot`, etc.) to execute user validation test cases.
3. Produce a **User Validation Test Report** (`Validation/Validation_Report.md`) as per **SOP-03**.

### 10. Traceability
// turbo
1. Update the **Design Traceability Matrix (DTM)** (`Traceability/DTM.md`).
   - Trace User Needs (`UN-xxx`) -> Design Inputs (`DI-xxx`) -> Design Outputs (references to SDS or IFU) -> Verification (references to Test Protocols).
   - Use the **FRM-09-01 (Device Master Record Index Form)** for reference if applicable.

### 11. Version History and Control
// turbo
1. Commit all changes to the Git repository.
2. Tag the version (e.g., `v1.0.0`) and update the version history in **SOP-01** compliant records.
3. Ensure no placeholders are used; all documentation must be comprehensive and ready for regulatory audit.
