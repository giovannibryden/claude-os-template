# Vision Setting Skill

A Claude Code skill for annual planning in a multi-team org. It reads the company strategy, the product roadmap, last year's vision and your leads' 1:1s, then grills you round by round until the operating model and the theme are decided, and writes the vision doc, the leader section template and the customer journey slices.

## What's in the box

```
vision-setting/
  SKILL.md                         entry point: phases, resume, rules
  context.example.md               your org's settings (copy to context.md)
  phases/
    1-inputs.md                    read and index every source
    2-harvest-retro.md             leads' themes, tensions, gaps; last year scored
    3-grill.md                     round-based decision method
    4-write.md                     vision doc, template, slices; confidentiality check
  references/
    question-bank-operating-model.md
    question-bank-theme.md
    harvest-template.md
    inputs-index-template.md
    vision-doc-skeleton.md
    leader-section-template.md
    journey-slices-template.md
```

## Install

1. Copy the folder into your skills directory (user-level or project-level):
   ```
   cp -r vision-setting ~/.claude/skills/vision-setting
   ```
2. Create your context:
   ```
   cd ~/.claude/skills/vision-setting
   cp context.example.md context.md
   ```
   Fill in the org, the fiscal calendar, links to the inputs, where your notes live, and where the vision doc goes. If you skip this, the skill asks for the fields on first run.

## Use

```
/vision-setting                 start, or resume at the next unfinished phase
/vision-setting inputs          phase 1
/vision-setting harvest         phase 2
/vision-setting grill           phase 3 (operating model, then theme)
/vision-setting theme           phase 3, theme bank only
/vision-setting write           phase 4
```

Or say "help me plan next year" or "let's set next year's theme".

Plan for about three weeks of elapsed time and four or five sessions. The grill is the core: each round asks every question that's ready, each with a recommended answer, and you answer by number ("yes to all, 3 is A and C").

## Adapting it

- **Question banks.** The defaults reflect one real cycle: company KRs as pillars, areas over projects, one owner per row, scoring on metric movement plus discipline, a motto before the mission. Change the defaults if your org works differently. Keep the round structure.
- **Journey slices.** The example stages run from first contact to renewal for a customer-facing technical org. Replace them with your own lifecycle.
- **Theme tests.** The list at the bottom of `question-bank-theme.md` is the quality bar. Add your own.

## Privacy

The harvest and the decision record cite which 1:1 or meeting an idea came from. Keep them in a private location. The skill never puts that attribution in the vision doc, and it runs your confidentiality check before any outward write. `context.md` is gitignored.
