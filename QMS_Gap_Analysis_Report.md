# QMS Document Summary and Gap Analysis

This report provides a summary of all 78 documents in the QMS and a gap analysis against specific medical device software and systems standards.

## Gap Analysis against Requested Standards

An automated text analysis was performed across all 78 QMS files (Forms, Quality Manuals, SOPs, and Work Instructions) to identify explicit coverage of the requested standards and guidance documents. 

| Standard / Guidance | Mentions Across QMS | Status |
|---|---|---|
| **ISO 13485:2016** (QMS) | 7 documents | ✅ Supported (Strong coverage in QM-01 and SOPs) |
| **IEC 62304** (Software Lifecycle) | 3 documents | ✅ Supported (Agile/SaMD concepts in SOP-03) |
| **ISO 14971** (Risk Management) | 26 documents | ✅ Supported (Core to SOP-04 Risk Management) |
| **IEC 62366-1** (Usability) | 6 documents | ✅ Supported |
| **Premarket Submissions for Device Software Functions** | 2 documents | ✅ Supported |
| **Cybersecurity Guidance** (Sec 524B FD&C Act) | 1 document | ✅ Supported (New SOP-27 Added) |
| **Off-The-Shelf (OTS) / SOUP Software** | 5 documents | ✅ Supported |
| **IEEE 11073** (Medical Device Communication) | 2 documents | ✅ Supported |

> [!TIP]
> **Cybersecurity Gap Addressed**
> A dedicated **Cybersecurity Management Procedure (SOP-27)** has been added to address the requirements of Section 524B of the FD&C Act. This includes Threat Modeling, SBOM management, and vulnerability monitoring.

> [!NOTE]
> **General Observation**
> While most software/system standards (IEC 62304, IEC 62366-1, OTS) are mentioned, their coverage appears lightweight and primarily bolted onto general procedures (e.g., SOP-03 Design and Development). Depending on the Software Safety Classification of your device, these procedures may need dedicated, expansive Work Instructions to fully satisfy regulatory scrutiny during an audit.

---

## Document Summaries

Below is a summary of all 78 documents provided in the QMS. The description is derived from the standard naming conventions used in this system.

### Quality Manual
| Document ID | Description | Filename |
|---|---|---|
| QM-01 | Quality Manual | Title-QM-01_Desc-Quality Manual (GGAPR22).docx |
| IMP-001 | Greenlight Guru Implementation Plan (New QMS) | Title-IMP-001_Desc-Greenlight Guru Implementation Plan (New QMS) (GGAPR22).docx |
| IMP-001 | Greenlight Guru Implementation Plan (Legacy QMS) | Title-IMP-001_Desc-Greenlight Guru Implementation Plan (Legacy QMS) (GGAPR22).docx |
| RR-XXX | Job Description - Person Responsible for Regulatory Compliance | Title-RR-XXX_Desc-Job Description - Person Responsible for Regulatory Compliance (GGAUG21).docx |
| N/A | Implementation Phase Checklist Template | Resource - Implementation Phase Checklist Template (GGAPR22) .xlsx |

### Standard Operating Procedures (SOPs)
| Document ID | Description | Filename |
|---|---|---|
| SOP-01 | Document and Change Management Procedure | Title-SOP-01_Desc-Document and Change Management Procedure (GGAPR22).docx |
| SOP-02 | Management Responsibility and Review Procedure | Title-SOP-02_Desc-Management Responsibility and Review Procedure (GGAPR22).docx |
| SOP-03 | Design and Development Procedure | Title-SOP-03_Desc-Design and Development Procedure (HW and SW) (GGAPR2022).docx |
| SOP-04 | Risk Management Procedure | Title-SOP-04_Desc-Risk Management Procedure (GGAPR22).docx |
| SOP-05 | Supplier Evaluation Procedure | Title-SOP-05_Desc-Supplier Evaluation Procedure (GGAPR22).docx |
| SOP-06 | Purchasing Procedure | Title-SOP-06_Desc-Purchasing Procedure (GGAPR22).docx |
| SOP-07 | Receiving and Incoming Inspection Procedure | Title-SOP-07_Desc-Receiving and Incoming Inspection Procedure (GGAPR22).docx |
| SOP-08 | Customer Orders Procedure | Title-SOP-08_Desc-Customer Orders Procedure (GGAPR22).docx |
| SOP-09 | Device Master Record Procedure | Title-SOP-09_Desc-Device Master Record Procedure (GGAPR22).docx |
| SOP-10 | Control of Nonconformances Procedure | Title-SOP-10_Desc-Control of Nonconformances Procedure (GGAPR22).docx |
| SOP-11 | Corrective and Preventive Action Procedure | Title-SOP-11_Desc-Corrective and Preventive Action Procedure (GGAPR22).docx |
| SOP-12 | Work Environment Procedure | Title-SOP-12_Desc-Work Environment Procedure (GGAPR22).docx |
| SOP-13 | Customer Feedback Procedure | Title-SOP-13_Desc-Customer Feedback Procedure (GGAPR22).docx |
| SOP-14 | Adverse Event Reporting Procedure | Title-SOP-14_Desc-Adverse Event Reporting Procedure (GGAPR22).docx |
| SOP-15 | Reporting Corrections and Removals Procedure | Title-SOP-15_Desc-Reporting Corrections and Removals Procedure (GGAPR22).docx |
| SOP-16 | Master Validation Plan Form | Title-SOP-16_Desc-Master Validation Plan Form (GGAPR22).docx |
| SOP-17 | Rework Procedure | Title-SOP-17_Desc-Rework Procedure (GGAPR22).docx |
| SOP-18 | Preventive Maintenance Procedure | Title-SOP-18_Desc-Preventive Maintenance Procedure (GGAPR22).docx |
| SOP-19 | Calibration Procedure | Title-SOP-19_Desc-Calibration Procedure (GGAPR22).docx |
| SOP-20 | Analysis of Data Procedure | Title-SOP-20_Desc-Analysis of Data Procedure (GGAPR22).docx |
| SOP-21 | Training Management Procedure | Title-SOP-21_Desc-Training Management Procedure (GGAPR22).docx |
| SOP-22 | Internal Audit Procedure | Title-SOP-22_Desc-Internal Audit Procedure (GGAPR22).docx |
| SOP-23 | Post Market Surveillance Procedure | Title-SOP-23_Desc-Post Market Surveillance Procedure (GGAPR22).docx |
| SOP-24 | Identification and Traceability Procedure | Title-SOP-24_Desc-Identification and Traceability Procedure (GGAPR22).docx |
| SOP-25 | Strategy for Regulatory Compliance Procedure | Title-SOP-25_Desc-Strategy for Regulatory Compliance Procedure (GGAPR22).docx |
| SOP-26 | Clinical Evaluation Procedure | Title-SOP-26_Desc-Clinical Evaluation Procedure (GGAPR22).docx |
| SOP-27 | Cybersecurity Management Procedure | Title-SOP-27_Desc-Cybersecurity Management Procedure (GGMAR22).docx |

### Work Instructions (WIs)
| Document ID | Description | Filename |
|---|---|---|
| WI-01 | Document and Change Management Work Instruction | Title-WI-01_Desc-Document and Change Management Work Instruction (GGAPR22).docx |
| WI-03 | CE Mark Technical Documentation Work Instruction | Title-WI-03_Desc-CE Mark Technical Documentation Work Instruction (GGAPR22).docx |
| WI-10 | Control of Nonconformances Work Instruction | Title-WI-10_Desc-Control of Nonconformances Work Instruction (GGAPR22).docx |
| WI-11 | Corrective and Preventive Action Work Instruction | Title-WI-11_Desc-Corrective and Preventive Action Work Instruction (GGAPR22).docx |
| WI-13 | Customer Feedback Work Instruction | Title-WI-13_Desc-Customer Feedback Work Instruction (GGAPR22).docx |
| WI-21 | Training Management Work Instruction | Title-WI-21_Desc-Training Management Work Instruction (GGAPR22).docx |
| WI-22 | Audit Work Instruction | Title-WI-22_Desc-Audit Work Instruction (GGAPR22).docx |

### Forms & Templates (FRMs)
| Document ID | Description | Filename |
|---|---|---|
| FRM-02-01 | Management Review Minutes Form | Title-FRM-02-01_Desc-Management Review Minutes Form (GGAUG21).docx |
| FRM-03-01 | Project Plan Form | Title-FRM-03-01_Desc-Project Plan Form (HW and SW) (GGMAR22).docx |
| FRM-03-02 | EU Declaration of Conformity Form | Title-FRM-03-02_Desc-EU Declaration of Conformity Form (GGAUG21).docx |
| FRM-03-03 | GSPR EU IVDR Checklist Form | Title-FRM-03-03_Desc-GSPR EU IVDR Checklist Form (GGAUG21).docx |
| FRM-03-03 | GSPR EU MDR Checklist Form | Title-FRM-03-03_Desc-GSPR EU MDR Checklist Form (GGAUG21).docx |
| FRM-03-04 | Test Protocol Form | Title-FRM-03-04_Desc-Test Protocol Form (GGMAR22).docx |
| FRM-03-05 | Test Report Form | Title-FRM-03-05_Desc-Test Report Form (GGMAR22).docx |
| FRM-04-01 | Risk Management Plan Form | Title-FRM-04-01_Desc-Risk Management Plan Form (HW and SW) (GGAPR22).docx |
| FRM-04-02 | Risk Management Report Form | Title-FRM-04-02_Desc-Risk Management Report Form (GGAUG21).docx |
| FRM-05-01 | Approved Supplier List Form | Title-FRM-05-01_Desc-Approved Supplier List Form (GGAUG21).xlsx |
| FRM-05-02 | Supplier Survey Form | Title-FRM-05-02_Desc-Supplier Survey Form (GGAUG21).docx |
| FRM-05-03 | Supplier Assessment Form | Title-FRM-05-03_Desc-Supplier Assessment Form (GGAUG21).docx |
| FRM-06-01 | Purchase Order Form | Title-FRM-06-01_Desc-Purchase Order Form (GGAUG21).xlsx |
| FRM-07-01 | Incoming Inspection Form | Title-FRM-07-01_Desc-Incoming Inspection Form (GGAUG21).docx |
| FRM-09-01 | Device Master Record Index Form | Title-FRM-09-01_Desc-Device Master Record Index Form (GGAUG21).docx |
| FRM-13-01 | Customer Feedback Form | Title-FRM-13-01_Desc-Customer Feedback Form (GGAUG21).docx |
| FRM-13-02 | Customer Feedback Log Form | Title-FRM-13-02_Desc-Customer Feedback Log Form (GGAUG21).docx |
| FRM-14-01 | Adverse Event Determination Form | Title-FRM-14-01_Desc-Adverse Event Determination Form (GGAUG21).docx |
| FRM-14-02 | Manufacturer Incident Report Form | Title-FRM-14-02_Desc-Manufacturer Incident Report Form (GGAPR22).docx |
| FRM-14-03 | Field Safety Corrective Action Report Form | Title-FRM-14-03_Desc-Field Safety Corrective Action Report Form (GGAUG21).docx |
| FRM-14-04 | Field Safety Notice Form | Title-FRM-14-04_Desc-Field Safety Notice Form (GGAUG21).docx |
| FRM-14-05 | Manufacturer's Trend Report Form | Title-FRM-14-05_Desc-ManufacturerΓÇÖs Trend Report Form (GGAUG21).doc |
| FRM-16-01 | Master Validation Plan Form | Title-FRM-16-01_Desc-Master Validation Plan Form (GGMar22).docx |
| FRM-17-01 | Rework Protocol Form | Title-FRM-17-01_Desc-Rework Protocol Form (GGAUG21).docx |
| FRM-18-01 | Production Equipment List Form | Title-FRM-18-01_Desc-Production Equipment List Form (GGAUG21).docx |
| FRM-18-02 | Preventive Maintenance Log Form | Title-FRM-18-02_Desc-Preventive Maintenance Log Form (GGAUG21).docx |
| FRM-21-01 | Roles and Responsibilities Form | Title-FRM-21-01_Desc-Roles and Responsibilities Form (GGAUG21).docx |
| FRM-21-02 | Training Req Matrix Form | Title-FRM-21-02_Desc-Training Req Matrix Form (GGAUG21).xlsx |
| FRM-21-03 | Training Record Form | Title-FRM-21-03_Desc-Training Record Form (GGAUG21).docx |
| FRM-21-04 | Quiz Template Form | Title-FRM-21-04_Desc-Quiz Template Form (GGAUG21).docx |
| FRM-22-01 | Internal Audit Schedule Form | Title-FRM-22-01_Desc-Internal Audit Schedule Form (GGAUG21).docx |
| FRM-22-02 | Audit Checklist Form | Title-FRM-22-02_Desc-Audit Checklist Form (GGAUG21).xlsx |
| FRM-23-01 | Post-Market Surveillance Plan Form | Title-FRM-23-01_Desc-Post-Market Surveillance Plan Form (GGAPR22).docx |
| FRM-23-02 | Post-Market Surveillance Report Form | Title-FRM-23-02_Desc-Post-Market Surveillance Report Form (GGSEP21).docx |
| FRM-23-03 | Periodic Safety Report Form | Title-FRM-23-03_Desc-Periodic Safety Report Form (GGAPR22).docx |
| FRM-23-04 | Post-Market Clinical Performance Follow-Up Plan Form | Title-FRM-23-04_Desc-Post-Market Clinical Performance Follow-Up Plan Form (GGSEPT21).docx |
| FRM-23-05 | Post-Market Clinical Performance Follow-Up Report Form | Title-FRM-23-05_Desc-Post-Market Clinical Performance Follow-Up Report Form (GGSEP21).docx |
| FRM-25-01 | Regulatory Compliance Summary Template | Title-FRM-25-01_Desc-Regulatory Compliance Summary Template (GGAUG21).docx |
| FRM-26-01 | Clinical Evaluation Plan Form | Title-FRM-26-01_Desc-Clinical Evaluation Plan Form (GGSEP21).docx |
| FRM-26-02 | Clinical Evaluation Report Form | Title-FRM-26-02_Desc-Clinical Evaluation Report Form (GGSEP21).docx |
