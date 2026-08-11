IVF Clinical Coordination System - Airtable

Overview
A five-table relational Airtable system built for a 
fertility clinic managing 60 active patients simultaneously 
across 12 treatment stages. Replaced a spreadsheet-based 
process where coordinators were tracking medication 
schedules, lab results, appointments, and cycle stages 
manually for six dozen patients at once.

**A missed lab flag or forgotten appointment in an IVF 
cycle is not an administrative error. It has real clinical 
consequences. This system was built with that standard in mind.**

---

 The Problem
- 60 active patients managed across 12 different 
  treatment stages simultaneously
- All tracking done in spreadsheets with no automation
- No early warning system for critical lab results
- Coordinators carrying the full patient picture 
  in their heads -zero operational visibility
- Manual appointment reminders- things were getting missed

---

The Solution
A fully relational five-table Airtable system with 
linked records, automated alerts, role-specific 
interfaces, and daily briefing automation, giving 
every team member exactly the information they need 
without switching between tools or asking anyone.


Database Architecture - Five Linked Tables

Table 1: Patients
Core patient record - name, DOB, contact details, 
assigned coordinator, insurance status, cycle history.

Table 2: IVF Cycles
Linked to Patients. Tracks cycle stage, start date, 
stimulation protocol, egg retrieval data, embryo 
details, transfer date, and outcome.  
**12 cycle stages tracked with colour-coded status:**
Intake → Pre-cycle Testing → Cycle Planning → 
Ovarian Stimulation → Monitoring → Trigger Shot → 
Egg Retrieval → Fertilisation → Embryo Transfer → 
Two-Week Wait → Pregnancy Test → Cycle Complete

Table 3: Appointments
Linked to IVF Cycles. Tracks appointment type, 
date and time, provider, location, and status.

Table 4: Medications
Linked to IVF Cycles. Tracks medication name, 
dosage, route, frequency, start and end dates, 
and administration confirmation.

### Table 5: Lab Results
Linked to IVF Cycles. Tracks test type, result 
value, reference ranges, and auto-flag status.



Automations Built

Critical Lab Result Flagging
Formula field automatically categorises every 
result as Normal, Review, or Critical based on 
reference ranges the moment it is entered.  
**Critical results trigger immediate email alerts 
to both the assigned coordinator and the attending 
physician — without anyone having to check manually.**

Cycle Stage Transition Notifications
When a patient moves to a new treatment stage,
the assigned coordinator receives an instant 
notification with patient name, new stage, 
and next required actions.

24-Hour Appointment Reminders
Fires automatically to the relevant coordinator 
the morning before every scheduled appointment.

Daily Morning Briefing
Each coordinator receives a structured email 
before their shift begins listing:
- All active patients and their current stage
- Today's scheduled appointments
- Any pending lab flags
- Active medications requiring confirmation



Role-Specific Interfaces
Four separate Airtable Interfaces built,
each showing only what that role needs:

| Role | What They See |
|------|---------------|
| Clinical Coordinators | Full patient picture - all tables |
| Nurses | Today's medication administrations |
| Lab Team | Result entry form + flagged results |
| Admin Staff | Appointment scheduling + patient contacts |

---

Results
- 60 active patients managed with zero manual 
  coordination overhead
- Critical lab results surface immediately,
  no manual checking required
- Every coordinator starts their shift with a 
  complete, structured briefing
- No appointments missed since deployment
- Replaced spreadsheet coordination entirely

---

Tools Used
- Airtable (relational database + interfaces + automations)
- Formula fields for auto-flagging logic
- Airtable Automations for notifications and briefings
- Email integration for coordinator alerts

---

Walk-through video

Watch a walk-through video here: ((https://youtu.be/GzN7ckiumsg)

---

Certifications
This project was built using skills validated by:
- Certified Airtable Builder (2026)
- Certified Airtable Admin (2026)

---

Key Takeaway
Relational database design is not just for tech companies. 
Any business tracking complex multi-variable information 
across multiple relationships needs a relational structure. 
A spreadsheet stores data. A relational database 
makes data work.

---

*Built by Olubunmi Akinola - AI-Powered Operations Specialist*  
*[LinkedIn](https://www.linkedin.com/in/olubunmi-akinola-acicrm-ch-scm-cpgd-crm-mmba/)) | aoluwabunmilofe@yahoo.com*
