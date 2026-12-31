# Fieldnote — HSE opportunity workspace

A free, static job-search workspace for GitHub Pages. It provides reputable source shortcuts, local role scoring, AI prompt preparation, and an opportunity tracker.

## What it does

- Opens public job sources for Canada, UAE, Australia, USA, Luxembourg, and Finland.
- Scores a pasted posting locally using scoring v2: title and duty fit (40), qualification fit (20), sector fit (15), experience fit (10), and source/freshness evidence (15).
- Matches candidate terms with basic spelling and HSE/ EHS / adviser aliases; each field is scored independently so qualifications do not get blended with duties. The result displays matched terms so the user can review the evidence.
- Flags sponsorship as stated, unclear, or unavailable; sponsorship is shown separately from the score.
- Builds a review prompt that the candidate can copy to an AI chat they choose.
- Builds an application-preparation prompt for a tailored CV summary, cover letter, requirement gaps, and questions that need the candidate's answer. It never instructs an AI chat to submit or contact an employer.
- Saves reviewed posting text and the candidate facts used for that review in the current browser, so the application-preparation prompt can be copied later from the tracker without pasting the posting again. Stages can also be changed directly on each tracked role.
- Exports a JSON backup and can clear local entries.
- Works without an API key or paid service.

Scoring is an aid for prioritizing research, not a hiring prediction. The match score is not proof that an employer will sponsor a work permit. A high score cannot override a posting that requires existing work rights. Older tracker entries retain their original saved scores; new role reviews use scoring v2.

## What it does not do

This static site does not connect to Gmail, Indeed accounts, FoundRole, or an AI model. It cannot run scheduled searches, upload a CV, log in to employer portals, submit applications, monitor email, or sync data. A candidate must review generated materials and answer application questions. Copying a prompt and pasting it into ChatGPT, Claude, or Gemini sends the included text to that provider. Never treat a search-board result as proof of sponsorship; verify with the employer.

Konda Hunter is hosted on public GitHub Pages. Never put candidate details, CVs, account credentials, API keys, application answers, or email contents in the repository. For background searches, email monitoring, and form submission, the project needs a private service or local helper with secure credential storage and a candidate approval step. GitHub Pages alone cannot provide those capabilities safely.

## Privacy

The published source contains no candidate CV, personal profile, email access, or saved applications. Candidate keywords and job records entered in the page are stored only in the browser profile that created them. They do not sync across devices. Avoid entering unnecessary sensitive data on shared devices. Clear local data removes saved roles and candidate keywords from that browser.

## Publish with GitHub Pages

1. Create a GitHub repository. Keep this site folder’s contents at the repository root.
2. In the repository, open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select the default branch and **/(root)**, then save.
4. When GitHub Pages finishes building, open the URL shown in that Pages panel.

GitHub Pages on GitHub Free requires a public repository, and the published site is visible to anyone with its URL.

## Local preview

Open `index.html` in a current browser. No installation is required.

