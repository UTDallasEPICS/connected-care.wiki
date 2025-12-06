# User Workflows — Fall 2025
_Comprehensive overview of all user roles and workflows in the Connected Care Platform._

## Overview
The platform supports multiple user roles at Fundación Manos Unidas por Autismo.  
Each role has different responsibilities and access permissions:

- Admin  
- User Service / Support  
- IT Support  
- Therapist / Coordinator  
- Parent  
- Patient  

This document summarizes:
- Role capabilities  
- Accessible pages  
- Features completed this semester  
- New systems added (Therapy Notes)  
- Next-semester recommendations  

---

# 1. Admin
![Admin](https://github.com/user-attachments/assets/ff8763d5-7a5a-4e91-8b8e-1de56fbcc676)

## Admin Pages
- `admin`
- `dashboard`
- `patientSearch`
- `patientProfile`
- `viewContactForms`
- `scheduleView`

## Admin Capabilities
### Current Features
- Manage user accounts (therapists, user-service, admins)
- View all patient profiles
- View and manage contact form submissions
- Manage session types and system configuration
- View and edit schedules
- View full therapy notes (internal)


# 2. User Service / Support
![User Service](https://github.com/user-attachments/assets/6d5333f8-6f38-4d11-83ae-4e8fb41088c7)

## Pages
- `dashboard`
- `patientSearch`
- `patientProfile`
- `viewContactForms`
- `scheduleView`

## Capabilities
###  Current
- Intake and onboard new patients
- Approve and update contact form data
- Assign therapists to patients
- Mark appointments as paid/unpaid
- Manage patient scheduling
- View internal therapy notes (all sections)
- View evaluations, reports, and all history

### TO DO
- Appointment notifications (WhatsApp/SMS/email)
- Scheduling reminders for families
- Patient birthday reminders
- Allow/deny patient self-scheduling

---

# 3. IT Support

## Pages
_No dedicated pages yet._

## Role Goals (To Be Built)
- Create/manage staff accounts  
- Add, edit, remove therapy/session types  
- Configure authentication/security  
- Support deployment + uptime  
- Manage database/indexing settings  

---

# 4. Therapists / Coordinators
![Therapists](https://github.com/user-attachments/assets/41c0c43c-e8a6-4a71-8c6d-d32b8a8a9d0f)

## Pages
- `dashboard`
- `patientSearch`
- `patientProfile`
- `viewContactForms`
- `scheduleView`

## Capabilities
### Current
- View assigned patient list  
- Write, edit, and view **Therapy Notes**  
- View other therapists’ notes on shared patients  
- Access patient histories, records, evaluations  
- Write progress reports (legacy module)  

### Therapy Notes Visibility Rules
- **Full therapy notes viewable by therapists, user service, admin**
- **Patients only see the Therapists Recommendations block**
- Internal notes stay internal:
  - objectives worked on  
  - progress notes  
  - incidents  
  - observations  
  - next session objectives  


# 5. Parent
![Parent](https://github.com/user-attachments/assets/09400409-0974-42f1-90b0-bfbce961ac67)

## Pages
- `dashboard`
- `myChildren`
- `childProfile`
- `scheduleView`

## Capabilities
### Current
- View child’s profile and contact information
- View upcoming/past appointments
- See payment status
- View child’s overall therapy plan

### Next Semester
- Ability to edit child profile fields  
- Better calendar UI  
- Notifications for:
  - appointment scheduled
  - appointment cancelled
  - reminder (24 hrs before)

---

# 6. Patient
![Patient](https://github.com/user-attachments/assets/0fe8ade1-c1cd-4dc9-ba10-e6129497bc3b)

## Pages
- `dashboard`
- `myProfile`
- `scheduleView`

## Capabilities
### Current
- View personal profile  
- View upcoming and past appointments  
- View **Therapist Recommendations** (only that section of therapy notes)

### Restrictions
Patients CANNOT view:
- progress notes  
- objectives  
- incidents  
- general observations  
- therapist internal notes  
- any evaluator diagnostic notes  

### Next Semester
- Better patient calendar (past + future appointments list)

---

# 7. Next Semester Roadmap (Based on Partner Notes & Team Work)
## Therapy & Evaluation
- Add Neurodevelopment Evaluator role
- Evaluator workflow (interviews & tests)
- Add evaluation forms and recommendations section

## Appointments & Notifications
- Allow scheduling by patients (controlled by user-service)
- WhatsApp/SMS/Email notifications
- Improved patient schedule view

## Data Enhancements
- Add ID Number to Contact Form
- Auto-generate Record Number
- Better progress graphs or summaries

## Security Enhancements
- Add passwords to login (currently code-based)
- MFA / secure authentication
- IT support panel for access management

---

# **End of User Workflows Document — Fall 2025**
