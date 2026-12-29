# ABC Network — All Business-school EPGPians Network

**Tagline:** An individual from B school to C suite professional.

ABC is an independent, pan-India professional networking initiative intended to connect EPGP and executive management students and alumni across participating business schools.

## Current pilot

The public GitHub Pages site includes:
- Responsive ABC landing page and community purpose
- Verified member directory connected to approved Firestore profiles (signed-in access only)
- Live institution and sector filters with privacy-conscious profile display
- Mentorship, peer learning, jobs and collaboration sections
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

## Next milestones

1. Complete end-to-end authentication and application testing.
2. Establish institution/programme verification and trusted admin access.
3. **Completed in this phase:** connect the directory to approved member records with privacy-conscious search and filters.
4. Add mentorship requests, jobs/referrals and collaboration opportunities.
5. Add moderation, reporting, audit logs and admin tools.
