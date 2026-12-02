# Domain Docs

## Before exploring

Read `GLOSSARY-MAP.md` at the repository root. Follow its links to the `GLOSSARY.md` files relevant to the current case.

Each case folder contains its own `GLOSSARY.md`. Read system-wide ADRs from `docs/adr/`. Read case-specific ADRs from the case's `docs/adr/` folder when it exists.

If these files do not exist, proceed without reporting their absence. Create them only when domain terms or decisions need recording.

## File structure

```text
/
├── GLOSSARY-MAP.md
├── docs/adr/
└── cases/
    ├── GLOSSARY.md
    └── docs/adr/
```

## Vocabulary and decisions

Use the vocabulary from the relevant case glossary. Do not replace defined terms with synonyms.

If a concept is missing, record it for `/domain-modeling`. Explicitly report any conflict with an existing ADR.
