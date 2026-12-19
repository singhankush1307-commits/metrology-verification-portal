# metrology-verification-portal
Role-based Flask e-Governance portal for verifying weighing &amp; measuring instruments with trigger-enforced workflows, QR/PDF certificates, and public verification

Metrology Verification Portal is a role-based e-Governance web application built with Python & Flask for managing the end-to-end verification of weighing and measuring instruments (SIH26036 prototype).

It guides applications through a strict, SQLite trigger-enforced state machine (SUBMITTED → ASSIGNED → INSPECTED → APPROVED / REJECTED) across four roles — Business Owners, Administrators, Legal Metrology Officers (LMO), and Govt. Approved Test Centres (GATC). Inspection verdicts are computed automatically from test readings and category tolerances, generating UUID + QR-coded HTML and PDF certificates that anyone can verify publicly without logging in (via web page or JSON API).

Key highlights: 4-tier RBAC · Immutable append-only audit log · Automated PASS/FAIL verdict calculation · Custom QR generator & ReportLab PDF certificates · PBKDF2-SHA256 auth & CSRF protection

Tech stack: Python · Flask · SQLite · Jinja2 · Pillow · ReportLab
