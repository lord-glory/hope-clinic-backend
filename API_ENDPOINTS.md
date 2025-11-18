# Hope Clinic API - Complete Endpoint Reference

## Base URL
\`http://localhost:3000/api/v1\`

## Authentication

All endpoints (except those marked **public**) require:
\`\`\`
Authorization: Bearer <access_token>
\`\`\`

## Auth Endpoints

### Register User [PUBLIC]
\`POST /auth/register\`

### Login [PUBLIC]
\`POST /auth/login\`

### Refresh Token [PUBLIC]
\`POST /auth/refresh\`

---

## Patients Module

### Create Patient
\`POST /patients\` - Requires: RECEPTIONIST, ADMIN

### List Patients
\`GET /patients?page=1&limit=10&searchTerm=name\`

### Get Patient
\`GET /patients/:id\`

### Find Patient by Phone
\`GET /patients/phone/:phoneNumber\` [PUBLIC]

### Find Patient by Number
\`GET /patients/number/:patientNumber\` [PUBLIC]

### Update Patient
\`PATCH /patients/:id\`

### Deactivate Patient
\`PATCH /patients/:id/deactivate\` - Requires: ADMIN

### Get Patient Statistics
\`GET /patients/stats\` - Requires: ADMIN

---

## Vital Signs Module

### Record Vital Signs
\`POST /vital-signs\` - Requires: NURSE, DOCTOR

### Get Patient Vital Signs
\`GET /vital-signs/patient/:patientId?page=1&limit=10\`

### Get Latest Vital Signs
\`GET /vital-signs/patient/:patientId/latest\`

---

## Consultations Module

### Create Consultation
\`POST /consultations\` - Requires: DOCTOR, RECEPTIONIST

### List Consultations
\`GET /consultations?page=1&limit=10&patientId=:id&doctorId=:id&status=:status\`

### Get Consultation
\`GET /consultations/:id\`

### Get Doctor Consultations
\`GET /consultations/doctor/:doctorId?page=1&limit=10\`

### Get Patient Consultations
\`GET /consultations/patient/:patientId?page=1&limit=10\`

### Update Consultation
\`PATCH /consultations/:id\` - Requires: DOCTOR

### Change Consultation Status
\`PATCH /consultations/:id/status\` - Requires: DOCTOR, RECEPTIONIST

### Get Doctor Daily Schedule
\`GET /consultations/schedule/:doctorId/:date\`

### Get Consultation Statistics
\`GET /consultations/stats?doctorId=:id\`

---

## Appointments Module

### Book Appointment [PUBLIC]
\`POST /appointments\`

### List Appointments
\`GET /appointments?page=1&date=:date&doctorId=:id&status=:status\`

### Get Available Slots [PUBLIC]
\`GET /appointments/available-slots/:doctorId/:date?duration=30\`

### Get Appointment
\`GET /appointments/:id\`

### Update Appointment
\`PATCH /appointments/:id\`

### Cancel Appointment
\`PATCH /appointments/:id/cancel\`

---

## Prescriptions Module

### Create Prescription
\`POST /prescriptions\` - Requires: DOCTOR

### List Prescriptions
\`GET /prescriptions?page=1&limit=10&patientId=:id&status=:status\`

### Get Patient Prescriptions
\`GET /prescriptions/patient/:patientId?page=1&limit=10\`

### Get Prescription
\`GET /prescriptions/:id\`

### Update Prescription
\`PATCH /prescriptions/:id\` - Requires: DOCTOR

### Mark as Dispensed
\`PATCH /prescriptions/:id/dispense\` - Requires: PHARMACIST

### Generate QR Code
\`POST /prescriptions/:id/qr-code\`

### Print Prescription
\`POST /prescriptions/:id/print\`

### Get Prescription Statistics
\`GET /prescriptions/stats\` - Requires: ADMIN, PHARMACIST

---

## Medicines Module

### Add Medicine
\`POST /medicines\` - Requires: ADMIN, PHARMACIST

### List Medicines
\`GET /medicines?page=1&limit=10&search=:term\`

### Get Medicine
\`GET /medicines/:id\`

### Update Medicine
\`PATCH /medicines/:id\` - Requires: ADMIN, PHARMACIST

### Add Stock
\`POST /medicines/:id/stock\` - Requires: PHARMACIST, ADMIN

### Get Stock Total
\`GET /medicines/:id/stock\`

### Get Low Stock Medicines
\`GET /medicines/low-stock\` - Requires: PHARMACIST, ADMIN

### Get Expired Batches
\`GET /medicines/expired\` - Requires: PHARMACIST, ADMIN

---

## Pharmacy Module

### Dispense Medicine
\`POST /pharmacy/dispense\` - Requires: PHARMACIST

### Get Dispensing Records
\`GET /pharmacy/dispensing-records?page=1&patientId=:id&prescriptionId=:id\` - Requires: PHARMACIST, ADMIN

### Get Pharmacy Statistics
\`GET /pharmacy/stats\` - Requires: PHARMACIST, ADMIN

---

## Billing & Invoices

### Create Invoice
\`POST /invoices\` - Requires: ACCOUNTANT, RECEPTIONIST

### List Invoices
\`GET /invoices?page=1&limit=10&patientId=:id&status=:status\`

### Get Invoice
\`GET /invoices/:id\`

### Cancel Invoice
\`PATCH /invoices/:id/cancel\` - Requires: ACCOUNTANT, ADMIN

---

## Payments

### Record Payment
\`POST /payments\` - Requires: ACCOUNTANT, RECEPTIONIST

### Get Invoice Payments
\`GET /payments/invoice/:invoiceId\`

### Get Payments by Method
\`GET /payments/by-method?startDate=:date&endDate=:date\` - Requires: ACCOUNTANT, ADMIN

---

## Billing Reports

### Get Daily Report
\`GET /billing/daily-report\` - Requires: ACCOUNTANT, ADMIN

### Get Monthly Report
\`GET /billing/monthly-report?year=2025&month=1\` - Requires: ACCOUNTANT, ADMIN

### Get Patient Account
\`GET /billing/patient-account?patientId=:id\`

### Get Financial Summary
\`GET /billing/financial-summary\` - Requires: ACCOUNTANT, ADMIN

---

## Insurance

### Create Insurance Plan
\`POST /insurance\` - Requires: ADMIN

### List Insurance Plans
\`GET /insurance?page=1&limit=10\`

### Get Insurance Plan
\`GET /insurance/:id\`

### Update Insurance Plan
\`PATCH /insurance/:id\` - Requires: ADMIN

### Delete Insurance Plan
\`DELETE /insurance/:id\` - Requires: ADMIN

---

## Tariff

### Create Tariff Item
\`POST /tariff\` - Requires: ADMIN

### List Tariff Items
\`GET /tariff?page=1&limit=10&category=:category\`

### Get Tariff Item
\`GET /tariff/:id\`

### Update Tariff Item
\`PATCH /tariff/:id\` - Requires: ADMIN

### Delete Tariff Item
\`DELETE /tariff/:id\` - Requires: ADMIN

---

## Dashboard

### Get Overview
\`GET /dashboard/overview\`

### Get Top Patients
\`GET /dashboard/top-patients?limit=10\`

### Get Consultation Statistics
\`GET /dashboard/consultation-stats?days=7\`

### Get Revenue Statistics
\`GET /dashboard/revenue-stats?days=7\`

### Get Alerts
\`GET /dashboard/alerts\`

---

## Users Management

### Create User [ADMIN ONLY]
\`POST /users\` - Requires: ADMIN

### List Users [ADMIN ONLY]
\`GET /users?page=1&limit=10\` - Requires: ADMIN

### Get User
\`GET /users/:id\`

### Update User
\`PATCH /users/:id\`

### Delete User [ADMIN ONLY]
\`DELETE /users/:id\` - Requires: ADMIN

### Toggle User Active Status
\`PATCH /users/:id/toggle-active\` - Requires: ADMIN

---

## Health & Status

### Health Check [PUBLIC]
\`GET /health\`

### API Version [PUBLIC]
\`GET /version\`

---

## User Roles

- **admin**: Full system access
- **doctor**: Consultations, prescriptions, patient access
- **nurse**: Vital signs, patient records
- **receptionist**: Patient registration, appointments, invoicing
- **pharmacist**: Pharmacy operations, medicine management
- **laboratory_technician**: Lab tests (future)
- **accountant**: Billing, payments, reports
- **patient**: View own records (future portal)
