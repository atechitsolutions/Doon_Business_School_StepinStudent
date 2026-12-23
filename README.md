# Doon Business School, Dehradun × StepinStudent

A responsive admissions enquiry landing page for Doon Business School / DBS Global University, focused on the B.Com with UK-ACCA programme. Built with React JSX, Vite, Tailwind CSS, Framer Motion and Lucide React, plus Java 21 Spring Boot REST APIs and MySQL persistence.

## Official information used
- Main website: https://doonbusinessschool.com/
- B.Com with UK-ACCA: https://doonbusinessschool.com/bcom-ukacca
- B.Com programme pathways: https://doonbusinessschool.com/bcom
- Contact: https://doonbusinessschool.com/contact-us
- Official contact listing: Mi-122, Behind Pharma City, Selaqui, Dehradun, Uttarakhand 248011, India; admissions +91 7259162060; admissions@doonbusinessschool.com.
- The official B.Com with UK-ACCA page describes exemptions of up to 9 ACCA papers. Actual exemptions depend on the student's profile and ACCA's current rules; confirm directly before advising applicants.
- The official B.Com page currently lists a minimum 60% in Class XII and an admission process involving a national-level entrance examination, online interview and writing test. Confirm current intake criteria directly with admissions.
- Official programme page lists fee components for the 2026–29 cohort and states examination cost is additional; do not reuse these figures for another intake without confirmation.

## Important authorization and privacy
This is a StepinStudent-operated admission enquiry/lead-management page, NOT the official Doon Business School / DBS Global University website. Do not imply ownership, endorsement or authorized partnership unless a written agreement exists. Use institutional name, logo, marks, copy and official photos only after written authorization. The included photos are illustrative Unsplash image URLs and are not official DBS campus images. Replace them with approved/licensed assets before publishing ads. Add an approved logo URL in `frontend/src/config.js`.

The form requires contact consent for StepinStudent and has a separate optional consent checkbox for sharing enquiry details with Doon Business School / DBS Global University. Do not share leads with the institution unless the student explicitly opts in and the required partner/data-processing agreement is in place.

## Run frontend
Requires Node.js LTS and npm.
```powershell
cd frontend
npm install
npm run dev
```
Open the local Vite URL printed in the terminal (normally http://localhost:5173).

## Run backend
Requires Java 21, Maven and MySQL.
1. Create/configure the MySQL database using `backend/src/main/resources/db/schema.sql`.
2. Copy `backend/.env.example` values into your environment or configure `backend/src/main/resources/application.yml`.
3. In another PowerShell terminal:
```powershell
cd backend
mvn clean install
mvn spring-boot:run
```
Configure SMTP and `LEAD_NOTIFICATION_EMAIL` to receive notifications in your StepinStudent inbox. Gmail SMTP requires an App Password.

## Features
- Responsive DBS-themed admissions landing page with mobile navigation.
- B.Com with UK-ACCA feature section and other programme discovery.
- Admission enquiry form with mobile/email validation and separate consent.
- UTM campaign attribution.
- Unique lead reference ID, MySQL persistence and email alert.
- Admin APIs to list leads, assign counsellors and update status.

## API
- `POST /api/leads`
- `GET /api/health`
- `GET /api/admin/leads` (X-Admin-Key)
- `PATCH /api/admin/leads/{id}/assign` (X-Admin-Key)
- `PATCH /api/admin/leads/{id}/status` (X-Admin-Key)

## Production checklist
Add real authentication/authorization (JWT/OIDC), CAPTCHA, rate limiting, audit trail, encryption at rest, privacy notice, retention/deletion policy, HTTPS, secure secrets, SPF/DKIM/DMARC, backups and monitoring. The admin key approach is a starter, not production identity management.
