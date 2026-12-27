# SkillVerse OS — Smart Learning Management System

A responsive, browser-based prototype that helps learners follow a structured computer-science learning path, practise concepts, and track progress.

## Problem / creative goal
Learners often have scattered resources and no simple way to see what to study next or whether they are making progress. SkillVerse OS brings a beginner-friendly roadmap, short knowledge checks, and a progress snapshot into one workspace.

## Core demo walkthrough
1. Open `index.html` in a browser.
2. On **Overview**, review the learning snapshot and recommended learning areas.
3. Open **Learning roadmap** and mark a topic complete. Return to Overview to see progress update.
4. Open **Quick practice**, answer the five questions, and view your score.
5. Open **Resources** to access the linked learning references.

## What was built and tested
- Responsive dashboard with Overview, Learning roadmap, Quick practice, and Resources sections.
- Six-step computer-science learning roadmap with completion toggles.
- Five-question interactive programming quiz with feedback and score.
- Progress and best quiz score saved in browser `localStorage`.
- Tested by checking navigation, roadmap completion, progress calculations, quiz answer feedback, final score, refresh persistence, and narrow-screen layout.

## Run locally
No installation or backend is required for this demo.
- Download/extract the project folder.
- Double-click `index.html`, or use VS Code Live Server.

## Publish with GitHub Pages
1. Upload **all files and folders inside this project folder** to the root of your GitHub repository (not just the ZIP or README).
2. Ensure `index.html` is in the repository root.
3. Open repository **Settings → Pages**.
4. Under Build and deployment, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
5. Wait for the Pages deployment and open the URL shown on the Pages settings screen.

## Tools and asset credits
- HTML5, CSS3 and vanilla JavaScript.
- Google Fonts: DM Sans and Manrope (loaded from Google Fonts; system fonts are used if unavailable).
- External learning references: MDN Web Docs, freeCodeCamp and Harvard CS50. These are linked resources, not embedded course content.
- No third-party images or copied templates are used.

## Team contributions
For a solo submission: **Loveleen — concept, UI design, frontend development, interaction logic, testing and documentation.**
If this is a team submission, replace this line with each member's actual contribution.

## Limitations / next steps
This is a frontend prototype. Progress is stored only in the current browser and is not synced between devices. A production release could add secure accounts, a database, instructor/admin tools, and personalized recommendations.
