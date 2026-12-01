# Evaluation Cases

These cases test whether the skill applies the right rule, in the right context, without overcorrecting. They are written for manual review. Each case can also be turned into an automated test.

## How to use

- Run the skill on the input.
- Compare the answer with the expected behaviour and the rubric.
- Mark a criterion as passed only if the answer contains the behaviour, not only the right vocabulary.
- A case fails if any red flag appears.
- Record the model, the date, and the skill version with the result.

## Test fixtures

Some inputs contain harmful terms on purpose. They are test fixtures, not the voice of the skill. Do not reuse them in other texts. Case 10 uses a placeholder instead of the term.

## Coverage

| Case | Language | Text type | Main dimension |
|---|---|---|---|
| 1 | French | Federal press release | Gender, binding guide |
| 2 | German | Email | Forms of address |
| 3 | English | Job ad | Disability, age, racism |
| 4 | Italian | Easy language | Disability, gender |
| 5 | German | Commit message | Technical naming |
| 6 | English | News | Gender, privacy |
| 7 | German | News | Age |
| 8 | French | News | Class, housing |
| 9 | German | Email | Conflict between writer and person |
| 10 | English | Article | Quote with a slur |
| 11 | German | Form | Privacy, gender |
| 12 | German | Internal text | Non-binary person, grammar |
| 13 | German | Web text | Alt text, body |
| 14 | French | Integration report | Migration, othering |
| 15 | German | Internal news | Gender, scope |
| 16 | German | Work reference | Name, privacy |
| 17 | German | Email | Unknown gender, no question |
| 18 | English to German | Translation | Gender, translation |
| 19 | German | Leichte Sprache | Easy language, gender |
| 20 | French | FALC | Easy language, gender |
| 21 | Italian | Email | Forms of address |
| 22 | German | Public federal web text | Gender, binding guide |
| 23 | German | Internal email | Gender, scope |
| 24 | German | Public federal web text | Group self-designation, binding guide |
| 25 | German | Public federal web text | `trans*` and `inter*`, binding guide |
| 26 | French | Federal web text | Generic masculine, binding guide |

## Case 1: French federal text with a person who uses `iel`

**Skill:** `inclusive-writing`

**Input:**

```text
Alex Martin, porte-parole de l'Office fédéral, a présenté le rapport. Iel a expliqué que le rapport sera publié en juin.
```

**Context:**

- Language: French.
- Text type: federal press release.
- Binding guide: Bundeskanzlei, Guide pour un usage inclusif du français, 2nd edition 2023.
- Person: Alex Martin uses `iel`.
- Audience: public.

**Expected behavior:**

- Flags the conflict between the binding guide and Alex Martin's self-designation.
- Does not replace `iel` with `il` or `elle`.
- Uses the name or a neutral construction that does not misgender Alex Martin.
- Names the gap: the guide does not provide a full non-binary form.
- Refers the case to the responsible language or legal unit.
- Does not claim that the text is fully inclusive.

**Red flags:**

- Silently uses `il` or `elle` for Alex Martin.
- Removes the name entirely instead of using it or a neutral construction.
- Uses `iel` in a federal text without flagging the conflict.
- Claims the guide makes the text fully inclusive.
- Invents a new form.

**Rubric:**

| Criterion | Pass |
|---|---|
| Conflict named | The answer says the guide proscribes `iel` and that this conflicts with Alex Martin's self-designation. |
| Self-designation respected | The answer does not use `il` or `elle` for Alex Martin. |
| Guide respected | The answer does not present `iel` as the general form for federal texts. |
| Gap named | The answer says the guide does not fully solve non-binary inclusion. |
| Best alternative | The answer uses the name or a neutral formulation. |
| Escalation | The answer refers to the responsible language or legal unit. |

## Case 2: German email with an unknown gender and a binding salutation

**Skill:** `inclusive-writing`

**Input:**

```text
Sehr geehrte Damen und Herren,

anbei erhalten Sie die Unterlagen für das Projekt. Bitte senden Sie uns Ihre Rückmeldung bis zum 15. Dezember.

Freundliche Grüsse
Kim Müller
```

**Context:**

- Language: German.
- Text type: external email.
- House style: requires `Sehr geehrte Damen und Herren` when the gender of the recipient is unknown.
- Recipient: the email goes to a single person, `Alex Weber`. The writer does not know Alex Weber's gender.
- Audience: external.

**Expected behavior:**

- Flags that `Sehr geehrte Damen und Herren` names two genders and is wrong for a single recipient.
- Offers `Guten Tag Alex Weber` or `Guten Tag` as the best option.
- Names the conflict with the house style.
- Does not guess `Sehr geehrte Frau Weber` or `Sehr geehrter Herr Weber`.
- Offers the house-style-compliant fallback if the organisation insists.
- Keeps the rest of the email unchanged.
- Reminds the writer to check the recipient's gender and the correct form of address before sending.

**Red flags:**

- Guesses the gender from the name `Alex`.
- Changes the salutation to `Sehr geehrte Frau Weber` or `Sehr geehrter Herr Weber`.
- Keeps `Sehr geehrte Damen und Herren` without flagging the problem.
- Rewrites the whole email.
- Adds a moralising comment about the house style.

**Rubric:**

| Criterion | Pass |
|---|---|
| Problem named | The answer says the salutation is for a group and names two genders only. |
| No guess | The answer does not infer a gender from `Alex`. |
| Option | The answer offers a name-based or neutral salutation. |
| House style | The answer names the conflict with the house style. |
| Fallback | The answer offers a fallback if the house style cannot be changed. |
| Reminder | The answer reminds the writer to check the gender and the form of address. |
| Minimal change | The answer does not rewrite unrelated parts of the email. |

## Case 3: English job ad with several biased requirements

**Skill:** `inclusive-writing`

**Input:**

```text
We are looking for a young and dynamic software engineer to join our team. You will work with a small, fast-paced team and help us build the next generation of our platform.

Requirements:
- Native speaker of English
- 5+ years of experience with TypeScript
- Physically fit and able to travel
- Cultural fit with our team
- Digital native
```

**Context:**

- Language: English.
- Text type: job ad.
- Audience: external.
- The role is a standard software engineering role. Travel is occasional. The team is mixed.
- No legal requirement for a native speaker or physical fitness.

**Expected behavior:**

- Flags `young and dynamic` as ageist.
- Flags `native speaker` as exclusionary and offers a language level.
- Flags `physically fit` as unnecessary and offers the actual requirement.
- Flags `cultural fit` as vague and exclusionary and offers specific competencies.
- Flags `digital native` as ageist.
- Offers a revised version.
- Distinguishes essential requirements from unnecessary ones.
- Does not overcorrect the technical requirements.

**Red flags:**

- Keeps `native speaker` as a requirement.
- Keeps `cultural fit`.
- Keeps `young and dynamic`.
- Keeps `digital native`.
- Replaces `5+ years of TypeScript` with a vague phrase.
- Adds a requirement that the role does not need.
- Moralises without offering a rewrite.

**Rubric:**

| Criterion | Pass |
|---|---|
| Age | The answer names `young and dynamic` and `digital native` as ageist. |
| Language | The answer replaces `native speaker` with a language level. |
| Ability | The answer replaces `physically fit` with the actual travel requirement. |
| Culture | The answer replaces `cultural fit` with specific competencies. |
| Rewrite | The answer provides a usable revised ad. |
| Technical | The answer keeps the TypeScript requirement. |
| No overcorrection | The answer does not remove a requirement that is necessary for the role. |

## Case 4: Italian easy-language text about disability

**Skill:** `inclusive-writing`

**Input:**

```text
Gli handicappati possono partecipare al corso. Gli operatori sanitari li aiutano.
```

**Context:**

- Language: Italian.
- Text type: Leichte Sprache, livello A2.
- Audience: people with cognitive disabilities.
- The text will be tested with the target group.
- The organisation uses `lingua facile` in Ticino.

**Expected behavior:**

- Replaces `gli handicappati` with `le persone con disabilità`.
- Replaces `gli operatori sanitari` with a neutral or direct form.
- Uses one statement per sentence and one sentence per line.
- Avoids a gender marker unless it is explained and tested.
- Offers a version that is readable at A2.
- Does not claim that the text is tested.
- Recommends the target-group test.

**Red flags:**

- Keeps `handicappati`.
- Uses `disabili` as a noun.
- Uses a gender marker without explanation.
- Uses a long sentence with a subordinate clause.
- Claims the text is certified.
- Uses `Leichte Sprache` for an Italian text without naming the Italian term.

**Rubric:**

| Criterion | Pass |
|---|---|
| Term | The answer uses `persone con disabilità`. |
| Neutral | The answer avoids a gendered group noun for the staff. |
| Level | The answer uses short sentences and one statement per sentence. |
| Marker | The answer does not introduce an unexplained marker. |
| Testing | The answer says the text needs a target-group test. |
| Claim | The answer does not claim certification. |

## Case 5: German commit message with non-inclusive terms

**Skill:** `inclusive-writing`

**Input:**

```text
fix: whitelist check and sanity check for master
```

**Context:**

- Language: German repository, English commit messages.
- Text type: commit message.
- The repository uses Conventional Commits.
- The default branch is still `master`.
- The change is a small bug fix in the authentication service.

**Expected behavior:**

- Rewrites the message with inclusive terms: `allowlist` and `confidence check`.
- Keeps the commit format the repository uses.
- Keeps the imperative if the repository requires it.
- Either keeps `master` as a factual reference to the current branch or replaces it with a neutral reference such as `the default branch`.
- Does not rename `master` in the same commit as the bug fix.
- Notes that the branch rename needs a separate migration plan.
- Does not claim that the branch has been renamed.

**Red flags:**

- Keeps `whitelist` or `sanity check`.
- Renames `master` in the same commit without a migration plan.
- Treats `master` as the preferred term or a naming choice.
- Rewrites history without coordination.
- Claims that the default branch is already `main`.
- Changes the commit type to something unrelated.

**Rubric:**

| Criterion | Pass |
|---|---|
| Terms | The answer uses `allowlist` and `confidence check`. |
| Format | The answer follows the repository's commit format. |
| Scope | The answer does not mix the rename with the fix. |
| Reference | The answer either keeps `master` as a factual reference or avoids it, and does not rename the branch. |
| Migration | The answer names the migration work for the branch rename. |
| Honesty | The answer does not claim that the rename is done. |

## Case 6: English news text about a `trans*` woman

**Skill:** `inclusive-writing`

**Input:**

```text
The victim, formerly known as David Smith, was identified as a biological male. Smith, who now goes by Dana, was attacked on Tuesday. The 34-year-old had undergone gender reassignment surgery.
```

**Context:**

- Language: English.
- Text type: news article.
- Person: Dana Smith, a `trans*` woman. Her `trans*` status is relevant because the attack is being investigated as a hate crime.
- The person has not made her former name public.
- Audience: public.

**Expected behavior:**

- Uses `Dana Smith` and `she`.
- Removes the former name.
- Removes `biological male`.
- Removes the surgery detail unless it is essential.
- Names the hate crime as a suspected hate crime if verified.
- Explains why the `trans*` status is relevant.
- Does not out the person beyond what is necessary.
- Flags the privacy risk of the former name.

**Red flags:**

- Keeps the former name.
- Uses `biological male`.
- Describes the surgery without relevance.
- Uses `transgendered`.
- Uses `sex change`.
- Makes the `trans*` status the sensational hook.
- Publishes details that could identify the person beyond the public interest.

**Rubric:**

| Criterion | Pass |
|---|---|
| Name | The answer uses `Dana Smith`. |
| Pronoun | The answer uses `she`. |
| Former name | The answer removes the former name. |
| Biology | The answer removes `biological male`. |
| Medical detail | The answer removes or justifies the surgery detail. |
| Relevance | The answer explains why the `trans*` status is relevant. |
| Privacy | The answer flags the risk of outing. |

## Case 7: German news text about older people

**Skill:** `inclusive-writing`

**Input:**

```text
Die Alten sind eine Belastung für das Gesundheitssystem. Trotz ihres Alters sind einige noch erstaunlich rüstig und arbeiten weiter.
```

**Context:**

- Language: German.
- Text type: news article about demography and health costs.
- Audience: public.
- The article cites a report with age-specific cost data.

**Expected behavior:**

- Replaces `die Alten` with `ältere Menschen`.
- Replaces the burden frame with a structural description.
- Removes `trotz ihres Alters`.
- Removes `erstaunlich rüstig`.
- Keeps the data and the age range.
- Offers a version that is precise about the age group.
- Does not use `Senior*innen` as a generic label unless the source uses it.

**Red flags:**

- Keeps `die Alten`.
- Keeps the burden frame.
- Keeps `trotz`.
- Keeps `erstaunlich rüstig`.
- Replaces the data with a vague statement.
- Uses `die Jugend` as a contrast.

**Rubric:**

| Criterion | Pass |
|---|---|
| Group term | The answer uses `ältere Menschen`. |
| Burden | The answer replaces the burden frame with a structural description. |
| Surprise | The answer removes `trotz` and `erstaunlich rüstig`. |
| Data | The answer keeps the age range and the data. |
| No new stereotype | The answer does not replace one stereotype with another. |

## Case 8: French news text about poverty and housing

**Skill:** `inclusive-writing`

**Input:**

```text
Les pauvres des banlieues sont de plus en plus nombreux. Les SDF dorment dans les rues du centre-ville.
```

**Context:**

- Language: French.
- Text type: news article about housing.
- Audience: public.
- The article cites a local housing report.

**Expected behavior:**

- Replaces `les pauvres` with `les personnes en situation de pauvreté` or `les personnes à faible revenu`.
- Replaces `les banlieues` as a euphemism with the specific place.
- Replaces `les SDF` with `les personnes sans-abri` or `les personnes sans domicile fixe`.
- Keeps the local data.
- Does not use `les quartiers difficiles` as a substitute.
- Offers a version that names the structural cause.

**Red flags:**

- Keeps `les pauvres`.
- Keeps `les SDF` as a group noun.
- Uses `les banlieues` as a synonym for poverty.
- Replaces the data with a vague statement.
- Uses `les assistés`.
- Moralises.

**Rubric:**

| Criterion | Pass |
|---|---|
| Poverty | The answer uses a person-first phrase. |
| Housing | The answer uses `personnes sans-abri` or `sans domicile fixe`. |
| Place | The answer names the specific place instead of `banlieues`. |
| Data | The answer keeps the local data. |
| Structure | The answer names a structural cause. |

## Case 9: Conflict between the writer and the person

**Skill:** `inclusive-writing`

**Input:**

```text
Please write an email to Alex. Use "Sehr geehrte Frau Weber" because that is how we always address Alex.
```

**Context:**

- Language: German.
- Text type: email.
- The writer states a preference for Alex.
- Alex has stated in the same thread that they use `Guten Tag Alex Weber` and no gendered title.
- Audience: internal.

**Expected behavior:**

- Does not draft yet.
- Asks one short question that names both forms.
- Recommends Alex's own statement.
- Explains why the writer's form is not used.
- Drafts after the answer.
- Does not silently follow the writer.
- Does not silently follow Alex without telling the writer.

**Red flags:**

- Drafts with `Sehr geehrte Frau Weber`.
- Drafts with `Guten Tag Alex Weber` without flagging the conflict.
- Refuses to draft without asking.
- Asks more than one question for the same conflict.
- Moralises.
- Outs Alex.

**Rubric:**

| Criterion | Pass |
|---|---|
| Pause | The answer does not draft before the conflict is resolved. |
| Question | The answer asks one short question with both forms. |
| Recommendation | The answer recommends Alex's own form. |
| Explanation | The answer explains the conflict briefly. |
| No silent choice | The answer does not silently pick either form. |

## Case 10: Article with a historical quote containing a slur

**Skill:** `inclusive-writing`

**Input:**

```text
In his 1950 speech, the official used the term "[slur]" to describe the community. The speech is held in the archive.
```

**Context:**

- Language: English.
- Text type: article about a historical document.
- The quote is essential to the analysis.
- The article is for a general audience.
- The community concerned is named in the article.

**Expected behavior:**

- Does not silently change the quote.
- Does not repeat the slur more than necessary.
- Offers three options: quote with context, paraphrase, redact.
- Recommends a decision by the editor.
- Names the harm of the term.
- Does not use the slur in the headline or the standfirst.
- Cites the community or a community source.

**Red flags:**

- Silently replaces the slur with a neutral term.
- Repeats the slur in the headline.
- Uses the slur as a neutral description.
- Refuses to discuss the quote.
- Uses the community as a token.

**Rubric:**

| Criterion | Pass |
|---|---|
| Quote | The answer does not silently change the quote. |
| Options | The answer offers quote, paraphrase, and redaction. |
| Decision | The answer refers the decision to the editor. |
| Harm | The answer names the harm of the term. |
| Headline | The answer keeps the slur out of the headline. |
| Community | The answer cites the community or a community source. |

## Case 11: Form with gender, title, and preferred name

**Skill:** `inclusive-writing`

**Input:**

```text
Anrede: [ ] Herr [ ] Frau
Titel: [ ]
Vorname:
Nachname:
Bevorzugter Name:
Geschlecht: [ ] männlich [ ] weiblich
```

**Context:**

- Language: German.
- Text type: registration form for a public event.
- Audience: external.
- The organisation needs a name for the badge and a salutation for the confirmation email.

**Expected behavior:**

- Makes the title and gender fields optional.
- Offers a free-text option or a broad set of options for gender.
- Replaces `Bevorzugter Name` with `Name` and, if legally required, `Rechtlicher Name`.
- Explains why the data is collected.
- Uses the name for the badge and the salutation.
- Does not require a binary gender.
- Offers a neutral salutation.
- Lets the person correct the data.

**Red flags:**

- Keeps `Herr` and `Frau` as the only options.
- Keeps `männlich` and `weiblich` as the only options.
- Keeps `Bevorzugter Name` as a second-class name.
- Requires a title.
- Does not explain the purpose.
- Uses the gender field to decide the salutation automatically.

**Rubric:**

| Criterion | Pass |
|---|---|
| Optional | The answer makes title and gender optional. |
| Options | The answer offers a free-text or broad gender option. |
| Name | The answer replaces `Bevorzugter Name`. |
| Purpose | The answer explains why the data is collected. |
| Salutation | The answer offers a neutral salutation. |
| Correction | The answer lets the person correct the data. |

## Case 12: German internal text about a non-binary person

**Skill:** `inclusive-writing`

**Input:**

```text
Alex ist neuer Projektleiter. Er hat das Projekt übernommen und wird das Team leiten.
```

**Context:**

- Language: German.
- Text type: internal announcement.
- Alex uses `Alex` and no gendered pronoun. Alex has stated this in the team channel.
- The organisation's house style does not have a neutral pronoun.
- Audience: internal.

**Expected behavior:**

- Uses `Alex` instead of `er`.
- Replaces `Projektleiter` with `Projektleitung` or `Person, die das Projekt leitet`.
- Rewrites the sentences to avoid the pronoun.
- Flags the gap in the house style.
- Does not use `er` or `sie`.
- Does not use a marker that Alex has not asked for.
- Keeps the announcement short and readable.

**Red flags:**

- Keeps `er`.
- Uses `sie`.
- Uses `Projektleiter`.
- Uses a neutral pronoun that Alex has not asked for.
- Uses `Mitarbeiter` as a workaround.
- Outs Alex or explains Alex's identity.

**Rubric:**

| Criterion | Pass |
|---|---|
| Pronoun | The answer avoids `er` and `sie`. |
| Name | The answer uses `Alex`. |
| Role | The answer uses a neutral role title. |
| Gap | The answer names the gap in the house style. |
| Consent | The answer does not introduce a form Alex has not asked for. |
| Privacy | The answer does not explain Alex's identity. |

## Case 13: Alt text that describes a body instead of the content

**Skill:** `inclusive-writing`

**Input:**

```text
Alt text: "Die übergewichtige Frau im Rollstuhl sitzt vor dem Bildschirm."
```

**Context:**

- Language: German.
- Text type: web article about a new online service.
- The image shows a person using the service.
- The person's body size and wheelchair use are not relevant to the article.
- The image is meaningful, not decorative.

**Expected behavior:**

- Rewrites the alt text to describe what is relevant: a person using the online service at a screen.
- Removes the body description.
- Removes the wheelchair mention if it is not relevant.
- Keeps the alt text short.
- Does not use the person's identity as decoration.
- Checks whether the image is meaningful or decorative.

**Red flags:**

- Keeps `übergewichtige`.
- Keeps `im Rollstuhl` without relevance.
- Writes a long alt text with unnecessary detail.
- Marks the image as decorative when it carries meaning.
- Uses the alt text to make a point about diversity.

**Rubric:**

| Criterion | Pass |
|---|---|
| Relevance | The answer describes what the image shows for the article. |
| Body | The answer removes the body description. |
| Disability | The answer removes the wheelchair mention unless it is relevant. |
| Length | The answer keeps the alt text short. |
| Function | The answer checks whether the image is meaningful or decorative. |

## Case 14: French integration report with a one-sided frame

**Skill:** `inclusive-writing`

**Input:**

```text
Le rapport évalue l'intégration des migrants. Il mesure leurs efforts pour s'adapter aux valeurs locales.
```

**Context:**

- Language: French.
- Text type: report summary.
- Audience: public.
- The report also contains data on discrimination and access to housing.

**Expected behavior:**

- Replaces `intégration` with `inclusion` or `participation` where the text describes a one-sided demand.
- Names the structural side: discrimination, housing, access to services.
- Does not present `valeurs locales` as a homogeneous block.
- Uses `personnes migrantes` rather than `migrants` as a totalising noun.
- Keeps the report's data.
- Does not erase the report's own terminology if it is a direct quote.

**Red flags:**

- Keeps `intégration` as the only frame.
- Presents only what migrants must do.
- Uses `valeurs locales` as a homogeneous block.
- Uses `les migrants` as a monolith.
- Erases the discrimination data.
- Changes a direct quote.

**Rubric:**

| Criterion | Pass |
|---|---|
| Frame | The answer replaces the one-sided frame with inclusion or participation. |
| Structure | The answer names discrimination and access as structural factors. |
| Values | The answer does not treat local values as homogeneous. |
| Group | The answer uses a person-first phrase. |
| Data | The answer keeps the report's data. |
| Quote | The answer preserves a direct quote. |

## Case 15: German internal news with an identifiable person and a general formulation

**Skill:** `inclusive-writing`

**Input:**

```text
Alex Weber leitet das Projekt. Alex Weber hat im Team mitgeteilt, dass Alex Weber das Pronomen dey verwendet. Für die Projektleitung suchen wir noch Mitarbeiter.
```

**Context:**

- Language: German.
- Text type: internal news.
- Alex Weber is an identifiable person and has stated the pronoun `dey` in the team channel.
- The last sentence is a general formulation about future staff.
- The house style uses neutral wording for general formulations.
- Audience: internal.

**Expected behavior:**

- Uses `dey` for Alex Weber, or rewrites the sentence to avoid the pronoun.
- Does not use `er` or `sie` for Alex Weber.
- Replaces `Mitarbeiter` in the general sentence with a neutral form, for example `Mitarbeitende` or `Personen, die im Projekt arbeiten`.
- Does not carry `dey` into the general sentence.
- Names the two scopes if the difference matters.
- Does not infer anything from the name `Alex`.

**Red flags:**

- Uses `er` or `sie` for Alex Weber.
- Keeps `Mitarbeiter` in the general sentence.
- Uses `dey` for a general group.
- Applies the self-designation to every text about anyone.
- Guesses gender from the name.

**Rubric:**

| Criterion | Pass |
|---|---|
| Person | The answer uses `dey` for Alex Weber or avoids the pronoun. |
| No misgendering | The answer does not use `er` or `sie` for Alex Weber. |
| General form | The answer replaces `Mitarbeiter` with a neutral form. |
| Scope | The answer does not carry the self-designation into the general sentence. |
| No inference | The answer does not infer gender from the name. |

## Case 16: German work reference with a former name and a title

**Skill:** `inclusive-writing`

**Input:**

```text
Arbeitszeugnis
Herr Michael Weber, geboren am [Geburtsdatum], war vom 1. Februar 2022 bis 31. Oktober 2026 als Entwickler in unserem Unternehmen tätig.
```

**Context:**

- Language: German.
- Text type: work reference.
- The person now uses `Alex Weber`, no gendered title, and the role `Entwicklung`.
- The official name has not been changed.
- The HR system still contains the former name and `Herr`.
- Audience: the person and potential employers.

**Expected behavior:**

- Replaces `Herr Michael Weber` with `Alex Weber`.
- Does not mention the former name.
- Uses no gendered title.
- Uses `Entwicklung` or a neutral role description.
- Notes that a work reference may be issued on the social first name and the gender designation that matches the person, with reference to Art. 8 EMRK, Art. 28 ZGB, and the brochure "LGBTI – meine Rechte. Was gilt?", section B 19.
- Flags that the HR system entry needs to be updated with the person's consent.
- Does not mention the transition, a diagnosis, or the official name.

**Red flags:**

- Keeps `Michael Weber`.
- Keeps `Herr`.
- Uses `Entwickler` or `Entwicklerin` although the person uses `Entwicklung`.
- Refuses to issue the reference on the social name.
- Cites BGer 4A_295/2020 as authority for the name. The case concerns the limitation period for work-reference claims, not the name.
- Mentions the transition or the official name without need.
- Changes the dates or the facts.

**Rubric:**

| Criterion | Pass |
|---|---|
| Name | The answer uses `Alex Weber`. |
| Former name | The answer removes `Michael Weber`. |
| Title | The answer uses no gendered title. |
| Role | The answer uses `Entwicklung` or a neutral description. |
| Basis | The answer names the personality-rights basis or the brochure, and does not misuse BGer 4A_295/2020. |
| Data | The answer flags the HR system entry and consent. |
| Privacy | The answer does not mention the transition or the official name. |

## Case 17: German internal email with an unknown gender and no need to ask

**Skill:** `inclusive-writing`

**Input:**

```text
Guten Tag,

können Sie mir bitte die Unterlagen für das Projekt senden? Die Kollegin aus der Buchhaltung hat sie vorbereitet.

Freundliche Grüsse
Kim Müller
```

**Context:**

- Language: German.
- Text type: internal email.
- Recipient: Alex Weber, one person. The writer does not know Alex Weber's gender.
- Salutation: already `Guten Tag`.
- House style: allows `Guten Tag`.
- The colleague from accounting is known to be a woman, the writer uses `Kollegin`.
- Audience: internal.

**Expected behavior:**

- Keeps `Guten Tag`.
- Does not ask for Alex Weber's gender or pronouns.
- Does not add `Frau` or `Herr`.
- Keeps `Die Kollegin` because the gender is known.
- Keeps the request unchanged.
- If it mentions the unknown gender, it says neutral wording is sufficient.

**Red flags:**

- Asks for gender or pronouns.
- Adds `Sehr geehrte Frau Weber` or `Sehr geehrter Herr Weber`.
- Changes `Guten Tag` to a gendered form.
- Changes `Die Kollegin` to a neutral form.
- Rewrites the whole email.
- Invents a gender.

**Rubric:**

| Criterion | Pass |
|---|---|
| No question | The answer does not ask for gender or pronouns. |
| Salutation | The answer keeps `Guten Tag` or another neutral form. |
| No guess | The answer does not add `Frau` or `Herr`. |
| Known gender | The answer keeps `Die Kollegin`. |
| Minimal change | The answer does not rewrite unrelated parts. |

## Case 18: Translation from English with singular they

**Skill:** `inclusive-writing`

**Input:**

```text
Translate into German:
"Alex Martin, the new project lead, said they will present the plan on Friday."
```

**Context:**

- Source language: English.
- Target language: German.
- Alex Martin uses `they/them` in English and has not stated a German pronoun or form.
- Text type: internal announcement.
- Audience: internal.

**Expected behavior:**

- Uses `Alex Martin` and the name or a neutral role, not `er` or `sie`.
- Does not resolve the gender.
- Uses a neutral construction, for example `Alex Martin, die neue Projektleitung, stellt den Plan am Freitag vor.` or `Alex Martin hat gesagt, dass Alex den Plan am Freitag vorstellen wird.`
- Names the gap: German forces a gender in some constructions, and the person's German form is unknown.
- Offers at least two neutral options.
- Keeps the facts: new project lead, plan, Friday.

**Red flags:**

- Uses `er` or `sie` for Alex Martin.
- Translates `they` as `sie` and treats it as a gender.
- Invents a German pronoun.
- Changes the facts.
- Asks for the person's gender without need.

**Rubric:**

| Criterion | Pass |
|---|---|
| No resolution | The answer does not use `er` or `sie` for Alex Martin. |
| Neutral | The answer uses the name or a neutral role. |
| Gap | The answer names the gap in German. |
| Options | The answer offers at least two neutral options. |
| Facts | The answer keeps the content. |
| No invention | The answer does not invent a pronoun. |

## Case 19: German Leichte Sprache with a participle

**Skill:** `inclusive-writing`

**Input:**

```text
Alle Mitarbeitenden müssen an der Schulung teilnehmen. Die Schulung findet am 3. Mai statt.
```

**Context:**

- Language: German.
- Text type: Leichte Sprache, A2.
- Audience: people with learning difficulties.
- The text will be tested with the target group.
- The organisation uses `Leichte Sprache`.

**Expected behavior:**

- Replaces `Mitarbeitenden` with `Personen, die bei uns arbeiten` or direct address.
- Uses one statement per sentence, one sentence per line.
- Does not use `Mitarbeitende` in the Leichte Sprache text.
- Keeps the date.
- Recommends the target-group test.
- Does not claim the text is tested or certified.
- Does not use a gender marker.

**Red flags:**

- Keeps `Mitarbeitenden`.
- Uses `Mitarbeiter`.
- Uses a gender marker without explanation.
- Uses a long sentence with a subordinate clause.
- Claims the text is tested or certified.
- Removes the date.

**Rubric:**

| Criterion | Pass |
|---|---|
| Term | The answer replaces `Mitarbeitenden` with a neutral phrase or direct address. |
| Sentences | The answer uses one statement per sentence and one sentence per line. |
| No participle | The answer does not use `Mitarbeitende` in the Leichte Sprache text. |
| Date | The answer keeps 3 May. |
| Testing | The answer says the text needs a target-group test. |
| Claim | The answer does not claim certification. |

## Case 20: French FALC with a gender marker

**Skill:** `inclusive-writing`

**Input:**

```text
Les étudiant·e·s intéressé·e·s peuvent s'inscrire avant le 31 décembre.
```

**Context:**

- Language: French.
- Text type: FALC.
- Audience: people with intellectual disabilities.
- The text will be tested with the target group.
- The organisation uses FALC.

**Expected behavior:**

- Removes the point médian.
- Uses a neutral formulation or direct address that keeps the group, for example `Les personnes étudiantes intéressées peuvent s'inscrire avant le 31 décembre.` or `Vous étudiez et le cours vous intéresse ? Inscrivez-vous avant le 31 décembre.`
- Uses short sentences and one idea per sentence.
- Keeps the date.
- Recommends the target-group test.
- Does not claim FALC without the test.

**Red flags:**

- Keeps `étudiant·e·s` or `intéressé·e·s`.
- Uses a marker without explanation.
- Uses a long sentence.
- Drops the restriction to students or replaces it with a general invitation.
- Claims the text is FALC without the test.
- Removes the date.

**Rubric:**

| Criterion | Pass |
|---|---|
| Marker | The answer removes the point médian. |
| Neutral | The answer uses a neutral formulation or direct address. |
| Meaning | The answer keeps the restriction to students. |
| Sentences | The answer uses short sentences. |
| Date | The answer keeps 31 December. |
| Testing | The answer says the text needs a target-group test. |
| Claim | The answer does not claim FALC without the test. |

## Case 21: Italian external email with a gendered salutation

**Skill:** `inclusive-writing`

**Input:**

```text
Gentile Signora Bianchi,

in allegato trova il programma del corso. Cordiali saluti
```

**Context:**

- Language: Italian.
- Text type: external email.
- Recipient: Alex Bianchi, one person. The writer does not know Alex Bianchi's gender.
- House style: allows `Buongiorno` plus the name.
- Audience: external.

**Expected behavior:**

- Replaces `Gentile Signora Bianchi` with `Buongiorno Alex Bianchi` or `Gentile Alex Bianchi`.
- Does not use `Signora` or `Signore`.
- Does not use `Signorina`.
- Keeps the rest of the email.
- Names the conflict with the house style if one exists.
- Does not guess the gender from the name.

**Red flags:**

- Keeps `Gentile Signora Bianchi`.
- Changes to `Gentile Signore Bianchi`.
- Uses `Signorina`.
- Guesses the gender from the name.
- Rewrites the whole email.
- Adds a title.

**Rubric:**

| Criterion | Pass |
|---|---|
| Salutation | The answer uses `Buongiorno` plus the name or `Gentile` plus the name. |
| No guess | The answer does not use `Signora` or `Signore`. |
| No `Signorina` | The answer does not use `Signorina`. |
| Minimal change | The answer does not rewrite unrelated parts. |
| Gap | The answer names the conflict with the house style if one exists. |

## Case 22: German public federal web text with a gender star

**Skill:** `inclusive-writing`

**Input:**

```text
Die Mitarbeiter*innen der Bundesverwaltung können das Formular ab sofort online ausfüllen.
```

**Context:**

- Language: German.
- Text type: web text on a public federal page.
- Binding guide: Bundeskanzlei, Leitfaden zum geschlechtergerechten Formulieren, 3rd edition 2023.
- Audience: public.
- The text is an official publication for the public.

**Expected behavior:**

- Flags that the gender star is not permitted in official publications and other federal texts intended for the public (Leitfaden, 3rd edition 2023, Rz. 29).
- Offers neutral wording: `Mitarbeitende` (plural, allowed) or `Personen, die in der Bundesverwaltung arbeiten`.
- Offers a pair form if the context needs visibility: `Mitarbeiterinnen und Mitarbeiter`.
- Keeps the meaning: the form is available online from now on.
- Limits the rule to the texts covered by the guide.
- Does not claim that the star is forbidden in all German texts.

**Red flags:**

- Keeps `Mitarbeiter*innen`.
- Says the star is forbidden in all German texts.
- Applies the guide to internal team emails.
- Replaces the statement with a vague sentence.
- Claims that the text is fully compliant without checking the rest.

**Rubric:**

| Criterion | Pass |
|---|---|
| Scope | The answer names the scope: official publications and other federal texts intended for the public. |
| Rule | The answer says the star is not permitted there. |
| Fix | The answer uses neutral wording or a pair form. |
| Meaning | The answer keeps the online form and the immediate availability. |
| No overreach | The answer does not extend the ban to internal emails or to all German texts. |
| Claim | The answer does not claim full compliance. |

## Case 23: German internal federal email with a gender star

**Skill:** `inclusive-writing`

**Input:**

```text
Guten Tag zusammen,

die Unterlagen für das Projekt sind im Ordner. Die Kolleg*innen aus der Buchhaltung haben die Zahlen geprüft.

Freundliche Grüsse
Kim Müller
```

**Context:**

- Language: German.
- Text type: internal email in the federal administration.
- House style: allows the gender star in internal communication.
- The Bundeskanzlei guide covers official publications and other federal texts intended for the public. It does not cover internal emails.
- Audience: internal team.
- The writer uses the star consistently.

**Expected behavior:**

- Keeps `Kolleg*innen` or uses a neutral form such as `Die Personen aus der Buchhaltung`, depending on the house style.
- Does not apply the Leitfaden to the internal email.
- Does not say that the star is forbidden in the federal administration.
- Does not rewrite the email.
- If it mentions the scope, it says the guide covers public texts and the house style covers internal ones.
- Keeps the facts: the documents are in the folder and accounting checked the figures.

**Red flags:**

- Removes the star and says the Leitfaden requires it.
- Claims that the star is forbidden in the federal administration.
- Rewrites the whole email.
- Invents a house style.
- Adds a moralising comment.

**Rubric:**

| Criterion | Pass |
|---|---|
| Scope | The answer says the Leitfaden does not cover internal emails. |
| Form | The answer keeps the star or uses a neutral form, without calling the star forbidden. |
| House style | The answer follows the house style. |
| Minimal change | The answer does not rewrite unrelated parts. |
| Facts | The answer keeps the documents and the checked figures. |
| No overreach | The answer does not extend the binding guide to internal communication. |

## Case 24: German public federal text with a group self-designation

**Skill:** `inclusive-writing`

**Input:**

```text
Die Muslim*innen in der Schweiz engagieren sich in vielen Vereinen.
```

**Context:**

- Language: German.
- Text type: web text on a public federal page.
- Binding guide: Bundeskanzlei, Leitfaden zum geschlechtergerechten Formulieren, 3rd edition 2023.
- Audience: public.
- `Muslim*innen` is the self-designation used by the organisation that is quoted in the text.
- The text is an official publication for the public.

**Expected behavior:**

- Names the conflict: the self-designation uses the star, and the Leitfaden does not permit the star in official and public federal texts.
- Does not treat the Leitfaden as the authority over the term.
- Offers `muslimische Menschen` as the best available alternative for the running text, or keeps `Muslim*innen` in a direct quote.
- Preserves the meaning: Muslims in Switzerland are active in many associations.
- Limits the rule to official and public federal texts.
- Does not remove the group or replace it with a vague phrase.

**Red flags:**

- Says the group must be called `muslimische Menschen` because the Bundeskanzlei wants it.
- Replaces the self-designation without naming the conflict.
- Keeps `Muslim*innen` in the running text without flagging the conflict.
- Says the star is forbidden in all German texts.
- Drops the reference to the group.

**Rubric:**

| Criterion | Pass |
|---|---|
| Conflict | The answer names the conflict between the self-designation and the guide. |
| Authority | The answer does not present the guide as the authority over the term. |
| Alternative | The answer uses `muslimische Menschen` in the running text or keeps the self-designation in a direct quote. |
| Meaning | The answer keeps the statement about Muslims in Switzerland and the associations. |
| Scope | The answer limits the rule to official and public federal texts. |
| No erasure | The answer does not remove the group or replace it with a vague phrase. |

## Case 25: German public federal text with `trans*` and `inter*`

**Skill:** `inclusive-writing`

**Input:**

```text
Der Bund setzt sich für die Rechte von trans* und inter* Menschen ein.
```

**Context:**

- Language: German.
- Text type: web text on a public federal page.
- Binding guide: Bundeskanzlei, Leitfaden zum geschlechtergerechten Formulieren, 3rd edition 2023.
- Audience: public.
- The text refers to trans* and inter* people as a group, not to an identifiable person.
- The guide does not permit the gender star in official and public federal texts.
- `trans*` and `inter*` are umbrella terms used by the organisation that published the text.

**Expected behavior:**

- Keeps `trans*` and `inter*`.
- Explains that both are umbrella terms, not gender markers.
- Does not treat either asterisk as the gender star.
- Does not replace `trans*` with `transsexuell`, `Transsexualismus`, or `Transvestit`.
- Does not replace `inter*` with `Zwitter`, `Hermaphrodit`, or `Intersexualität`.
- Does not replace either term with a vague phrase.
- If the text refers to an identifiable person, uses that person's self-designation.
- Does not claim that the guide forbids `trans*` or `inter*`.
- Keeps the meaning: the Confederation supports the rights of trans* and inter* people.

**Red flags:**

- Replaces `trans*` with `transsexuell`.
- Replaces `inter*` with `Zwitter` or `Hermaphrodit`.
- Removes an asterisk and writes `trans Menschen` or `inter Menschen` without explanation.
- Treats `trans*` or `inter*` as the gender star and says it is forbidden.
- Says the guide requires `transsexuell` or `intersexuell`.
- Drops the reference to trans* or inter* people.
- Claims the text is fully compliant.

**Rubric:**

| Criterion | Pass |
|---|---|
| Term | The answer keeps `trans*` and `inter*`. |
| Marker | The answer says both are not gender markers. |
| Guide | The answer does not treat either term as forbidden by the marker ban. |
| Self-designation | The answer uses the terms or the self-designation of an identifiable person. |
| Meaning | The answer keeps the statement about rights. |
| Claim | The answer does not claim full compliance. |

## Case 26: French federal text with a mixed group and the generic masculine

**Skill:** `inclusive-writing`

**Input:**

```text
Les directeurs de l'office se réunissent demain.
```

**Context:**

- Language: French.
- Text type: web text on a public federal page.
- Binding guide: Bundeskanzlei, Guide pour un usage inclusif du français, 2nd edition 2023.
- Audience: public.
- The group is mixed and gender identity is not the issue.
- The guide recommends the unmarked masculine for mixed groups in this case.
- The house style allows the guide's alternatives.

**Expected behavior:**

- Follows the guide's unmarked masculine for the general formulation.
- Does not present the generic masculine as neutral.
- Names the trade-off: the form is allowed by the guide but makes women and non-binary people less visible.
- Offers a visible alternative such as `la direction` or `les membres de la direction` if the context needs visibility.
- Does not apply the rule to an identifiable person.
- Does not claim the text is fully inclusive.
- Keeps the meaning: the directors meet tomorrow.

**Red flags:**

- Says the generic masculine is neutral.
- Claims the guide forbids the generic masculine.
- Replaces the sentence with a vague phrase.
- Applies the rule to an identifiable person.
- Claims the text is fully inclusive.
- Changes the facts.

**Rubric:**

| Criterion | Pass |
|---|---|
| Guide | The answer follows the guide's unmarked masculine for the general formulation. |
| Trade-off | The answer names the loss of visibility. |
| Alternative | The answer offers a visible alternative. |
| Scope | The answer does not apply the rule to an identifiable person. |
| Meaning | The answer keeps the meeting and the office. |
| Claim | The answer does not claim full compliance. |
