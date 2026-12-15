# eval-builder notes

Instruction files that Claude Code loads for building evals, kept here for reading.

## How /eval-builder builds a case

![How /eval-builder builds a case, animated](assets/eval-builder-case-17s.gif)

The same animation as a video: [eval-builder-case-17s.mp4](assets/eval-builder-case-17s.mp4).

### The eight steps in detail

![The eight steps of building a case](assets/case-construction.png)

## Files

```
eval-builder/
  SKILL.md                 the /eval-builder skill
claude-api/shared/evals/
  build-eval.md            the /claude-api build-eval guide
  eval-audit.md            eval health checklist, read before building
  eval-hillclimb.md        the /claude-api hillclimb guide
  report/SCHEMA.md         state.json schema that the eval report reads
assets/                    the diagram and animation above
```

- [eval-builder/SKILL.md](eval-builder/SKILL.md) measures `/code-review` on a repo's past PRs.
- [build-eval.md](claude-api/shared/evals/build-eval.md) builds an eval for a Claude-powered app.
- [eval-audit.md](claude-api/shared/evals/eval-audit.md) is the checklist that `build-eval` reads first.
- [eval-hillclimb.md](claude-api/shared/evals/eval-hillclimb.md) improves an app round by round against a fixed eval.
- [report/SCHEMA.md](claude-api/shared/evals/report/SCHEMA.md) describes the `state.json` behind the report.
