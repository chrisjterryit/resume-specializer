# Resume Specializer

Christopher Terry's resume tool. Paste a job posting, and it builds a resume for that job using **only approved lines**. It never writes new claims.

Open `index.html` in a browser. There is nothing to install.

## How it works

1. **Job**: paste the posting, plus the company, role and link.
2. **Match report**: everything the posting asks for, sorted into **Direct** (proof on file), **Related** (an honest transfer, with wording advice) and **Gap** (don't claim it). Postings are also flagged remote / not remote / unclear.
3. **Tailored resume**: approved lines, reordered so the best matches come first. The headline is the only line you can change per job.
4. **Log**: every saved version is tracked like currency.

## The log

| Field | What it holds |
|---|---|
| ID | `CT-YYYYMMDD-NN`, numbered per day |
| Status | Saved, Sent, Interview, Offer, Rejected or No response, with the date it last changed |
| Notes | who replied and what's next |
| Sent text | the exact resume text for that version, so you can copy it again |

The log lives in one browser only. Use **Export backup (JSON)** often and keep the file in Drive (05_TARGETS). **Import backup** merges a backup without duplicating IDs. **Copy log (CSV)** pastes into a spreadsheet.

## Rules built in

- Lines are copied word for word from the approved resume (Nov 2026).
- No Car-O-Liner metrics or product details.
- All Automotive TX title: Independent Automotive Technician (Self-Employed), never "Repair Technician."
- Facility Solutions Group title: Safety Manager only.
- Never list a degree. College coursework only.
