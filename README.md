<p align="center">
  <a href="https://counsel-pro.vercel.app">
    <img src="docs/readme/hero.webp" alt="CounselPro: the word CounselPro and the line College admission guidance for JoSAA, MHT CET and more, next to a screenshot of the home page headline Your college journey, guided at every step." width="100%">
  </a>
</p>

<h1 align="center">CounselPro</h1>

<p align="center">
  <b>College admission guidance for JoSAA, MHT CET and more.</b><br>
  <a href="https://counsel-pro.vercel.app"><b>Open CounselPro →</b></a> ·
  <a href="#run-locally">Run locally</a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#limits">Limits</a>
</p>

<p align="center">
  <img alt="Next.js 16" src="https://img.shields.io/badge/Next.js-16-bfdbfe?style=flat-square&labelColor=1d4ed8">
  <img alt="Supabase" src="https://img.shields.io/badge/mock_tests-Supabase-bfdbfe?style=flat-square&labelColor=1d4ed8">
  <img alt="Forms: Google Sheets" src="https://img.shields.io/badge/forms-Google_Sheets-bfdbfe?style=flat-square&labelColor=1d4ed8">
  <img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-8a8f98?style=flat-square">
</p>

<!-- product-summary:start -->
CounselPro is an admission counselling site for Indian students moving through JoSAA, MHT CET and other counselling rounds. It explains each process round by round, lists **1,008** engineering, medical and other colleges with branch-wise cutoffs, fees and placement data, runs mock tests, and takes counselling applications straight into a Google Sheet.
<!-- product-summary:end -->

![CounselPro: the home page with the headline Your college journey, guided at every step, and buttons to start counselling and explore colleges.](docs/readme/screenshot-main.webp)

## What it does

| Feature | What you get |
| --- | --- |
| **Counselling guides** | Round-by-round pages for JoSAA, CSAB, MHT CET, MCC All India, Maharashtra state NEET, nursing and agriculture admissions. |
| **College directory** | **1,008** colleges with branch-wise cutoffs, fees and placement data, filters by type, and a side-by-side compare. |
| **Mock tests** | Tests for JEE Main, JEE Advanced, NEET and MHT CET (PCM and PCB), daily tests, practice and revision, with a guest limit of **5** tests a day by default and optional "Ask AI" explanations. |
| **Resources** | Branches, scholarships, syllabus, an admission calendar and a document checklist. |
| **Applications** | Counselling application and contact forms that write to Google Sheets through a self-healing Apps Script. |

## Screens

<table>
  <tr>
    <td width="50%"><img src="docs/readme/screenshot-colleges.webp" alt="Find Your Right College: a directory of 1,008 colleges with search, type filters and cards for IIT Delhi, IIT Bombay and NIT Tiruchirappalli."></td>
    <td width="50%"><img src="docs/readme/screenshot-josaa.webp" alt="JoSAA Counselling, Guided Round by Round: an explainer of JoSAA with counts of IITs, NITs, IIITs and GFTIs."></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/readme/screenshot-mht-cet.webp" alt="MHT CET CAP, Navigate with Confidence: an explainer of the Centralized Admission Process with an on-this-page menu."></td>
    <td width="50%" align="center"><img src="docs/readme/screenshot-mobile.webp" width="300" alt="CounselPro on a phone: the logo, a notification bell and the home headline."></td>
  </tr>
</table>

## Run locally

Needs Node.js 20 or newer.

```bash
git clone https://github.com/dhrma-tech/CounselPro.git
cd CounselPro
npm install
npm run dev
```

Then open http://localhost:3000.

Create `.env.local` for the parts that need a backend:

```bash
SHEET_URL=your_google_apps_script_url   # application and contact forms
```

The mock tests also need Supabase (migrations in [`supabase/migrations`](supabase/migrations)):

| Variable | Purpose |
| --- | --- |
| `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Supabase project URL and publishable key |
| `SUPABASE_SERVICE_ROLE_KEY` | **Secret.** Server only. Never expose it or commit it. |
| `ADMIN_EMAILS` | Comma-separated emails allowed into `/admin` |
| `GUEST_DAILY_LIMIT` | Tests a guest can start per day (default 5) |
| `RANK_COHORT_THRESHOLD` | Attempts needed before our own students are used for percentile (default 30) |
| `ALLOW_SAMPLE_CONTENT` | `true` lets the original sample questions be published (turn off once your bank is imported) |
| `IP_HASH_SALT` | Random string used to hash IPs for guest rate limiting |
| `GEMINI_API_KEY` | **Secret.** Free key from Google AI Studio. Leave empty to keep all AI features hidden |
| `GEMINI_MODEL` | Optional. Gemini model name (default `gemini-3.5-flash-lite`) |
| `AI_DAILY_LIMIT` | "Ask AI" explanations per student per day (default 15) |

The full mock-test plan, import format and rank method are in [`docs/mock-tests`](docs/mock-tests). Tests: `npm test` (Vitest).

<details>
<summary>Google Apps Script for the forms (self-healing)</summary>

1. Create a new [Google Apps Script](https://script.google.com/) project.
2. Paste the code below. It creates a sheet per counselling type, adds any missing column headers, and appends each submission.
3. Deploy as Web App, Execute as **Me**, Access **Anyone**, and use its URL as `SHEET_URL`.

```javascript
function doPost(e) {
  var lock = LockService.getScriptLock();
  lock.tryLock(10000);

  try {
    var data = JSON.parse(e.postData.contents);
    var ss = SpreadsheetApp.getActiveSpreadsheet();
    var sheetName = (data.formType === "application") ? data.counsellingType : "Contact";
    var sheet = ss.getSheetByName(sheetName);

    if (!sheet) { sheet = ss.insertSheet(sheetName); }

    var HEADERS_APP = [
      "submittedAt", "submissionId", "counsellingType", "name", "email", "phone",
      "whatsappNumber", "city", "state", "gender", "category", "domicileState",
      "seatType", "mahSeatType", "isPwd", "isDefence", "isOMS", "isTFWS",
      "isMinority", "minorityDetails", "airRank", "categoryRank", "percentile",
      "marks", "mhtcetPercentile", "mhtcetAllStateMeritRank", "mhtcetCategoryRank",
      "preferredBranches", "instituteTypes", "quotas", "feeBudget", "specificColleges", "consent"
    ];

    var HEADERS_CONTACT = ["submittedAt", "submissionId", "name", "email", "phone", "subject", "message"];

    var masterHeaders = (data.formType === "application") ? HEADERS_APP : HEADERS_CONTACT;
    var existingHeaders = sheet.getLastColumn() > 0 ? sheet.getRange(1, 1, 1, sheet.getLastColumn()).getValues()[0] : [];

    masterHeaders.forEach(function(header) {
      if (existingHeaders.indexOf(header) === -1) {
        sheet.getRange(1, sheet.getLastColumn() + 1).setValue(header).setFontWeight("bold").setBackground("#f3f3f3");
        existingHeaders.push(header);
      }
    });

    var row = existingHeaders.map(function(header) {
      var value = data[header];
      if (value === undefined || value === null) {
        if (data.examDetails && data.examDetails[header] !== undefined) { value = data.examDetails[header]; }
      }
      if (header === "name" && !value) { value = data.candidateName || data.name; }
      if (Array.isArray(value)) return value.join(", ");
      return (value !== undefined && value !== null) ? value : "";
    });

    sheet.appendRow(row);
    return ContentService.createTextOutput(JSON.stringify({ success: true })).setMimeType(ContentService.MimeType.JSON);
  } catch (error) {
    return ContentService.createTextOutput(JSON.stringify({ success: false, error: error.message })).setMimeType(ContentService.MimeType.JSON);
  } finally { lock.releaseLock(); }
}
```

</details>

## How it works

Content pages, the college directory and counselling guides are Next.js App Router pages. Application and contact forms post to a Google Apps Script web app ([`lib/google-sheets.ts`](lib/google-sheets.ts)) that writes each submission to a sheet. The mock-test module stores questions, attempts and ranks in Supabase, rate-limits guests by hashed IP, and can add Gemini explanations when a key is set.

| Layer | Tech |
| --- | --- |
| App | Next.js 16 (App Router), React, Tailwind CSS 4, Framer Motion, Zustand |
| Forms | Google Apps Script + Google Sheets |
| Mock tests | Supabase (Postgres, Auth), KaTeX for maths, Papa Parse for question import |
| AI (optional) | Gemini, for "Ask AI" explanations |
| Tests | Vitest |

## Deploy

1. Push the code to your GitHub repository.
2. Import the project in the Vercel dashboard.
3. Add `SHEET_URL` (`https://script.google.com/macros/s/.../exec`) and the Supabase variables above.
4. Deploy, then connect a custom domain in Vercel settings and redeploy.

## Limits

- On the live site, `/tests` and `/practice` currently show "This page couldn't load" (a server error), so the mock-test module is not usable there yet.
- Forms need your own Google Apps Script URL; without `SHEET_URL`, submissions have nowhere to go.
- Leave `GEMINI_API_KEY` empty to keep every AI feature hidden.

## Credits

Built by **Dharmaraj Aparadh** ([@dhrma-tech](https://github.com/dhrma-tech)).

## License

MIT, as stated by the author. The repository does not include a LICENSE file yet.
