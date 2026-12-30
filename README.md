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
4. Deploy Firestore rules using the repository workflow `.github/workflows/firebase-rules.yml`. One-time owner setup: create a Firebase service account with permission to deploy Firestore rules, then add its complete JSON key as the GitHub Actions repository secret `FIREBASE_SERVICE_ACCOUNT_ABC_NATIONAL_NETWORK` (Settings → Secrets and variables → Actions). Then run Actions → Deploy ABC Firestore rules → Run workflow. Alternatively, paste `firestore.rules` into Firebase Console → Firestore Database → Rules and publish manually. GitHub Pages does not deploy Firestore rules automatically.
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
- Private one-to-one messaging is available only after an accepted connection. Conversation creation and message access are restricted by Firestore rules to the two approved participants.
- Messages are limited to 2,000 characters; message history is loaded on demand (refresh to see new messages). Push notifications and abuse-reporting/block controls remain future enhancements.

## Phase 6 — admin dashboard and institution management\n\n- Added a trusted-admin dashboard at `/admin-dashboard.html`, protected by the existing `admins/{uid}.enabled` allowlist.\n- Added operational snapshot counts for member applications, approved and pending members, active mentors, published opportunities and connection requests. Counts are loaded on demand from Firestore; this is not a page-view analytics tracker.\n- Added admin CRUD for participating institutions in `institutions` and executive programmes in `programmes`.\n- Institution and programme records are public-read and admin-write under the existing Firestore rules. Removing a directory record does not delete or rewrite member profiles.\n- Added navigation between the dashboard, member verification and opportunity moderation pages.\n\n## Phase 5 — private messaging

- Members can open a private conversation from an accepted connection.
- A conversation can be created only when the referenced connection request is accepted and both participants are approved members.
- Only the two participants can read the conversation and its messages; message creation is restricted to the authenticated sender.
- Messages are capped at 2,000 characters and cannot be edited or deleted through the client.
- The current pilot refreshes message history on demand; realtime delivery, push notifications, blocking and abuse reporting are not yet included.

## Remaining production hardening

1. Publish the latest `firestore.rules` in Firebase Console (or configure a trusted Firebase deployment credential for an automated rules workflow).
2. Test with two separate approved Firebase accounts: send/accept connection, open conversation, exchange messages, and confirm a third account is denied.
3. Add blocking, reporting, moderation audit history, notification preferences and institution-level verification tools.


Phase 4 connection request interface and Firestore rules are included in the latest release.

## Phase 10 — member engagement and collaboration

- Added `community.html`, the ABC Community Hub for approved members.
- Members can propose professional groups; proposals remain pending until an administrator approves them.
- Administrators publish events; approved members can register interest in published events.
- Approved members can publish professional discussion posts. Authors can delete their own posts; administrators can moderate all posts.
- Administrators manage official announcements, which are visible to approved members once published.
- Firestore rules restrict each collection by approval status and role. No existing member, connection, conversation or opportunity records are migrated or deleted.
- **Firebase action required:** deploy the latest `firestore.rules` from `main` using Actions → Deploy ABC Firestore rules → Run workflow before using the new hub. The website deployment alone does not publish Firestore rules.
- Added `admin-community.html` for trusted administrators to approve group proposals and publish events and official announcements. Event registration records remain private to the registering member and trusted administrators.


## Phase 12 — network engagement and impact

- Added a trusted-admin-only engagement dashboard at `/admin-engagement.html`, linked from the admin dashboard.
- Summarises approved members, active mentor profiles, published opportunities, accepted connections, mentorship requests, approved groups, published events and event registrations.
- Shows aggregate activity created in the last 30 days when Firestore timestamps are available, plus status distributions and an aggregate CSV export.
- Uses existing Firestore collections and the existing `admins/{uid}.enabled` allowlist. It does not create or migrate records, alter member access, or change Firestore rules.
- Excludes private message contents, member email addresses, UIDs and confidential safety reports from the dashboard and export.
- The report is a manually refreshed snapshot; it is not a page-view tracker or a historical analytics warehouse.


## Phase 21 — opportunity interest tracking

- Enhanced the existing `opportunity-exchange.html` rather than creating a duplicate opportunity board.
- Approved members can express interest in a published listing with an optional note (maximum 700 characters).
- Each member can create only one interest record per opportunity, using a deterministic document ID enforced by Firestore rules.
- Applicants can view their submitted interest status; listing owners can view received interest and mark it reviewed, shortlisted or declined.
- Records in `opportunityApplications` are readable only by the applicant, the relevant opportunity owner and trusted administrators. Only the opportunity owner or an administrator can update the review status.
- **Firebase action required:** deploy the updated `firestore.rules` before enabling this workflow. Do not deploy rules until reviewed; website deployment alone does not publish Firestore rules.
- End-to-end validation requires two approved test accounts and deployed rules. No production records are migrated or modified by this feature.
