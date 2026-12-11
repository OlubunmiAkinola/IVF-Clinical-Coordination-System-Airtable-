
# IVF Clinical Coordination System

## Airtable-Based Healthcare Operations & Workflow Automation

![Platform](https://img.shields.io/badge/Platform-Airtable-18BFFF)
![Database](https://img.shields.io/badge/Database-Relational-2563EB)
![Automation](https://img.shields.io/badge/Workflow-Automation-16A34A)
![Industry](https://img.shields.io/badge/Industry-Healthcare-0891B2)
![Interfaces](https://img.shields.io/badge/Interfaces-Role--Specific-7C3AED)
![Project](https://img.shields.io/badge/Project-Portfolio-orange)

> Connecting patient information, treatment coordination, automated notifications, and operational visibility within a centralized healthcare management system.

---

## 1. Project Overview

The IVF Clinical Coordination System is an Airtable-based relational database and workflow automation solution designed to support the operational coordination of fertility treatment processes.

The system addresses a fertility clinic coordination scenario involving 60 active patients across 12 treatment stages, where patient information, medication schedules, laboratory results, appointments, and treatment progress need to be managed simultaneously.

The solution brings these operational activities together within a centralized environment using linked records, formula-based laboratory result flagging, automated notifications, role-specific interfaces, and structured daily briefings.

Rather than treating patient coordination as a collection of independent administrative tasks, the system establishes a connected operational structure that supports information visibility, timely communication, and coordinated human decision-making.

---

## 2. Project Walkthrough

Explore the system architecture, Airtable implementation, and operational workflows through the project demonstration.

[![Watch Project Walkthrough](https://img.shields.io/badge/YouTube-Watch_Project_Walkthrough-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://youtu.be/GzN7ckiumsg)

[Watch the IVF Clinical Coordination System demonstration](https://youtu.be/GzN7ckiumsg)

---

## 3. Business Problem

Fertility treatment coordination involves multiple interconnected activities that require accurate information, timely communication, and visibility across different operational roles.

The business scenario addressed by this project includes:

- Coordinating 60 active patients across multiple treatment stages.
- Managing patient and treatment information through disconnected spreadsheets.
- Manually tracking medication schedules and administration.
- Monitoring laboratory results without automated flagging.
- Coordinating appointments and treatment milestones.
- Reliance on manual reminders and individual follow-up.
- Limited centralized visibility across clinical and administrative teams.
- Repetitive preparation of operational updates.

In a healthcare environment, delayed communication or incomplete operational information can have significant consequences.

The project was designed to address these coordination challenges through structured data management and workflow automation.

---

## 4. Proposed and Implemented Solution

The solution combines five interconnected Airtable tables, automated workflows, formula-based logic, and four role-specific interfaces.

### Core Capabilities

| Capability | Implementation |
|---|---|
| Patient Management | Centralized patient records |
| Treatment Coordination | IVF cycle and treatment stage tracking |
| Appointment Management | Scheduling and automated reminders |
| Medication Management | Medication schedules and administration confirmation |
| Laboratory Management | Formula-based result categorization |
| Automated Notifications | Laboratory alerts and treatment stage notifications |
| Operational Briefings | Structured daily coordinator summaries |
| Role-Specific Interfaces | Dedicated operational views for different teams |
| Relational Database | Linked patient, cycle, appointment, medication, and laboratory records |

---

## 5. Project Scope at a Glance

| Component | Scope |
|---|---|
| Platform | Airtable |
| Business Application | Fertility clinic operations |
| Patient Coordination Scenario | 60 active patients |
| Relational Tables | 5 |
| Treatment Stages | 12 |
| Role-Specific Interfaces | 4 |
| Documented Automation Processes | 4 |
| Notification Channel | Email |
| Project Evidence | Video walkthrough |

---

## 6. System Architecture

The system uses Airtable as the central platform for relational data management, operational interfaces, formula-based logic, and workflow automation.

```mermaid
flowchart TD
    A[Patient Records] --> B[IVF Cycles]

    B --> C[Appointments]
    B --> D[Medications]
    B --> E[Lab Results]

    E --> F[Formula-Based Result Flagging]

    B --> G[Airtable Automations]
    C --> G
    D --> G
    F --> G

    G --> H[Operational Notifications]
    G --> I[Daily Briefings]

    A --> J[Role-Specific Interfaces]
    B --> J
    C --> J
    D --> J
    E --> J
```

The architecture illustrates the logical relationships between operational records, automation processes, notifications, and user interfaces.

---

## 7. Relational Database Architecture

The database consists of five linked tables that organize patient information and treatment-related activities.

### 7.1 Entity Relationship Diagram

```mermaid
erDiagram
    PATIENTS ||--o{ IVF_CYCLES : has
    IVF_CYCLES ||--o{ APPOINTMENTS : includes
    IVF_CYCLES ||--o{ MEDICATIONS : includes
    IVF_CYCLES ||--o{ LAB_RESULTS : includes
```

The diagram represents the intended logical relationships between the five Airtable tables.

### 7.2 Patients Table

The Patients table serves as the central patient information record.

Representative information includes:

- Patient name
- Date of birth
- Contact information
- Assigned coordinator
- Insurance status
- Treatment cycle history

### 7.3 IVF Cycles Table

The IVF Cycles table links treatment cycles to individual patient records.

Representative information includes:

- Linked patient
- Current treatment stage
- Cycle start date
- Stimulation protocol
- Egg retrieval information
- Embryo details
- Embryo transfer date
- Treatment outcome

### 7.4 Appointments Table

The Appointments table organizes scheduled activities associated with IVF treatment cycles.

Representative information includes:

- Linked IVF cycle
- Appointment type
- Appointment date and time
- Assigned provider
- Location
- Appointment status

### 7.5 Medications Table

The Medications table supports medication coordination and administration tracking.

Representative information includes:

- Linked IVF cycle
- Medication name
- Dosage
- Administration route
- Frequency
- Start date
- End date
- Administration confirmation

### 7.6 Lab Results Table

The Lab Results table organizes laboratory information associated with treatment cycles.

Representative information includes:

- Linked IVF cycle
- Test type
- Result value
- Reference range
- Formula-based flag status

---

## 8. IVF Treatment Lifecycle

The system tracks 12 treatment stages using structured, color-coded status fields.

| Stage | Treatment Status |
|---|---|
| 01 | Intake |
| 02 | Pre-cycle Testing |
| 03 | Cycle Planning |
| 04 | Ovarian Stimulation |
| 05 | Monitoring |
| 06 | Trigger Shot |
| 07 | Egg Retrieval |
| 08 | Fertilisation |
| 09 | Embryo Transfer |
| 10 | Two-Week Wait |
| 11 | Pregnancy Test |
| 12 | Cycle Complete |

### Treatment Stage Visualization

```mermaid
flowchart TD
    A[Intake] --> B[Pre-cycle Testing]
    B --> C[Cycle Planning]
    C --> D[Ovarian Stimulation]
    D --> E[Monitoring]
    E --> F[Trigger Shot]
    F --> G[Egg Retrieval]
    G --> H[Fertilisation]
    H --> I[Embryo Transfer]
    I --> J[Two-Week Wait]
    J --> K[Pregnancy Test]
    K --> L[Cycle Complete]
```

This diagram represents the configured operational tracking stages. It is not a clinical treatment protocol or a requirement that every patient follow an identical treatment pathway.

---

## 9. Workflow Automation

Four primary automation processes are documented within the system.

| Automation | Purpose |
|---|---|
| Laboratory Result Flagging and Alerts | Surface results requiring attention |
| Treatment Stage Notifications | Communicate treatment stage changes |
| Appointment Reminders | Support timely appointment coordination |
| Daily Morning Briefings | Consolidate operational information for coordinators |

### 9.1 Laboratory Result Flagging and Alerts

Airtable formula fields categorize laboratory results according to configured reference-range logic.

The documented categories are:

- Normal
- Review
- Critical

When a result is categorized as Critical, the notification automation is designed to send an email alert to the assigned coordinator and attending physician.

```mermaid
flowchart TD
    A[Lab Result Entered] --> B[Formula Evaluation]
    B --> C{Result Category}

    C -->|Normal| D[Normal Status]
    C -->|Review| E[Review Status]
    C -->|Critical| F[Critical Status]

    F --> G[Email Notification]
    G --> H[Assigned Coordinator]
    G --> I[Attending Physician]
```

The formula-based classification supports operational flagging and notification. Clinical interpretation and treatment decisions remain the responsibility of qualified healthcare professionals.

### 9.2 Treatment Stage Transition Notifications

When a patient's treatment cycle moves to a new stage, the automation is designed to notify the assigned coordinator.

The notification includes:

- Patient identification information
- Updated treatment stage
- Next required operational actions

This supports continuity of coordination as patients progress through their treatment cycles.

### 9.3 Appointment Reminders

The appointment reminder automation supports proactive coordination of upcoming scheduled appointments.

The documented reminder process notifies the relevant coordinator on the morning before the scheduled appointment.

This reduces reliance on manually checking appointment schedules and supports timely preparation.

### 9.4 Daily Morning Briefings

The daily briefing automation provides coordinators with a structured summary of relevant operational information.

The briefing includes:

- Active patients and their current treatment stages.
- Scheduled appointments for the day.
- Pending laboratory result flags.
- Active medications requiring administration confirmation.

The objective is to provide a consolidated operational starting point for daily coordination activities.

---

## 10. Role-Specific Airtable Interfaces

Four Airtable interfaces organize information according to different operational responsibilities.

| Role | Interface Focus |
|---|---|
| Clinical Coordinators | Patient information, treatment cycles, appointments, medications, and laboratory results |
| Nurses | Medication administrations scheduled for the day |
| Laboratory Team | Laboratory result entry and flagged results |
| Administrative Staff | Appointment scheduling and patient contact information |

### Interface Architecture

```mermaid
flowchart TD
    A[Central Airtable Database]

    A --> B[Clinical Coordinator Interface]
    A --> C[Nursing Interface]
    A --> D[Laboratory Interface]
    A --> E[Administrative Interface]
```

Role-specific interfaces support focused information presentation and operational usability.

Interface customization alone does not establish secure role-based access control. Appropriate permissions and access restrictions must be configured and independently verified before handling real patient information.

---

## 11. Technology Stack

| Technology | Application |
|---|---|
| Airtable | Centralized relational database |
| Linked Records | Relationships between operational tables |
| Formula Fields | Laboratory result categorization |
| Airtable Automations | Notifications, reminders, and briefings |
| Airtable Interfaces | Role-specific operational views |
| Email Integration | Delivery of operational notifications |
| GitHub | Project documentation and portfolio presentation |
| YouTube | Project walkthrough |

---

## 12. Technical Skills Demonstrated

This project demonstrates practical capabilities in:

- Relational database design.
- Airtable linked record architecture.
- Structured healthcare operations management.
- Workflow automation design.
- Formula-based conditional logic.
- Automated email notifications.
- Appointment coordination workflows.
- Treatment lifecycle tracking.
- Role-specific interface design.
- Operational reporting and daily briefings.
- Business process analysis.
- Technical documentation.

---

## 13. Business Value

The system is designed to support the following operational improvements:

| Operational Challenge | System Contribution |
|---|---|
| Fragmented patient information | Centralized relational records |
| Manual treatment stage tracking | Structured treatment lifecycle management |
| Manual laboratory result monitoring | Automated result flagging and notifications |
| Repetitive appointment follow-up | Automated coordinator reminders |
| Disconnected medication information | Linked medication records |
| Limited operational visibility | Role-specific interfaces |
| Repetitive daily reporting | Automated operational briefings |
| Reliance on individual knowledge | Structured and accessible operational information |

These benefits describe the intended operational contribution of the system rather than independently measured clinical or production outcomes.

---

## 14. Implementation and Validation Scope

The project documents an Airtable implementation consisting of five linked tables, treatment lifecycle tracking, formula-based laboratory result flagging, four automation processes, and four role-specific interfaces.

The accompanying walkthrough provides supporting evidence for technical review.

### Recommended Validation Areas

| Validation Area | Review Objective |
|---|---|
| Record Relationships | Confirm correct associations between patients and treatment cycles |
| Treatment Stage Tracking | Confirm stage updates are reflected correctly |
| Laboratory Flagging | Confirm configured classification logic behaves as intended |
| Critical Result Notifications | Confirm notifications reach intended recipients |
| Appointment Reminders | Confirm reminder timing and recipient selection |
| Daily Briefings | Confirm relevant information is included |
| Medication Tracking | Confirm administration status is recorded correctly |
| Interface Presentation | Confirm appropriate information is presented for each role |

These validation areas describe recommended checks and should not be interpreted as a completed formal test register.

No independently verified clinical outcomes, production reliability metrics, or quantified efficiency improvements are presented in this documentation.

---

## 15. Data Privacy and Clinical Safety

Healthcare information requires careful handling, appropriate access controls, and compliance with applicable data protection requirements.

Before any real-world deployment, the following areas require appropriate review:

- Patient information confidentiality.
- User authentication and access permissions.
- Data minimization.
- Secure notification delivery.
- Data retention and deletion procedures.
- Auditability and operational accountability.
- Clinician-approved laboratory reference ranges.
- Notification failure handling.
- Applicable healthcare and data protection requirements.

Public portfolio materials should use synthetic or appropriately de-identified information.

This project is an operational coordination solution. It is not a diagnostic system, medical device, or replacement for qualified clinical judgment.

No claim of healthcare regulatory certification or compliance is made.

---

## 16. Future Enhancement Opportunities

Potential future improvements include:

- More granular access control.
- Enhanced audit trails and activity tracking.
- Notification delivery monitoring.
- Escalation and acknowledgment tracking.
- Data quality validation.
- Additional operational reporting.
- Integration with approved clinical information systems.
- Formal security and privacy assessments.
- Expanded functional and reliability testing.

These are potential enhancements and are not represented as currently implemented features.

---

## 17. Professional Certifications

The project reflects skills developed through the following professional certifications:

- Certified Airtable Builder (2026)
- Certified Airtable Admin (2026)

---

## 18. Key Takeaway

Relational database architecture is not limited to software companies.

Organizations managing interconnected information, operational responsibilities, and recurring activities can benefit from structured data relationships and carefully designed automation.

This project demonstrates how Airtable can bring patient information, treatment coordination, operational notifications, and role-specific interfaces into a connected system.

The objective is not simply to replace spreadsheets, but to establish a more structured, visible, and coordinated operational environment.

---

## 19. About the Developer

### Olubunmi Akinola

**Operations, CRM & AI Workflow Automation Specialist**

Customer Success & Support Systems | Business Process Automation | Operational Excellence

I design and build connected business systems that bring together people, processes, data, and technology.

My work combines business operations experience with relational database design, CRM architecture, workflow automation, and structured operational solutions.

### Explore My Work

- [GitHub Profile](https://github.com/OlubunmiAkinola)
- [Professional Portfolio](https://canva.link/s8fb35cf9d0jon0)
- [NovaMind Academy – AI-Powered Customer Support Automation](https://github.com/OlubunmiAkinola/novamind-ai-customer-support-automation)
- [LinkedIn](https://www.linkedin.com/in/olubunmi-akinola-acicrm-ch-scm-cpgd-crm-mmba/)
- [Email Me](mailto:aoluwabunmilofe@yahoo.com)

---

*Building intelligent systems that connect people, processes, and technology.*

