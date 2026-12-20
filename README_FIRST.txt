OPTI-WORK SOLUTIONS ATTENDANCE - GITHUB PAGES FILES

UPLOAD THESE WEBSITE FILES TO THE ROOT OF YOUR GITHUB PAGES REPOSITORY:
- index.html
- script.js
- style.css
- manifest.json
- service-worker.js
- logo.png

The script.js file is already configured with the latest Apps Script /exec URL
provided in this conversation. Do not replace it unless you create another
Apps Script Web App deployment.

GOOGLE APPS SCRIPT BACKEND
- Keep code.gs inside the Google Apps Script project, not in this public
  GitHub Pages repository. It contains backend configuration and an admin PIN.
- In Apps Script, deploy as Web app, Execute as: Me, Who has access: Anyone.
- After changing code.gs, deploy a new version and use its /exec URL in script.js.
- The Spreadsheet ID in code.gs should point to the existing attendance sheet.

IMPORTANT
- This package does not include code.gs intentionally, to avoid publishing
  backend credentials/admin settings in a public repository.
- If the site still reports a network/CORS error after deployment, the issue is
  in the browser-to-Apps-Script connection or deployment settings; changing the
  spreadsheet ID alone will not fix it.
- Do not create a new spreadsheet; preserve the existing attendance records.
