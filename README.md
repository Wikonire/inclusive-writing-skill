# Inclusive Writing Skill

A reusable skill for reviewing, critiquing, and drafting inclusive texts in German, English, French, and Italian.

## Disclaimer

This is a personal project. It is not an official publication of the Swiss Federal Office of Information Technology, Systems and Telecommunication (FOITT/BIT), and it is not endorsed by FOITT/BIT. The official guides cited in `skills/inclusive-writing/references/sources.md` remain authoritative for binding texts.

## What it covers

- Plain and easy language: plain language, Einfache Sprache, Leichte Sprache, FALC, and italiano facile.
- Gender-inclusive language, including `trans*` and non-binary inclusion.
- Anti-ableist language.
- Anti-racist language.
- Othering and exclusion.
- Age, class, and body.
- Accessibility.
- Text types: email, letters, web texts, articles, social posts, job ads, forms, meetings, documentation, speeches, and commits.

## Structure

```text
skills/inclusive-writing/
  SKILL.md
  LICENSE
  references/
    preferences-and-privacy.md
    othering-and-exclusion.md
    anti-racist-language.md
    anti-ableist-language.md
    gender-and-sexuality.md
    age-class-and-body.md
    accessibility.md
    german.md
    english.md
    french.md
    italian.md
    plain-and-easy-language.md
    text-types.md
    commits.md
    sources.md
  assets/
    house-style.template.md
evals/
  cases.md
CHANGELOG.md
```

## How to use

- Load `SKILL.md` as the entry point. It routes to the relevant reference.
- For a review, provide the text, the language, the text type, the audience, and any binding guide or house style.
- For a draft, provide the same context plus the desired tone and length.
- For a coaching question, name the dimension and the language.

The skill loads only the references it needs. It does not load all files for every request.

## Languages

- German, including Swiss Standard German.
- English.
- French, including Swiss federal usage.
- Italian, including Swiss Italian.

The instruction layer is English. The examples and terminology are in the target language.

## Binding rules

- The skill distinguishes binding federal guidance from general advice.
- No text may use a form that misgenders a person. This is the ethical rule and applies to every text.
- In employment, healthcare, school, and official texts, personality rights and the duty of care reinforce this rule. The relevant norms are Art. 8 EMRK, Art. 13 BV, Art. 28 ZGB, and Art. 328 OR in employment. This frame does not cover every private text, and it is not legal advice.
- For an identifiable person, self-designation comes first. For general formulations, follow the applicable official guide and use neutral wording according to the federal standards.
- Where a guide does not list a person's form, it does not require a different form. Use the person's form, name the gap, and escalate.
- Do not use a binding guide to lower the inclusive standard.
- Do not claim full compliance if a gap remains.

The canonical rule and the three layers are in `SKILL.md`, section No Misgendering.

## Sources

See `skills/inclusive-writing/references/sources.md`.

The sources include Swiss federal guidance, the Bundeskanzlei language guides, Swiss legal sources on personality rights, DIN standards, ISO 24495-1, Inclusion Europe, Unapei, ANFFAS, APA Style, and others. Terminology changes. Check the current version before relying on a source for a binding text.

## Evaluation

- `evals/cases.md` contains 26 cases across German, English, French, and Italian.
- The cases are written for manual review and can be turned into automated tests.
- The skill has not yet been run against the full case set.
- Record the model, the date, and the skill version with each result.

## Status

- Version 0.14.0.
- First complete draft.
- All referenced files exist.
- The case set is written but not yet executed against the skill.
- The changelog is in `CHANGELOG.md`.

## License

This work is licensed under CC BY 4.0. See `skills/inclusive-writing/LICENSE`.

Copyright (c) 2026 Wikonire.

## Contributing

- Add a case before changing a rule.
- Keep the instruction layer in English.
- Keep examples in the target language.
- Do not add a rule without a source or a clear observable effect.
- Use effect-based phrasing, not intent-based phrasing.
- Avoid em dashes and semicolons in prose.
- Do not commit unless the change is agreed.
