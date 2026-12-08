# Project memory

## Product intent & audience

- CyberAwareness: interactive cybercrime awareness & prevention platform (India-focused), imported from GitHub.
- Targets Indian general public: covers 12 attack types, Indian cyber laws, government portals, emergency helpline 1930.
- Preservation is paramount: no rebuilds, no deleting/renaming/replacing files, no removing content or functionality.

## Brand personality & voice

- Educational, protective, authoritative yet accessible; safety-first tone appropriate for a public-awareness resource.

## Visual design & UX direction

- Existing static-site theme: dark-navy/teal palette across all pages (`style.css`).
- Sidebar navigation menu on homepage; card-based layout linking to 12 attack topics.
- Interactive patterns already in use: live search on homepage, per-attack scenario choice interactions, quizzes.

## Decisions, constraints & rationale

- Pure static site (plain HTML/CSS/JS, no build tools, no dependencies, no database); launches by opening `index.html` or any static server (deployed on Render).
- Key files: `index.html` (homepage), `attack.html` (dynamic Learning Centre, `?type=...`), `attack-details.js` (all 12 topic contents, scenarios, challenges, quizzes), `script.js` (homepage logic, quiz), `style.css`, `attack-backup.html` (backup, untouched), `sitemap.xml`, `robots.txt`.
- All 12 topics intact: Phishing, Smishing, Vishing, UPI Fraud, Identity Theft, Ransomware, Malware, Cyberbullying, Fake Profiles, DDoS, SIM Swapping, Deepfakes.
- Attack cards initially point to nonexistent `attacks/` folder but `script.js` rewires them to working `attack.html?type=...` pages — all 12 links work; do not "fix" without approval.
- `npm install` terminal error is harmless (no `package.json` by design). Missing `favicon.ico` causes a cosmetic 404.
- User requires analysis approval before any redesign or changes.

## Open questions & assumptions

- **Safety Checklist with progress tracking**: not found in current code — confirm it should be added as a new feature.
- **Phishing Simulator**: no standalone simulator page exists; per-attack interactive scenarios are the closest existing feature — confirm whether to build the simulator as an addition.
- No persistence layer exists (static site), so quiz scores/progress can't currently be saved between visits; localStorage would be the natural approach if persistence is wanted.
- Awaiting user approval of the analysis before any modifications.