# Commits

## Contents

- [Purpose](#purpose)
- [The repository convention comes first](#the-repository-convention-comes-first)
- [Inclusive naming](#inclusive-naming)
- [Ableist and violent metaphors](#ableist-and-violent-metaphors)
- [People in commits](#people-in-commits)
- [Commit message content](#commit-message-content)
- [Branches and history](#branches-and-history)
- [Examples](#examples)
- [Migration](#migration)
- [Checklist](#checklist)
- [Sources](#sources)

## Purpose

This reference covers the inclusive-language part of commit messages, branch names, author metadata, and technical naming. It does not define a commit format.

A repository with its own guidelines uses those guidelines. Read `CONTRIBUTING.md`, `.gitmessage`, the commitlint configuration, or `AGENTS.md` before you write. The repository convention wins for the type, the scope, the language, the line length, and the branch naming.

Use this reference with:

- `english.md` for English technical writing.
- `german.md`, `french.md`, or `italian.md` if the repository uses another language.
- `text-types.md` for documentation.
- `sources.md` for the Inclusive Naming Initiative and the commit convention.

## The repository convention comes first

- Read the repository's commit guidelines.
- Follow the type, scope, language, line length, and branch naming that the repository defines.
- Apply the inclusive-language rules below to whatever format the repository uses.
- Do not import a convention from another project.
- Do not change a repository's format because another project uses a different one.
- If the repository has no convention, use a short imperative subject and explain the why in the body.
- If the repository uses a convention that contains a non-inclusive term, apply the naming rules to the content and plan the rename separately.

## Inclusive naming

Use inclusive terms in new code, new branches, new documentation, and new commit messages.

A factual reference to an existing identifier such as a branch name, an API field, or a database column is not a naming choice. Do not rename it in the same change. Plan the rename separately.

| Avoid | Prefer |
|---|---|
| `master` | `main`, `primary`, `leader` |
| `slave` | `replica`, `secondary`, `follower`, `worker` |
| `whitelist` | `allowlist` |
| `blacklist` | `denylist` |
| `sanity check` | `confidence check`, `coherence check`, `quick check` |
| `dummy` | `placeholder`, `sample` |
| `cripple` | `disable`, `limit` |
| `grandfathered` | `legacy`, `pre-existing` |
| `man-in-the-middle` | `machine-in-the-middle`, `attacker-in-the-middle` |
| `blackhat`, `whitehat` | `unethical attacker`, `ethical researcher` |

The table is a set of examples, not a complete list. The colonial term for an ethnic group is not a naming choice. Use `community`, `group`, or the specific name. Check the Inclusive Naming Initiative word list for terms that are not in the table. `stub` is a distinct test double. Do not use it as a synonym for `dummy`.

Rules:

- Use the term that describes the function, not a metaphor.
- Do not rename a public API, a protocol field, or a database column without a migration plan.
- Prefer a new term with an alias or a deprecation path over a breaking change.
- Do not change a term in a quotation or a historical document. Add a note instead.
- A term from the table used as a joke or in a test fixture can have the effect of normalising the term in the codebase. Keep it out of jokes and fixtures.
- Do not rename a default branch in the same change as a functional fix.

## Ableist and violent metaphors

Avoid metaphors that use disability, mental health, or violence for a technical problem.

### Clear cases

These terms use disability, mental health, or violence as a metaphor for a technical problem. Replace them.

| Avoid | Prefer |
|---|---|
| `blind` for unaware | `unaware`, `without checking`, `unvalidated` |
| `deaf` for ignoring | `ignoring`, `not responding` |
| `crazy` | `unexpected`, `chaotic`, `complex` |
| `insane` | `unexpected`, `extreme` |
| `lame` | `weak`, `unconvincing` |
| `dumb` | `simple`, `unintelligent` if that is what is meant |
| `cripple` | `disable`, `limit` |

### Judgement calls

These terms are standard technical vocabulary with a precise meaning. Replace them when the metaphor is avoidable and the replacement stays precise. Keep the standard term when it is the clearest description and it does not use a person or a group as the metaphor.

| Term | Prefer when possible |
|---|---|
| `kill` a process | `stop`, `terminate`, `end` |
| `abort` a process | `cancel`, `stop`, `end` |
| `hang` | `freeze`, `stop responding` |
| `suffocate` | `block`, `throttle`, `deprive` |
| `starve` a process | `deprive`, `block` if accurate |

Rules:

- Name the technical behaviour.
- Do not use a diagnosis as a metaphor.
- Do not use a violent verb when a neutral verb is accurate and the replacement stays precise.
- Do not use a term that the project has decided to keep for compatibility. Add a note instead.
- Do not use a clear case from the first table in a user-facing error message.

## People in commits

- Use the name the person uses in the author field.
- Do not infer gender from a name, an email address, or a username.
- Do not use `he`, `she`, `his`, or `her` for a contributor whose pronouns you do not know. Use the name, `they`, or a rewrite.
- Do not use `he/she` or `s/he`.
- Do not use a former name in a new commit.
- Do not out a contributor in a commit message.
- Do not mention a contributor's disability, diagnosis, religion, ethnicity, or sexuality in a commit message.
- Use `Co-authored-by:` with the name the person uses.
- Do not add a co-author without consent.
- Do not use a person's identity as a reason for a change.

### Author metadata

- The author name and email are personal data.
- Use the person's chosen name.
- Do not change the author of an existing commit without coordination. It rewrites history.
- `.mailmap` can correct how a name or email appears in logs without rewriting history. It stores the old identity in the repository, so use it only with the person's consent.
- Do not publish a former name in a public repository.
- If a legal or archival requirement applies, involve the responsible unit.

## Commit message content

- Describe what the change does and why.
- Use the mood and the length that the repository requires.
- Do not put a person's identity at the centre of the message.
- Do not put credentials, tokens, or personal data in a commit message.
- Do not put a diagnosis, a disability, a religion, an ethnicity, or a sexuality in a commit message.
- Do not use a slur, even as a quotation, without an editorial decision.
- Do not use a term from the inclusive-naming table as a joke or a test fixture.

## Branches and history

- Follow the repository's branch naming.
- Use neutral branch names: `feature/add-passkey`, `fix/login-null-check`, `docs/allowlist`.
- Avoid branch names that contain a person's name, a ticket with personal data, or a slur.
- Do not rename a default branch without a plan. Links, CI jobs, scripts, and open pull requests can break.
- If the repository uses `master`, do not rename it as part of an unrelated change.
- Do not rewrite published history to change a term without coordination.
- Do not force-push a shared branch without agreement.

For a default branch rename, check the platform settings, the CI configuration, the links, and the local clone instructions. The commands alone do not change the platform setting.

## Examples

The format is illustrative. Follow the repository convention.

### Good

```text
docs: replace whitelist with allowlist
```

```text
test: add a confidence check for the cache
```

```text
fix: check the allowlist before the request
```

### Bad

```text
fix: whitelist check
```

```text
chore: sanity check
```

```text
feat: kill the old process
```

```text
fix: he forgot to close the connection
```

### Better

```text
feat: stop the old process
```

```text
fix: close the connection after the request
```

## Migration

Renaming a term in an existing codebase is a change like any other.

1. Check the scope: code, tests, docs, APIs, database columns, configuration keys, dashboards, and external consumers.
2. Check the compatibility: can the old term remain as an alias or a deprecated field?
3. Check the data: does a migration need a backup and a rollback?
4. Check the communication: do consumers need a deprecation notice?
5. Check the history: do not rewrite published commits without coordination.
6. Check the tests: add a test for the new term and for the alias.
7. Document the change in the changelog.
8. Do not mix the rename with a functional change in the same commit.

For a default branch rename, add the platform settings, the CI configuration, the links, and the local clone instructions to the plan.

## Checklist

- Is the repository convention checked?
- Is the commit message in the repository language?
- Is the mood the one the repository requires?
- Is the subject the length the repository requires?
- Is the body about what and why?
- Is the commit free of personal data?
- Is the commit free of a former name?
- Is the commit free of a guessed gender?
- Is the commit free of ableist and violent metaphors?
- Is the code free of non-inclusive terms in new lines?
- Is a rename planned with an alias or a deprecation path?
- Is a factual reference to an existing identifier distinguished from a naming choice?
- Is the branch name neutral?
- Is a default branch rename planned separately?
- Is a history rewrite coordinated?
- Is a co-author added with consent?

## Sources

See `sources.md`, sections Technical writing.
