# ABC Network — All Business-school EPGPians Network

**Tagline:** An individual from B school to C suite professional.

ABC is an independent, pan-India professional networking initiative intended to connect EPGP and executive management students and alumni across participating business schools.

## Current pilot

The public GitHub Pages site includes:
- Responsive ABC landing page and community purpose
- Illustrative directory cards with client-side search and filters
- Mentorship, peer learning, jobs and collaboration sections
- Firebase email/password registration and sign-in
- Firebase Google sign-in
- Member application form that writes pending applications to Firestore

**Directory note:** The visible directory cards are illustrative sample profiles, not real people. The public directory is not yet connected to live approved member records. Admin review tools, verified institution data, messaging and member opportunity posting are not yet implemented.

## Technology

- HTML, CSS and JavaScript (no build step)
- Firebase Authentication
- Cloud Firestore
- GitHub Pages deployment through GitHub Actions

## Firebase setup checklist

1. In Firebase Authentication → Sign-in method, enable Email/Password and Google.
2. In Authentication → Settings → Authorized domains, add `ahtaysham.github.io`.
3. Create the Cloud Firestore database.
4. Publish the repository's `firestore.rules` rules in Firebase Console → Firestore Database → Rules.
5. Confirm the Firebase web app configuration in the module script in `index.html` matches the dedicated ABC Firebase project.

The Firebase web configuration in the frontend identifies the project; it is not an admin credential. Never place service-account private keys or Admin SDK credentials in this repository.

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
3. Connect the directory to approved member records with privacy-conscious search.
4. Add mentorship requests, jobs/referrals and collaboration opportunities.
5. Add moderation, reporting, audit logs and admin tools.
