# MedTrack Ghana – Data Quality Assessment Report

**Perspective:** Backend Developer  
**Dataset:** Patient Appointment CSV (Sample Extract)

## 1. Data Quality Issues Identified

| Data Quality Dimension | Affected Field(s) | Row Reference | Concrete Example | Description of Issue |
|------------------------|-------------------|---------------|------------------|---------------------|
| **Accuracy** | PhoneNumber | Row 2 (P002) | 244789012 | Phone number is missing the leading 0, making it inaccurate for Ghanaian SMS delivery standards. |
| **Completeness** | PatientName | Row 5 (P004) | Empty value | Patient name is missing entirely, resulting in incomplete patient records. |
| **Consistency** | AppointmentDate, DoctorName, PaymentStatus | Rows 1–4 | 2025-10-15, 15/10/2025, 10/16/2025; Dr. Osei vs dr. osei; Paid vs paid | Multiple formats and casing variations exist for the same logical values. |
| **Timeliness** | AppointmentDate | Row 4 (P003) | 10/16/2025 | Date format ambiguity (MM/DD/YYYY vs DD/MM/YYYY) can cause delayed or missed reminders. |
| **Validity** | AppointmentDate | Rows 2 & 4 | 15/10/2025, 10/16/2025 | Dates do not conform to the system's expected ISO format (YYYY-MM-DD). |
| **Uniqueness** | PatientID | Rows 1 & 3 (P001); Rows 2 & 6 (P002) | Duplicate IDs | Same patient identifiers appear multiple times without clear differentiation or constraints. |

## 2. Business Impact Assessment

| Data Quality Issue | Business Problem Caused | Impacted System Behavior | Most Affected Business Function |
|-------------------|-------------------------|--------------------------|--------------------------------|
| Inaccurate phone numbers | Failed SMS reminders | SMS gateway rejects malformed numbers | Operations |
| Missing patient name | Incomplete patient records | Frontend displays blank or errors during lookup | Clinical |
| Inconsistent formats | Incorrect grouping and analytics | Reports show multiple doctors or statuses incorrectly | Clinical / Operations |
| Ambiguous appointment dates | Missed or late reminders | Cron jobs schedule reminders on wrong dates | Operations |
| Invalid date formats | API validation failures | Appointments fail to load or sync | Operations |
| Duplicate patient IDs | Billing duplication or overwrite | Invoices and payments mismatch patients | Finance |

## 3. Recommended Solutions (Backend-Focused)

| Critical Issue | Backend Technical Solution | Responsible Role | Verification Method |
|----------------|----------------------------|------------------|-------------------|
| **Duplicate Patient IDs (Uniqueness)** | Enforce database UNIQUE constraint on PatientID; introduce surrogate primary key if multiple appointments per patient are expected | Backend Engineer | Database constraint tests, query to confirm no duplicates |
| **Inconsistent & Invalid Date Formats (Consistency / Validity)** | Add API-level date normalization (convert all inputs to ISO YYYY-MM-DD); reject invalid formats | Backend Engineer | Unit tests on API validators, log rejected payloads |
| **Inaccurate Phone Numbers (Accuracy)** | Implement phone number validation using regex and country-specific rules; normalize before persistence | Backend Engineer | Automated tests, SMS delivery success rate monitoring |

## 4. Backend Developer Perspective

| Aspect | Impact of Poor Data Consistency |
|--------|--------------------------------|
| **Biggest Risk** | Loss of a single source of truth, leading to conflicting records across services |
| **API Layer** | APIs return inconsistent responses, increasing client-side error handling and retries |
| **Database Layer** | Queries produce unreliable results, joins and aggregations become inaccurate |
| **Integrations** | SMS gateway fails silently; billing system charges or reconciles against wrong patient records |
| **Reporting & Analytics** | Dashboards show misleading trends, undermining clinical and operational decisions |

## Conclusion

From a backend engineering standpoint, enforcing strict validation, normalization, and database constraints is essential to restoring data integrity. Addressing these issues at the backend layer directly mitigates operational failures, financial risk, and clinical inaccuracies across MedTrack Ghana's systems.