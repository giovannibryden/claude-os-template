---
name: vision-setting
description: Annual planning and vision setting for an org leader. Use for "annual planning", "vision setting", "set next year's theme", "write the org vision", "plan next year", or "/vision-setting [phase]". Runs in phases (inputs, harvest and retro, grill, write) that can be resumed across sessions.
---

# Vision Setting

Help a leader of a multi-team org set next year's vision: what we learned, how the year runs, who owns what, and a theme the team will repeat. The output is a vision doc, a leader section template, and customer journey slices that each team lead fills in.

The method came from a real planning cycle that took about three weeks of elapsed time across several sessions. Expect the same. Each phase writes a working file, so any phase can be picked up in a later session.

## Before anything else

1. Read `context.md` in this skill folder (copied from `context.example.md`). It tells you the org, the fiscal calendar, the launch event, where notes live, which connectors to use, where the vision doc goes, and the confidentiality check. If it is missing, ask the user for those fields, write `context.md`, and continue.
2. Read the **inputs index** named in context. If it exists, this is a resumed run: say which phases are done and propose the next one. If not, create it from `references/inputs-index-template.md`.
3. If the user named a phase (`/vision-setting grill`), go to it. Otherwise start at the first phase that isn't done.

## Phases

| Phase | File | Output | Done when |
|---|---|---|---|
| 1. Inputs | `phases/1-inputs.md` | inputs index filled, sources read | every source is read or marked unreadable |
| 2. Harvest and retro | `phases/2-harvest-retro.md` | harvest file | themes, tensions, questions, gaps and retro scorecard written |
| 3. Grill | `phases/3-grill.md` | decision record | both question banks have an empty frontier and the user confirms |
| 4. Write | `phases/4-write.md` | vision doc, leader template, journey slices | doc written to the destination as WIP, decision record saved |

Phases 1 and 2 can run in one session. Phase 3 usually takes two sessions: operating model first, theme second. Don't start the theme until the operating model is settled, because the theme has to fit the model.

## Rules that hold in every phase

- **Facts are your job, decisions are the user's.** Never ask the user for something you can read: a doc, a meeting note, a metric, last year's vision. Put every decision to them with your recommendation.
- **Lead with a recommendation.** Every question gets a recommended answer and the two or three reasons behind it. Push back when the user's answer conflicts with their own inputs (their retro, their boss's priorities, their stated model). Say so once, plainly, then follow their call.
- **Look for mirrors.** The strongest theme material is usually where the company's or product's story matches the org's own lesson from last year. Name these when you find them.
- **No outward writes until shared understanding.** Don't write to Notion, Docs, Slack or email until the user confirms the grill is done. Then ask once before the first write, naming the target.
- **Sources stay internal.** Harvest files cite which 1:1 or meeting an idea came from. That attribution never goes into the vision doc or anything the team sees. Run the confidentiality check from context before every outward write. Any hit blocks the write.
- **Altitude.** The vision talks about teams, areas, metrics and themes. Individual people appear only as row owners.
- **Record decisions as you go.** After each grill round, append settled decisions to the decision record with the reason. Next year's run reads this file as "last year's vision".

## Files in this skill

- `phases/1-inputs.md` … `phases/4-write.md`: how to run each phase.
- `references/question-bank-operating-model.md`, `references/question-bank-theme.md`: the design trees for the grill, with default recommendations.
- `references/harvest-template.md`, `references/inputs-index-template.md`, `references/vision-doc-skeleton.md`, `references/leader-section-template.md`, `references/journey-slices-template.md`: output shapes.
- `context.example.md`: per-org settings. Copy to `context.md` and fill in.
