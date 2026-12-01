# Paragon Training & Certification Platform

An online training and certification system I built for **Paragon Inspection Solutions**. It replaced a white-labelled TalentLMS site with our own platform. Inspectors learn the Tru-Fit inspection method, sit checkpoint quizzes and a final exam, and receive verifiable certificates. Administrators approve trainees, allocate courses, manage certificates, and give access to the Tru-Fit inspection app directly in AWS from the admin pages.

> This is a showcase of the project. The source code, course material and exam content are kept in a private repository. All names in the screenshots are test data.

**Live site:** https://paragon-training.netlify.app

---

## What it does

**For trainees**
- Sign up with just a name, email and password. The account waits until an admin approves it and **allocates their courses**, choosing their company and the number of attempts allowed. Each course has an **About this course** panel (introduction, learning objectives and FAQs). More courses are asked for through **Ask Paragon**.
- Work through each course section by section in a locked-down viewer. Sections can open with an **embedded training video** alongside numbered step-by-step instructions. Course PDFs are drawn onto the page with no download or print option, a visible watermark over the content shows the trainee's name and © Paragon, and a hover magnifier helps with detailed inspection images.
- Take a photo at the start of each course to confirm identity.
- Answer checkpoint questions to unlock the next section. Attempts are limited and questions are shuffled on every attempt.
- Sit a single-attempt, **timed** final exam (90 seconds per question) with an 80% pass mark. A **live camera photo** is taken at the start and printed on the certificate. Running out of time fails the exam. Exams are marked on the server, so the answers never reach the browser.
- Sit a timed **online practical exam** (one hour) for the Part 2 courses.
- Receive a **Certificate of Training** and a **Certificate of Examination** as PDFs by email. The examination certificate has an expiry date and a renewal window.
- Can't start training until Paragon has placed them in their company, because the company decides which Tru-Fit database their inspection uploads go to.
- Send Paragon a request through **Ask Paragon**: help with a course, a copy of a course, a reasonable adjustment, or a data request.

**For administrators**
- A dashboard listing what needs action:
  - new sign-ups to approve and allocate courses to;
  - trainees who are stuck (out of attempts or failed the exam);
  - practical sign-offs;
  - access to grant;
  - emails that failed to send;
  - requests from trainees.
- A **company list** managed by admins. Trainees are placed in a company when their course is approved, and a course can't be approved without one.
- A **Certificates** area with two kinds of change, applied to all of an inspector's certificates at once:
  - **Correction** (e.g. a name typo): same numbers and dates.
  - **Re-issue** (e.g. a new employer): new certificate numbers dated today, with the original expiry dates. The old numbers show **Replaced** on the public check page and point to the new ones.
  
  Either way the PDFs are made and **emailed automatically**, and every change is recorded with who made it, when and why.
- **Tru-Fit app access managed from the site.** A panel on each student record creates the trainee's app login (AWS emails them a temporary password) and sets their access from their certificates: *Training* while they learn, *Visual* after Part 1, *Certified* after Part 2, and *Data page* after the system-admin course (AU01). Removing access is a separate, explicit action with a reason.
- **Typo-proof organisations.** Each company is linked to its organisation in AWS by picking from the organisations that already exist, behind a clear warning, because a misspelt organisation would send inspection data to the wrong place.
- A full student record:
  - progress, and attempts used on each section;
  - every answer given;
  - start and exam photos;
  - certificates, which can be withdrawn with a reason;
  - an **audit log** of every admin action;
  - a history of name and company changes.
- A one-click **PDF training record** for audits.
- Housekeeping for data retention (expired photos, inactive accounts).

**For clients and employers**
- A public **certificate verification page**, modelled on industry certification registers. Entering any one of a person's certificate numbers shows the holder, their company and **all their valid certificates**, each with its most recent previous certificate. There is no name search, and no photos, emails or scores are shown.
- A clear warning, on the verification page and on the certificate itself, that the company shown is the Tru-Fit database the holder's inspections upload to, so a new employer knows to contact Paragon before any data is uploaded.

## Screenshots

| | |
|---|---|
| ![Admin dashboard](screenshots/admin-dashboard.png) **Admin dashboard**: everything waiting for action | ![Student record](screenshots/student-record.png) **Student record**: progress, attempts, certificates, audit log |
| ![Approve a course](screenshots/approve-course.png) **Approving a course request**: choosing the trainee's company and attempt limits | ![Trainee course page](screenshots/trainee-course.png) **Trainee course page** |
| ![Certificate PDF](screenshots/certificate-pdf.png) **Generated certificate** (PDF) with the Tru-Fit database notice | ![Verify a certificate](screenshots/verify-certificate.png) **Public verification**: the holder and all their valid certificates |
| ![Certificate changes](screenshots/certificate-changes.png) **Certificates area**: change company or name, re-issue, change history | ![Section video](screenshots/section-video.png) **Course section** with an embedded video and step-by-step instructions |
| ![Ask Paragon](screenshots/ask-paragon.png) **Ask Paragon**: help, course copies, adjustments and data requests | ![Certificates](screenshots/certificates.png) **Certificates of training and examination** |
| ![Tru-Fit app access](screenshots/trufit-access.png) **Tru-Fit app access** on a student record: login, access and organisation in AWS | ![AWS organisation](screenshots/aws-organisation.png) **Linking a company to its AWS organisation**, picked from a list behind a typo warning |

## How it's built

```mermaid
flowchart LR
  T[Trainee / Admin browser] -->|HTTPS| N[Netlify<br/>static site: HTML, CSS, JS]
  T -->|Auth + data, row-level security| S[(Supabase Postgres)]
  T -->|Signed file access| ST[Supabase Storage<br/>course PDFs, photos, certificates]
  S -->|Database webhooks<br/>pg_net + shared secret| F[Edge Function<br/>Deno / TypeScript]
  F -->|PDF certificates<br/>pdf-lib| ST
  F -->|SMTP| G[Google Workspace email]
  V[Anyone with a certificate number] -->|certificate check function| S
  T -->|Admin buttons| A[Edge Function<br/>aws-access]
  A -->|Signed request, AWS Signature v4| B[AWS Lambda<br/>access bridge]
  B -->|Create login| C[Cognito<br/>Tru-Fit app logins]
  B -->|Set roles + organisation| D[(DynamoDB<br/>app access table)]
```

| Layer | Technology |
|---|---|
| Front end | Plain JavaScript single-page app (no framework), PDF.js for the secure viewer (cached in the browser and refreshed when a course file changes), jsPDF for training records, privacy-enhanced YouTube embeds |
| Hosting | Netlify, with a strict Content Security Policy and security headers |
| Database & auth | Supabase (PostgreSQL), email/password auth, row-level security on every table |
| Server logic | PostgreSQL functions (security definer) for marking, attempt limits, certificates and access rules |
| Background jobs | Supabase Edge Function (Deno/TypeScript): certificate PDFs, re-issues, all emails, failure logging |
| Bot protection | Cloudflare Turnstile on sign-up, sign-in and password reset |
| Email | Google Workspace SMTP via nodemailer |
| App access bridge | AWS Lambda (Node.js 22) behind an IAM-authenticated Function URL, defined in an AWS SAM template; signed calls from a Supabase Edge Function |

## Security and data protection highlights

- **Server-side marking.** Correct answers are hidden from trainees at database level. Scores, attempt limits and pass marks are enforced in PostgreSQL, not the browser.
- **Row-level security.** Trainees can only ever read their own records. Admin actions go through checked functions.
- **Gated course content.** Course files only open for approved trainees who have completed the identity photo step.
- **Tamper-evident certificates.** Each has a unique number, can be checked publicly, and can be withdrawn. Changes to the name or company on a certificate are logged and shown on the public check.
- **Audit trail.** Every admin action records who did it and when.
- **Privacy by design.** The platform supports:
  - a privacy notice and terms acceptance (versioned);
  - data requests (copy, correction, deletion) with reply-by tracking;
  - retention housekeeping;
  - UK GDPR and Data (Use and Access) Act complaint handling.
- **Hardened emails.** Webhooks are authenticated with a secret held only in the database, and every send or failure is logged and shown to admins.
- **Least-privilege AWS access.** The training site never holds broad AWS credentials:
  - Its key can do one thing: call the access bridge.
  - The bridge's own permissions allow only creating or reading app logins in one user pool, and reading or updating five named fields in one table.
  - Requests that don't name their fields are refused outright.
  - It cannot delete anything, read inspection data, or touch other services.
  - Temporary passwords go straight to AWS and are never stored or logged.
- **Timed, photographed exams.** The exam clock and the closing of overdue exams run on the server, and the exam photo is taken from the live camera only.

## Development approach

I designed and built this with the help of AI coding tools, owning the requirements, design decisions, testing and deployment. Features were tested against a local PostgreSQL copy of the schema, automated browser tests (Playwright), and unit tests for the AWS bridge and access rules (with fake AWS services) before each deployment.

---

© Paragon Inspection Solutions. Shared as a portfolio example; source available on request.
