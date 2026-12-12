# ICONIC AWARDS — Light Theme Front-End ZIP

This ZIP contains editable HTML, CSS and JavaScript files for a responsive awards/voting website prototype.

## Files
- `index.html` — homepage and create-account/login modal
- `categories.html` — category browsing, nominee search/filter and voting interface
- `dashboard.html` — voter dashboard and voting history
- `styles.css` — light-theme responsive styling
- `app.js` — navigation, demo account flow, nominee rendering and demo voting
- `database-notes.txt` — what is required to make this safe for real public voting

## Run it
1. Extract the ZIP.
2. Open `index.html` in a modern browser, or upload all files to a static web host.
3. Navigate between Home, Categories and My account.
4. Create a demo account using a test email and password, then cast a vote.

No build tools or package installation are required.

## Important functional limitation
The front end is interactive, but account details and votes are stored in `localStorage` in the current browser only. This is suitable for a visual/demo prototype, not a real public election or awards vote. Users can alter browser storage and votes do not synchronize across devices. A secure live launch requires a backend API, database, server-side authentication, vote validation, admin tools and hosting configuration. See `database-notes.txt`.

## Design
Light ivory background, white surfaces, warm gold accents, dark plum text and responsive mobile navigation. The nominee portrait blocks use CSS gradients and initials as placeholders; replace them with licensed participant images when supplied.


## Media showcase
The homepage includes a talent spotlight with all three supplied photographs and a video showcase with both supplied MP4 clips. All media is bundled locally in `assets/`.

## Launch note
This remains a front-end prototype. Registration and voting are browser-local demo interactions, not secure public voting. Nominee names and vote totals are sample content. A public launch requires a secure backend/database, administrator tools, server-side vote validation, and privacy/security controls.
