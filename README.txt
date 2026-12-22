PLANNER OID — LOCAL WEB APP

Files:
- index.html: complete app (no external libraries)
- manifest.json: installable web-app metadata
- sw.js: offline cache
- icon.svg: app icon

IMPORTANT:
The app itself is local-first and stores projects in this browser's localStorage.
For the full Add to Home Screen + offline PWA experience, browsers require a secure
origin (HTTPS) or localhost. You do NOT need a paid server. You can use free static
hosting such as GitHub Pages, or open index.html directly for basic local testing.
Opening the file directly does not enable service-worker installation/offline caching.

Current prototype:
- Create and save multiple projects locally
- Add box, slope, cylinder and sphere primitives
- Edit dimensions, rotations and position
- Isometric, top, front, side and four-view projection sheet
- Solid/dashed edge classification
- Export/import project JSON backups

Not implemented yet:
- True robust hidden-line removal for curved surfaces and complex intersections
- Boolean subtraction
- Dotted intersection curves
These require a more advanced mesh/CSG geometry engine and are planned next.
