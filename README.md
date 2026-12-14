# PROOFDECK v1.0 — Local prototype

## Run it
1. Extract this folder.
2. Open the folder in VS Code.
3. Open `index.html` in a browser, or use the VS Code Live Server extension.
4. No npm install, build step, API key, or backend is required.

## Included
- Dashboard and project statistics
- Challenge library with search and category filtering
- Create, edit, and delete project records
- Optional evidence image upload (2 MB limit)
- Optional evidence URL
- Profile details and portfolio summary copy
- Browser LocalStorage persistence

## Important prototype limitations
- Data is stored in the current browser on the current device. It is not a hosted multi-user database.
- Uploaded images are stored as browser data URLs in LocalStorage. Keep images small; clearing browser storage removes the saved data.
- Portfolio is an in-app preview, not yet a public shareable URL.
- Challenge briefs are sample content and are not AI-generated.
- No authentication, cloud sync, or server-side validation is included in this first milestone.

## Suggested test
1. Open Challenges and start a challenge.
2. Complete the project form and save.
3. Confirm the project appears on Dashboard, My Projects, and Portfolio.
4. Refresh the browser and confirm it remains.
5. Edit the project, then delete it.
6. Test a small image upload and the search/filter controls.


## Version 1.1 additions
- Dedicated project case-study detail screen
- Tools and technologies field
- Evidence image and external-link presentation
- Project detail navigation from project cards
- Existing LocalStorage records are preserved; older projects show tools as undocumented until edited


## v1.2 visual identity
The interface now uses a near-black base, cyan primary accent, restrained magenta secondary accent, and high-contrast white typography. Existing project data remains in the browser's LocalStorage because this update changes styling only.


## v1.3 — Public portfolio export
- Added an Export public portfolio action on the Portfolio page.
- Generates a self-contained HTML portfolio file from the current browser workspace, including embedded uploaded image evidence and validated external project links.
- The exported file can be previewed locally or deployed as a static site (for example, GitHub Pages). A public URL requires publishing/hosting the exported HTML; this local-only app does not create a hosted URL by itself.
