# ABC Network — All Business-school EPGPians Network

**Tagline:** An individual from B school to C suite professional.

ABC is an independent, pan-India professional networking initiative intended to connect EPGP and executive management students and alumni across participating business schools.

## Pilot status
This repository currently contains a responsive, static front-end prototype. It includes:
- ABC landing page and purpose
- Illustrative member directory with search and filters
- Mentorship, peer learning and opportunity sections
- Founding-community contact CTA

**Important:** Directory entries are illustrative sample profiles, not real people. There is no registration, authentication, database, member messaging or admin system connected yet. The contact CTA is a placeholder and must be replaced with an official address before launch.

## Technology and hosting
- Plain HTML, CSS and JavaScript (no paid framework or build step)
- GitHub Pages deployment via GitHub Actions
- Backend can later be added using a separate Supabase project, with verified onboarding and role-based access.

## Deploy
In GitHub, open **Settings → Pages** and set **Build and deployment → Source** to **GitHub Actions**. The workflow in `.github/workflows/pages.yml` will publish the site on pushes to `main`.

The expected URL is:
`https://ahtaysham.github.io/-abc-epgp-network/`

## Independence and safety
This is a new, standalone project. It is not connected to the existing EPGP Network or EPGP-18 Planner repositories, their Supabase projects, authentication, users or production data.

## Next build milestones
1. Agree on member eligibility and institution participation criteria.
2. Create a separate backend project and secure member onboarding.
3. Add verified profiles and directory permissions.
4. Add mentorship, jobs/referrals and member-led opportunities.
5. Add moderation, reporting and admin tools.
