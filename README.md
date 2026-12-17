# Auditor PAD V17.00 — Web Edition

A browser-based port of Auditor PAD V16.42 (WinForms). The static app is prepared for GitHub Pages; no Node build, Windows installer, backend, API key, CDN, or database is required. The original 15 Word templates and firm configuration are supplied separately in `Auditor_PAD_Private_Template_Pack.zip`.

## Deploy using GitHub Pages

1. Extract `Auditor_PAD_V17_00_GitHub_Pages.zip` on your computer.
2. Create a GitHub repository (suggested name: `auditor-pad`). Start private while reviewing the source. For ordinary free GitHub Pages you will need a public repository; check your plan and organizational policy before publishing.
3. Upload the extracted **web files**, including `index.html`, `style.css`, `catalog.js`, `app.js`, `.nojekyll`, `vendor/`, `README.md` and `.gitignore` to the root of the `main` branch. Do not upload the ZIP as a single file, nor the private template pack, profiles or generated documents.
4. Open repository **Settings → Pages → Build and deployment → Source: Deploy from a branch → Branch: main → /(root) → Save**.
5. Open the URL displayed by GitHub Pages after deployment. The expected pattern is `https://YOUR-USERNAME.github.io/auditor-pad/` (not an existing or verified live URL).
6. Click **Load template pack**, and select the separately supplied private ZIP from your own computer. This reads the file into browser memory without uploading it. Enter client details or load a local XML profile, select documents, and generate.

Official setup guide: https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site

### Local testing

Open `index.html` in a modern Chrome/Edge browser, or serve this folder with `python -m http.server 8000` and open `http://localhost:8000/`. Select the private template ZIP. No compilation is required. The application is self-contained after assets load.

## Features

- Tabs in the order Our Compliance → Party PAD → Bank Balance Confirmation.
- Shared client name/address/position, financial year, fee and partner designation. Financial year started is above ended and defaults to one year before end plus one day; editable manually. Party balance as-of follows year end. Changing client/year with cash or bank details requires confirmation and clears Party data on acceptance.
- Eight Our Compliance documents, five Party PAD documents, two bank confirmation variants (15 original templates total). Party defaults 02/10/11/12/13/15 checked, 16 unchecked. Standalone bank tab remains independent except client name.
- Shared multiple-account table, 57-bank search popup, change name, remove account, currency dropdown, foreign amount, automatic comma formatting and amount in words. Confirmations are produced per account. Management and declaration rows expand dynamically.
- Original template package content retained, editable DOCX generated locally by ZIP/XML transformation; selected groups downloaded as ZIP, standalone bank confirmation as DOCX. Explicit profile export/import as V16.42-style XML; older profile compatibility beyond this schema is not guaranteed.
- Responsive desktop/mobile layout. Auditor selection and session roster management. Custom auditor additions are carried in exported profiles; deletions are session-only. No automatic cloud backup, history or shared database.

## Data handling and security

GitHub Pages serves static files and is normally public, even with some private-repository plans. It is not a login-protected audit portal. The web repository intentionally excludes the firm templates, signatory/contact configuration, client profiles and financial data. Keep the separately supplied private template ZIP and exported XML/DOCX/ZIP files off GitHub. The pack is not encrypted. Load it again after refreshing the page. Data is kept in memory until page refresh/close; explicitly export profiles first. No analytics, third-party scripts, cloud storage, or external data requests are implemented; CSP restricts network connections. Hosting/access logs may still exist. Only use a trusted deployment and firm-approved, secured computers. For confidential production or multiple users, use an authenticated internal/private hosting platform with security review, not a public Pages deployment. A site password implemented in client-side JavaScript would not provide real access control.

## Source layout

- `index.html` — page shell and tabs
- `style.css` — responsive layout
- `catalog.js` — document labels and bank list derived from V16.42
- `app.js` — local state, validation, profiles, UI and DOCX generation
- `vendor/jszip.min.js` — vendored JSZip; license in `vendor/JSZip-LICENSE.md`

## Validation and limitations

JavaScript syntax and Chromium DOM integration were tested using locally injected assets (navigation to local/public URLs was blocked in the test environment). Test data produced 8 compliance files, 9 Party files from 2 bank accounts with both confirmation variants, and a standalone confirmation. All generated Word XML parsed without unresolved placeholders; two-account row expansion, comma formatting, XML profile export/import and mobile page width were verified. Actual GitHub deployment, Microsoft Word page rendering, real mobile devices, and Windows profile roundtrip have not been tested. This is a first web port, not a verified production replacement.
