# Portfolio Site — Design Doc (Outline)

_Draft outline, 2026-11-13 (updated 2026-11-27). JJ to fill in details; bring back for a polished version._

**Links:** [Trello board](https://trello.com/b/6tDim272/portfolio-site) · [Walking skeleton card](https://trello.com/c/HiilLrXW) · [Markdown Quick Reference](Markdown_Quick_Reference.md)

## 1. Vision
This site should act as a home for all of my extracurricular work. I want it to be a home for all things creative and productive. Hiring managers should be able to come here and view my technical projects, and potential fans or others interested in my creative projects should be able to find what they want here as well. Perhaps I will add a blog feature at some point. Design wise, it should also be expressly me, coloring and all.  

## 2. Audience & goals
- Primary: recruiters and hiring managers
- Secondary: collaborators and fans of my music (all 3 of them)
- A visitor should walk away from the site with the full breadth of my extracurricular output. I want them to see my multifaceted personality. 


## 3. Rev 1 scope
**Must-have**
- Home/About
- Technical area
- Audio/Art area (incl. PSV demo EP listing w/ Bandcamp embed)
- Project detail pages (is this needed anymore for rev 1?)
- Contact Information

**Stretch (can slide to rev 2)**
- Project detail

**Not in rev 1**
- GitHub activity feed
- Blog
- All-Star Studio site link
- API + database
- Admin page

## 4. Pages
Short description of each page and what's on it.
- Home/About: The home page should be a welcoming page that has my name, a bio, and some general information. It should also have access to the other pages.
- Code: This should include cards with descriptions of any personal coding or game projects.
- Audio: The audio page should include cards of released projects and a bandcamp embed for each.
- Contact:
- Admin (stretch):

## 5. Data shapes
List fields so the static JSON matches the future API.
- Profile (served by `GET /api/profile` in the walking skeleton; feeds Home/About): name, bio (both required/non-nullable)
- Project (Code/Audio tags):
- Release:
- Track:
- ProgressNote:

## 6. Tech decisions
- Project template: Visual Studio "React and ASP.NET Core" (one solution, client + server projects)
- Front end: React with TypeScript, raw CSS (design tokens in :root + CSS Modules)
- Back end: ASP.NET Core API, Entity Framework
- Database: SQL Server in Docker (local); Azure SQL Database free offer (production)
- Hosting: Azure Static Web Apps (Free) for React; App Service F1 (Free) for API
- Deploys: GitHub Actions for both the front end (Static Web Apps) and the API (App Service), building and deploying on every push to main. Visual Studio Publish stays available as a manual fallback for the API
- Front end → API in local dev: Vite proxy forwards everything under `/api` to the ASP.NET Core API
- Front end → API in production: React reads the API base URL from a Vite environment variable (the template's dev proxy is local only); the API allows the Static Web Apps URL via CORS
- Build order: walking skeleton first (minimal endpoint + component, deployed end to end), then front end (static JSON), then API + DB
- Domain: buy before launch (~$12/yr)

## 7. Visual direction
_TBD — pending inspiration notes (due Dec 6)._
- Mood words:
   1. Contemplative
- Inspiration links (+ why): 
   1. [New Moon Site](https://www.newmoondowntown.com/): I really like the simplicity and the adherence to a theme. Also the little animations are nice. 
   2. [Shor Othman's Site](https://shoroth.com/): This is my friend's portfolio site. Has some cool design and also gives me an idea of how to structure different sections. Eventually this could become just a hub to gather all of my work, which I would like.
- Palette:
- Fonts:
- Wireframes: save images in the repo (e.g. docs/wireframes/) and embed them here
- Design tokens (colors, fonts, spacing in :root) to be set up during M1, once direction is decided

## 8. Milestones
_From the Trello board. Dates are 5 PM ET targets. All pushed back one week on Nov 27._
1. Walking skeleton: `/api/profile` + React component, deployed to Azure with GitHub Actions CI/CD
   - Local half (endpoint + component + loading/error states): done Nov 25
   - Deploys (App Service + Static Web App): Sun Dec 6
   - Production URL, CORS, CI/CD, verify: Wed Dec 9
2. Design doc filled in — Sat Dec 12
3. React pages (static JSON data) — Sun Dec 20 (window Dec 10–20)
4. Styling (raw CSS) — Sun Jan 3, 2027
5. API + database (stretch) — rev 2 if needed
6. Admin page (stretch) — rev 2 if needed
7. Buy domain — Wed Jan 6, 2027
8. Rev 1 launch — Thu Jan 7, 2027 (Jan 4–7 is buffer)

## 9. Open questions
- 

## 10. Decision log
- 2026-11-13: Chose all-free Azure hosting (Static Web Apps + App Service F1 + Azure SQL free offer); Docker SQL Server locally.
- 2026-11-13: Front-end-first build order; rev 1 can ship as a static site.
- 2026-11-13: Raw CSS, no UI framework.
- 2026-11-13: Bandcamp embeds for audio (store album IDs; no Bandcamp API).
- 2026-11-13: Design doc written in Markdown, kept in the repo.
- 2026-11-15: Used Visual Studio's "React and ASP.NET Core" template (one solution, client + server projects).
- 2026-11-15: TypeScript over plain JS for the front end (resume keyword; C# typing habits carry over).
- 2026-11-15: Design doc lives in `docs/` at the repo root.
- 2026-11-15: Azure CLI deferred; deploys go through VS Publish and GitHub Actions.
- 2026-11-16: Walking skeleton first: replace the template's weather sample with a minimal `/api/profile` endpoint + React component and deploy it end to end before building features. GitHub Actions CI/CD for both front end and API (supersedes VS Publish as the main API deploy path). Goal: get cloud/CI/CD experience onto the resume early.
- 2026-11-25: All API endpoints live under `/api`; Vite proxy key `^/api` forwards them in dev.
- 2026-11-25: `null` means "intentionally empty" in front-end state (matches C# nullable conventions).
- 2026-11-25: Use `required` (not `?`) in C# models for fields that must always have a value; TypeScript interfaces mirror C# nullability.
- 2026-11-25: Data fetching lives inside `useEffect` with separate loading, error, and data states.
- 2026-11-25: Profile field is `bio` (not `tagline`).
- 2026-11-25: Swagger set up for manual API testing (.NET 9+ templates no longer include it by default).
- 2026-11-25: Design tokens set up during M1 to reduce styling risk in M2.
- 2026-11-27: All milestones pushed back one week; rev 1 launch moves from Dec 31, 2026 to Jan 7, 2027.
