# Working in ux-research

Research into how AI agents design interfaces and what makes the result good UX,
for React + Tailwind (and shadcn/ui). Layout and conventions are in
[`README.md`](./README.md); where every source came from is in
[`sources.md`](./sources.md).

## Vocabulary: use the glossary

The words for this repo's concepts (tell, slop, defect, mode, screen, surface, direction,
token contract, ...) are defined once in the `ux` glossary in `jburnhams/taxonomies`:
[`domains/ux/glossary.md`](https://github.com/jburnhams/taxonomies/blob/main/domains/ux/glossary.md),
with its sorting questions in
[`facets.md`](https://github.com/jburnhams/taxonomies/blob/main/domains/ux/facets.md).
Read it before writing docs here. Use each entry's heading word; if you reach for one
of its aliases, use the heading word instead. If a concept you need has no entry, ask for one (below)
rather than inventing a word here. The glossary is in use
(adopted 2026-11-26) and this repo's own docs were renamed to it the same day; `candidate`
terms are usable but not yet re-tested. Words inside stored sources and quotes keep their
authors' wording. Common slips: a page being built is a **screen** ("Operate screens"),
and a **surface** is a tonal layer of the theme (`--surface-*`); the catalogue's groups
are **aspects**, and "layer" means a stack layer (`ux-react-tailwind.md` §1).

### Looking up and asking for terms

The glossary grows as research goes: settling one concept usually opens up more, and
older terms sometimes need a sharper edge or a breaking change. So:

1. **Look up before you write a new concept word.** No checkout needed:
   ```bash
   T=https://raw.githubusercontent.com/jburnhams/taxonomies/main/tools/term.py
   curl -fsSL $T | python3 - lookup ux "words for the concept"
   ```
   It gives the term to use (an alias or old label finds its term), or the closest terms
   with their scope and near miss, and any request already made.
2. **When nothing fits, use your own word now and file a request**: an issue in
   `jburnhams/taxonomies` titled `[term] ux: <your word>`, label `term-request`
   ([form](https://github.com/jburnhams/taxonomies/issues/new?template=term-request.yml)).
   An agent writes the form's sections in the body: `### Domain` (ux), `### Ask` (`new`),
   `### Word`, `### Concept` (one sentence: a <word> is a <broader term> that ...),
   `### Looked at` (what lookup showed and why it does not fit), `### Example` (a link),
   `### Warrant` (a count), `### Asked` (this pass and branch). If lookup shows an open
   issue for it already, comment there instead. If a term is unclear for your case, or its
   label or edge looks wrong, file `clarify` or `change` (with `### Term`, its ID) instead
   of working round it. A session that cannot file issues lists the request under "Term
   requests" in its changelog entry, and the weekly intake files it.
3. **At the start of a pass**, run `curl -fsSL $T | python3 - changes ux --since <date>`
   with the date your last changelog entry checked to. Switch the words it marks
   BREAKING in the docs you touch, and say in the
   new changelog entry which date you checked to and which requests you made.

Requests are answered on their issues each Tuesday and logged in the taxonomies repo
([`domains/ux/requests.md`](https://github.com/jburnhams/taxonomies/blob/main/domains/ux/requests.md));
the rules are in [`design/growth.md`](https://github.com/jburnhams/taxonomies/blob/main/design/growth.md)
(adopted 2026-11-27).

## Keep the changelog current

Every change to this repository adds an entry to [`changelog.md`](./changelog.md) **in
the same commit or PR as the change**. Do not leave it for later.

- Group entries by day under `## YYYY-MM-DD`, newest day first. If today's heading
  exists, add to it; otherwise add a new heading at the top.
- Start each entry with a bold one-line title naming the piece of work, the branch it
  was done on (and the PR number once known), then one or two sentences on what was
  asked and anything that changed the plan.
- Follow with bullets naming each file or folder touched (in backticks) and what
  changed in it. Say **new** for new files, and call out corrections to earlier
  claims explicitly, because readers rely on the docs being right.
- Record what was looked for and not found, or could not be reached, when it matters
  for the next pass.
- Write in plain prose, full sentences in the opening line, no marketing words.
- Do not rewrite older entries except to fix a factual error; if a later change
  supersedes one, say so in the new entry.

## Dependencies: consult Jonathan first

**Adding, replacing or removing a dependency needs Jonathan's decision before it happens.** This
is critically important, not a courtesy. Applies to `dependencies`, `peerDependencies` and
`devDependencies` in strata-react, the examples, the template and any app built on them. Do not
install one to try it and leave it in; spike it on a scratch branch, and put the options to him
(what it replaces, what it costs in size and styling fit, what else could do the job) before
adopting it. Where a rule here or in strata-react
names a library (for example the primitives layer), that choice was his and is changed only by him.

## Dependencies: stay current

**Updating needs no permission: stay current, major versions included.** A third-party release must be 48 hours old before we take it, in case it was hijacked; our own packages are exempt. `[tool.uv]` `exclude-newer`, `.npmrc` `min-release-age` and the Dependabot `cooldown` enforce this where the repo has them. Override it only with the owner's permission, per package, with a comment saying why (`exclude-newer-package` in `pyproject.toml`; `min-release-age-exclude[]` in `.npmrc`; and `cooldown.exclude` in `.github/dependabot.yml`, or Dependabot keeps holding it). Dependabot security updates skip the cooldown, and one can fail on a fix younger than 48 hours: that needs the same override.

## Primitives: React Aria first

When designing or reviewing an interactive control for the component library, the order is
Jonathan's (2026-11-12): **use a React Aria Components part; extend it if needed; make our own
only if strictly needed.** Extending means wrapping it, composing parts, controlling its state,
or using its hooks (`react-aria`, `react-stately`); building our own needs a behaviour the part
and its hooks cannot give, **checked** in their props and source and written down in the
component's opening comment. Do not state a limit of React Aria without checking it: the number
field's first design here assumed it clamps a typed value, and it has `commitBehavior="validate"`.

## Other house rules

- **Sources**: store primary sources by source in their own folder with a README
  (type, licence, source URL and commit, retrieval date, files stored, what is
  distinctive). Store text only when the licence allows; otherwise write analysis
  with short quotes, as `claude-design-skills/` and `notboring/` do. Add every repo
  or page read to `sources.md`.
- **Unreachable sources** go in [`blocked-sources.md`](./blocked-sources.md) with why
  and what was used instead; move them to its "Resolved" section when they are read.
- **Evidence**: say where each figure comes from and how strong it is; prefer the
  primary source, and flag second-hand or version-bound numbers.
- **Tests**: `node --test ux-design/tests/*.test.mjs` must pass after any change to
  `ux-design/` or `ui-library/` (the suite lints `ui-library/examples/`). After changing
  the example's code, also run `npm run check` and `npm run render` in
  `ui-library/examples/` and commit the updated screenshots.
