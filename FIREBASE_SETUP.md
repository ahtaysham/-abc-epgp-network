# Firebase setup for ABC Network

ABC uses Firebase Authentication + Cloud Firestore on the no-cost Spark plan for the pilot. This is a separate backend from every EPGP project.

## Create the project
1. Open https://console.firebase.google.com/
2. Select **Add project** and name it `abc-national-network`.
3. Google Analytics is optional; it can be disabled for the pilot.
4. Keep the project on the **Spark (no-cost) plan**. Do not add a billing account or upgrade to Blaze.
5. In Project settings → General → Your apps, register a **Web app** named `ABC Network Web`.
6. Copy the Firebase web app configuration. This config is designed to be used in the browser; it is not an admin/service-account credential.

## Enable sign-in
1. Open Build → Authentication → Get started.
2. Enable **Email/Password** and optionally **Google** sign-in.
3. Add the published GitHub Pages hostname to Authentication → Settings → Authorized domains:
   `ahtaysham.github.io`

## Create the database
1. Open Build → Firestore Database → Create database.
2. Choose production mode and a region close to your expected members. Firestore location cannot be changed after creation; choose carefully.
3. Publish the rules from `firestore.rules` in this repository.

## Send configuration
Send the Firebase **web app config object** (apiKey, authDomain, projectId, storageBucket, messagingSenderId, appId). These browser configuration values are not service-account secrets. Never send a service account JSON, private key, or Admin SDK credential.

## ABC onboarding model
- User signs in with email/password or Google.
- Member submits institution, programme, batch, professional details and verification evidence reference.
- Application starts as `pending`.
- An administrator reviews the evidence and approves or rejects the member.
- Only approved members appear in the national directory.
- Admin privileges must be assigned through trusted Firebase custom claims, never through a user-editable profile field.

## Spark plan limits
Firebase's current documentation lists no-cost Authentication for most sign-in methods and Firestore allowances including 1 GiB stored data, 50,000 reads/day and 20,000 writes/day. Exceeding Spark quotas can make the affected product unavailable until the quota resets. Phone/SMS authentication and Cloud Functions are not included as free Spark services. See:
- https://firebase.google.com/docs/projects/billing/firebase-pricing-plans
- https://firebase.google.com/docs/auth
