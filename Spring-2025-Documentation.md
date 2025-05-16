# Figma
- [Link](https://github.com/UTDallasEPICS/manos-unidas-for-autismo/blob/stage/figma/S25_manos_figma.fig)

# Database Design
This section shows the organization of the database in the repository. This database helps with scheduling appointments and managing different profiles (Admin, User service/support, therapist, sponsor, patient, and parent). The different tables in the database and the relationships between them are shown below. 

## The tables:
- User - Used to manage all users on the website
- NonEmployee - Used to keep track of users who need to have more personal information (patients and parents)
- PostCodeCity - Used to keep track of postal codes (collected on the contact form)
- Patient - Used to manage patients (data collected from contact form; used for assigning appointments/therapists)
- Specialization - Gives therapists different specializations (not enum since specializations need to be added over time)
- Session - Manages the appointments and session
- SessionType - Used to store details about the session
- SessionPatient - Assigns patients and therapists to sessions
- MedicalRecord - Stores medical records for patients
- Sponsor - Manages sponsors (they sponsor patients for insurance and other purposes)
- Report - Stores progress reports for each patient
- ReportData - Stores a question and answer (stored in progress report)
- ContactForm - Stores more personal information from the contact form (patients and parents)

### User

| Column  | Description |
| ------------- | ------------- |
| id | Primary Key |
| fName | First Name |
| mInit | Middle Initial (optional) |
| lName | Last Name |
| email | Email Address (optional) |
| phone | Phone Number |
| whatsApp | WhatsApp Profile (optional) |
| contactPref | Preferred Contact (Three choices (from enum): email, phone number, or WhatsApp) |
| type | Type of user (Three choices (from enum): therapist, user services or admin) |
| Specializations | list of therapy specializations (optional; references Specialization table) |
| Sessions | list of sessions (references Session table) |
| NonEmployee | more personal details (optional; references NonEmployee table) |