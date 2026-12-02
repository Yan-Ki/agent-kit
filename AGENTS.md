# Agent Kit

This repository stores shared agent tools and materials for individual cases.

## Structure

- The shared area contains skills, agent rules, and the domain glossary map.
- Each `cases/<case>/` folder contains one case's materials, including its `GLOSSARY.md` and `docs/adr/`.
- `.agents/skills/`: local skills. Apply a skill when the task matches its description.
- `docs/agents/`: rules for the issue tracker, triage labels, and domain docs. Read the relevant file before the related work.
- `cases/process-panel/`: materials for the Process Panel case.
- `GLOSSARY-MAP.md`: the case glossary map. Before case work, follow its link to the case glossary.

## Agent skills

### Issue tracker

Issues are tracked in GitHub Issues for `Yan-Ki/agent-kit`. See `docs/agents/issue-tracker.md`.

### Triage labels

The tracker uses the five default triage labels. See `docs/agents/triage-labels.md`.

### Domain docs

The layout is multi-context. `GLOSSARY-MAP.md` points to glossaries inside case folders. See `docs/agents/domain.md`.
