# ABC Network — All Business-school EPGPians Network

**Tagline:** An individual from B school to C suite professional.

ABC is an independent, pan-India professional networking initiative intended to connect EPGP and executive management students and alumni across participating business schools.

## Current pilot

The public GitHub Pages site includes:
- Responsive ABC landing page and community purpose
- Verified member directory connected to approved Firestore profiles (signed-in access only)
- Live institution and sector filters with privacy-conscious profile display
- Member opt-in mentorship profiles and mentorship request submission
- Member-submitted jobs, referrals and collaboration opportunities with administrator moderation
- Firebase email/password registration and sign-in
- Firebase Google sign-in
- Member application form that writes pending applications to Firestore

**Directory access:** The member directory requires sign-in **and an approved ABC membership**. It reads only records whose status is `approved`. It displays professional profile fields only; member email addresses and Firebase account identifiers are not displayed. Pending and rejected applicants cannot browse the directory.

## Technology

- HTML, CSS and JavaScript (no build step)
- Firebase Authentication
- Cloud Firestore
- GitHub Pages deployment through GitHub Actions

## Firebase setup checklist

1. In Firebase Authentication → Sign-in method, enable Email/Password and Google.
2. In Authentication → Settings → Authorized domains, add `ahtaysham.github.io`.
3. Create the Cloud Firestore database.
4. Publish the repository's `firestore.rules` rules in Firebase Console → Firestore Database → Rules. Repeat this step whenever the rules file changes; GitHub Pages does not deploy Firestore rules automatically.
5. Confirm the Firebase web app configuration in the module script in `index.html` matches the dedicated ABC Firebase project.

The Firebase web configuration in the frontend identifies the project; it is not an admin credential. Never place service-account private keys or Admin SDK credentials in this repository.

## Administrator verification

The admin portal is available at `/admin.html`. Access is controlled by a Firestore allowlist, not by a client-side role selector.

To provision the first trusted administrator:
1. Have the intended administrator create an account through the public site.
2. In Firebase Authentication → Users, locate that account and copy its exact UID.
3. In Firestore Console, create a collection named `admins` if it does not exist.
4. Create a document whose document ID is exactly that Firebase Auth UID.
5. Add a Boolean field `enabled` with value `true`.
6. Publish the repository's updated `firestore.rules` rules.

Only a trusted project owner should create or disable these allowlist documents directly in Firebase Console. The public application and admin portal cannot write to `admins`. Never share the UID publicly or grant admin access to unverified accounts. To revoke access, delete the admin document or set `enabled` to false in the Firebase Console.

## Firestore data model

- `institutions/{institutionId}`: institution directory metadata; public read, admin write.
- `programmes/{programmeId}`: programme metadata; public read, admin write.
- `members/{uid}`: one application/profile document per Firebase Authentication user.

New applications are created with `status: "pending"` and `role: "member"`. Users cannot approve themselves or assign themselves an admin role. The current rules reserve approval and deletion for a trusted admin claim. Admin custom claims must be assigned through a trusted server-side process; never from the browser.

## Deploy

The workflow at `.github/workflows/pages.yml` deploys the repository root to GitHub Pages on pushes to `main`.

Live pilot:
https://ahtaysham.github.io/-abc-epgp-network/

## Independence and safety

This is a standalone project. It is not connected to the existing EPGP Network or EPGP-18 Planner repositories, their Firebase/Supabase projects, authentication, users or production data.

## Phase 3 — mentorship and opportunities

- Approved members can opt in to a mentorship profile and set their areas, introduction and availability.
- Approved members can request mentorship from active mentor profiles.
- Approved members can submit jobs, referrals, projects and collaboration opportunities.
- Opportunity submissions remain private with `pending` status until a trusted administrator publishes them.
- Administrators can review submissions at `/admin-opportunities.html`; access uses the same Firestore `admins/{uid}` allowlist as member verification.
- Mentorship requests are visible only to their sender, intended mentor and trusted administrators. The intended mentor can accept or decline using the secured Firestore rules (inbox UI is a subsequent enhancement).

## Phase 4 — member connections

- Approved members can send connection requests from the verified directory.
- Members can review incoming and sent requests and accept or decline incoming requests.
- Connection request reads are restricted to the two participating approved members and trusted administrators.
- Firestore verifies that the recipient is an existing approved member before accepting a connection request.
- The directory hides the signed-in member's own profile, shows pending/accepted request states, and checks for existing requests before creating another.
- **Firebase Console action required:** publish the updated `firestore.rules` from this repository in Firestore → Rules. GitHub Pages deploys the website only; it does not publish Firestore security rules.
- This milestone does not yet include private chat or push notifications; those require a separate secure messaging design and notification delivery service.

## Next milestones

1. Add private messaging between accepted connections, with abuse reporting and blocking.
2. Add opportunity contact / application workflows without exposing private email addresses.
3. Add notification preferences, moderation audit history and institution-level verification tools.


Phase 4 connection request interface and Firestore rules are included in the latest release.
