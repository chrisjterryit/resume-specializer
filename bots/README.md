# The job team

One goal: a **remote** job, as soon as possible. Four bots, one loop.

```
        SCOUT (Grok)
   finds remote postings
            │ posting text + link
            ▼
   FORGE (Resume Specializer + Claude)
   match report → tailored resume → headline / cover note
            │ draft
            ▼
   CHECK (NotebookLM)
   every claim traced to your approved resume
            │ passed
            ▼
   YOU apply → Save version in the tool (gets an ID: CT-YYYYMMDD-NN)
            │
            ▼
   LEDGER (Claude, weekly)
   reads the log CSV → follow-ups + "Scout update"
            │
            └──────► paste the Scout update into Grok
```

## Files

| File | Bot | Where it goes |
|---|---|---|
| `0-full-briefing.md` | All | Paste first into any bot that needs the whole picture |
| `1-scout-grok.md` | SCOUT | Grok: a Project's instructions (or the start of a chat) |
| `2-forge-claude.md` | FORGE | Claude: a Project's instructions |
| `3-check-notebooklm.md` | CHECK | NotebookLM: Configure chat → Custom |
| `4-ledger-weekly.md` | LEDGER | Claude: paste once a week with your log CSV |

## Daily routine (about 30 minutes)

1. Ask SCOUT: **"Run today's scout."**
2. Pick the best 1–3 postings it returns.
3. For each one: paste the posting into the **Resume Specializer** tab 1 → Check → read the report.
4. If the match is 60% or more and there's no red flag, ask FORGE for a headline and cover note.
5. Paste the resume and cover note into CHECK. Fix anything it marks **Unsupported**.
6. Apply. Then **Save this version** in the tool and set the status to **Sent**.

**Weekly (Sunday):** Copy log (CSV) → paste it into LEDGER → follow its follow-up list → paste its **Scout update** into Grok.

## Truth rules (every bot follows these)

- Use only what's on the approved resume (Nov 2026). No new claims.
- Facility Solutions Group: **Safety Manager** only.
- All Automotive TX: **Independent Automotive Technician (Self-Employed)**.
- No Car-O-Liner metrics, product names or manual details.
- OSHA 500 is **former** (2003–2016), not current.
- IT and AI are **training-level** (Specialisterne, IBM SkillsBuild): say "trained in," not "experienced in."
- College **coursework** only. Never list a degree.
