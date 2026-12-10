BRICKVILLE DEVELOPER PORTAL — STATIC PROTOTYPE

Open index.html in a modern browser. No installation or server is required to preview the interface.

WHAT IT DOES
- Collects legal name, country, contact email, applicant type, company details (for company applicants), and intended use.
- Shows a draft confidentiality undertaking (NDA) and requires acknowledgement.
- Requires typed legal name to match the legal name entered in the application.
- Creates a Pending manual review record in browser localStorage and lets the applicant download a JSON copy.
- Includes a local status lookup for records created in that same browser. If an administrator approves the record in that same browser profile, the status lookup reveals the bundled Brickville MSI download.

IMPORTANT LIMITATION
This is a front-end demo only. It has no server, shared database, authentication, secure file storage, remote application delivery, or real admin review queue. The localStorage data stays on the applicant's device. The approval/download flow only works as a demonstration when the applicant and administrator use the same browser profile on the same computer. It does not send applications to you or synchronize approvals across devices. The supplied MSI is bundled at downloads/Brickville-Installer.msi. A real multi-user application and approval workflow requires a backend or trusted hosted form/database service.

NDA NOTICE
The NDA is placeholder draft text, not legal advice and not a finalized binding agreement. Before launch, have a qualified lawyer review it, identify the actual Brickville contracting legal entity, choose governing law/jurisdiction, and implement a suitable signature process. Avoid collecting identity documents or sensitive personal data until you have a lawful basis, privacy notice, secure handling, and retention policy.

MSI INSPECTION NOTE
The supplied brickville installer.msi was identified as a Windows Installer package with x64 template metadata. Readable installer strings show standard Visual Studio setup wizard resources and the embedded filename blackhole.exe. The package was not executed, and the complete MSI database/cabinet payload was not extracted in this environment; therefore this is not a full software/security audit.

ADMIN LOGIN PROTOTYPE
- Open admin.html from the same folder to create an administrator username/password on this browser.
- After setup, sign in to view, approve/reject, and export applications created in this same browser.
- The local password verifier uses browser SHA-256 hashing, but this is NOT production authentication. The static site can be inspected or modified by a technically capable user, and no applications submitted from other devices will appear here.
- A real multi-user administrator account and remote review queue require a backend/authentication provider. Do not treat this local login as a security boundary.
