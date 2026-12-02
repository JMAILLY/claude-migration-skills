---
name: drupal-build-unit
description: >
  Build one unit of a Drupal site build (drupal-build) — a header, a footer,
  a recurring element, a media type or shared editing feature, one paragraph
  type, one taxonomy, one content type or one third-party integration —
  through a fixed loop: CDC scoping by REQ, targeted Figma confrontation by
  node id per breakpoint and state, gaps arbitrated for the CDC, a brief and
  action plan (acceptance criteria tied to REQs, data model, files,
  accessibility by design, demo content, test strategy) validated unless in
  auto mode, a build/<id> branch, implementation with gm:drupal and the
  starter's conventions, self-verification (phpcs, phpstan, build, PHPUnit,
  Playwright E2E + axe + visual regression on every delivered unit, config
  idempotence, logs, visual comparison with Figma in Chrome), then
  drupal-rgaa and gm:review, and delivery (Playwright captures uploaded to
  GitLab, French local UAT, Draft MR, .build/ update). Loads the reference of
  its category. One unit per conversation. Use when the drupal-build
  orchestrator routes here. IMPORTANT: CDC wins over Figma; read only the
  unit brief and the Contracts of its dependencies; all commands MUST go
  through Makefile targets; never merge, never write content on preprod/prod.
---

# Build one unit

Part of the `drupal-build` campaign. One unit, one branch, one Draft MR, one
conversation. The category reference says what the unit must deliver and
check: `references/categories/<category>.md` (`header`, `footer`,
`recurring`, `media`, `paragraph-block`, `taxonomy`, `content-type`,
`integration`). With `sites:` in `state.md`, also
`../drupal-build/references/multisite.md`.

Shared references, in `../drupal-build/references/` (relative to this skill's
directory): `build-memory.md`, `demo-content.md`, `testing.md`,
`screenshots.md`; and `../drupal-build-foundations/references/design-tokens.md`
for the token rules.

**No subagents.** When the context grows, write the state to `.build/`,
commit, and resume after `/clear`.

## Load only this

```bash
cat .build/state.md
cat .build/units/<id>.md
head -4 .build/requirements.md; grep -E '\| <id> +\|' .build/requirements.md
sed -n '/^## Contract/,$p' .build/units/<dependency>.md     # each dependency, foundations included
grep -E '^## D-' .build/decisions.md                         # then only the relevant entries
```

Then the category reference, and **`/gm:drupal`** before any code, at Step 4
at the latest, even for a small config or PHP change: its rules (services and
dependency injection, thin hooks, cacheability, pure logic with unit tests)
shape the plan, not only the code of Step 6. Nothing else: not the full CDC,
not a whole Figma page, not a dependency's code. When the brief names a **source bundle** (a
block ported from the source site in `state.md`), read only that bundle's
files there: its config, template, preprocess and CSS. A Contract that does not answer a question is
**completed** (in its own file, mentioned in this MR), not bypassed by
reading code.

If the branch `build/<id>` already exists, this is a resume: switch to it,
read its commits and the brief's Plan, and continue at the first unfinished
step.

## 1. CDC scoping

List the REQs of the unit with their condensed text, then open **the CDC
sections cited in their `Source`**, text **and images**: a condensed REQ
loses the layout and the behaviour a capture shows (an open drop-down, a
floating panel, a mobile variant). For an MHTML export, re-extract it
(`python3 -I ../drupal-build-intake/scripts/mht2txt.py <cdc> <scratchpad>/cdc`)
and read the `[image: …]` files of those sections only. Write in the brief
what each image shows that the text does not say. The CDC wins over
everything.

**Re-read before each step.** Steps 4, 6 and 7 start by re-opening that
extract (text and images) and the instance list of Step 2, and noting any
difference with what is about to be planned, built or checked.

## 2. Figma confrontation

Load **`figma:figma-design-to-code`**.

1. **Every instance of the block**, not only the brief's nodes: search the
   phase 0 inventories (`.build/figma/<page>.md`) for the block's text labels
   and component name, on every page and breakpoint. Add each instance found
   to the brief's Figma nodes table; ask when two instances disagree.
2. For each row: `get_design_context` and `get_screenshot` **on that node id
   only**, per breakpoint and per state (hover, focus, open, empty, error,
   long content). Check the behaviour too (what opens, what moves, what
   happens with no item), not just the rendering. Save each design context
   whose values you use to `.build/figma/raw/<node-id>.txt`.
3. Map every value to a foundations token; note the ones that have none.
   Fallback values in the generated code are not values: only variables and
   decisions are.
4. **Default styles come from the charter**, never from one screen instance:
   for the default text of a block or editor style, read the Figma text
   style it uses (style name, from the style guide or the variables), record
   that name in the brief, and verify against it in Step 7.

## 3. Gaps

Arbitrated in favour of the CDC, written in the brief's « Gaps and
decisions » (project-wide ones in `decisions.md`).

- **Not drawn** (a breakpoint, a state): no question — build the simplest
  functional version on the foundations (grid, spacing, components), and
  write one line in the brief saying what was derived. Ask only when the CDC
  imposes a behaviour the simple version would miss.
- **Blocking ambiguity**: a question, never a silent assumption.

## 4. Brief and action plan

Show the scope first as a numbered French list (from the brief), so the
human can reference items. Then the plan, written in the brief's Plan section, presented in French, in the shape of a
`/gm:ticket` brief without a ticket:

- **Objectif** — one or two sentences.
- **Critères d'acceptation** — numbered, each tied to its REQ; deduced ones
  marked « (inféré) ».
- **Modèle de données** — bundles, fields (machine name, type, cardinality,
  required), widgets, formatters, view modes, translatability (asymmetric
  paragraphs when multilingual).
- **Fichiers concernés** — config, templates, `includes/<entity>.inc`,
  services, CSS, JS, fixtures, tests.
- **Contrib avant sur-mesure** — for each custom PHP or JS piece, the
  contrib modules searched (stable D11 release), and whether each was
  adopted. Reject one only for a concrete reason (missing feature, CDC, RGAA
  or RGPD gap, D11 bug), tested when it is not obvious from its code.
- **Accessibilité dès la conception** — semantics, landmarks, heading levels,
  focus order, keyboard handling, ARIA strictly needed.
- **Contenu de démo** — the fixture cases (long, empty optional fields, min
  and max items, special characters, translation).
- **Stratégie de test** — for each acceptance criterion, the level that
  verifies it: PHPUnit unit (dependencies mocked, config rules asserted on
  the `config/sync` YAML; no Kernel test), E2E, axe, visual, or manual UAT
  (`testing.md`). When a decision defers the tests, list the ones this unit
  should ship in `.build/tests-backlog.md` (one block per unit), so they are
  not lost.

Wait for validation, then record the date in the Plan. **Auto mode**
(`mode: auto` in `state.md`): write the plan, show it, do not wait. **Step
mode** (`mode: step`): also pause before each of Steps 5 to 9, saying what
the step will do.

A unit with **no REQ of its own** (a media type, the editor configuration,
a shared card) takes its acceptance criteria from the REQs of the units it
serves, listed in its brief.

## 5. Branch

```bash
git fetch origin
git switch -c build/<id> origin/develop
```

**No stacking by default.** Only when a dependency is in an unmerged MR:
branch from that MR's branch instead, target it in the MR, and write
« Dépend de !X, à fusionner après » in the description. With several unmerged
dependencies on one cascade, branch from the **last** one of the cascade.

`make cex` showing drift this unit did not cause: never fold it into the
unit's commit. Revert it and tell the human.

## 6. Implementation

**`/gm:drupal`** (loaded since the plan) for the backend, and follow the
starter:

- the starter's `gm_*` modules are used, **never modified**: project code
  goes to `<project>_site` (services `<project>_site.*`);
- hooks are `#[Hook]` classes in `src/Hook` (preprocess included), nothing
  new in `.module`;
- the `Gm*` entity classes and `entityField()` for field access;
- `gm_router` slugs instead of any hard-coded id or path;
- the `gm_site` services (routes, settings, SEO) rather than new globals;
- theme hooks in `includes/<entity>.inc`, not in the `.theme` file;
- every method gets a docblock with one `@param` per parameter, `@return`
  unless `void`, `@throws` when an exception can escape; constructors too,
  promoted properties included. Only `{@inheritdoc}` and
  `Implements hook_…()` skip the tags. phpcs Drupal does not enforce it;
- config in `config/sync` through `make cex`, nothing edited by hand there
  except to remove noise the unit did not intend.

Front: Twig and Tailwind with the foundations tokens and components (from
their Contract), vanilla JS only when needed, as a Drupal behavior with
`once()`, declared in the theme's libraries and attached where used. Colours
the editor chooses go through the palette (`--block-*` properties), never a
raw value.

**Porting from the source site**: start from its bundle (fields, template,
behaviour), then rewrite it to the starter — foundations tokens instead of its
CSS, `Gm*` and `entityField()`, `includes/*.inc`, this project's machine
names from the brief. Keep what the CDC asks, drop the rest; the MR says what
was ported and what changed.

Add the unit's fixture `fixtures/<id>.yml` to `<project>_demo` (and its assets),
then `make demo unit=<id>`. Add the unit's tests (`tests/e2e/<id>.spec.ts`,
PHPUnit when logic was added) and its screenshot manifest
(`tests/screenshots/units/<id>.ts`).

A bug in a delivered unit found on the way: failing test first, then the fix,
one change at a time, three attempts max before going back to the root cause.

## 7. Self-verification

All of it, before the end validations:

```bash
make phpcs                                  # 0 errors, 0 warnings
make phpstan                                # [OK] No errors
make npm-build                              # no error
make cex && git status --short config/      # nothing left after the unit's commit
make cim                                    # then again: "There are no changes to import."
make cr
make drush c='watchdog:show --count=30'     # no PHP error or warning after rendering the demo pages
make cim && make demo && make test-all      # every delivered unit, not only this one
```

- **Multisite**: built on the driver site; then `make cim-all`,
  `make demo-all` and `make test-all` cover every site (`multisite.md`).
  Never `make cex` on another site than the driver.
- **No baseline, no ignore, no `phpcs:ignore`** added to make a count go down.
- A failing visual reference of another unit is a regression until proven
  otherwise. A reference is updated (`make test-e2e-update c='<spec>'`) only
  for an intended change, with « écart voulu » and the reason in the commit
  body.
- No arbitrary Tailwind value where a token exists (check in
  `design-tokens.md`).
- **Docblocks** of the diff complete (Step 6 rule), checked by hand:
  `git diff origin/develop...HEAD -- '*.php' '*.inc' '*.theme'`.
- **Cache metadata**: on a demo page, the response's `X-Drupal-Cache-Tags`
  (dev headers) carries the tags of the config and entities the unit renders
  (`config:<name>`, `taxonomy_term:<id>`…), and nothing is set on
  `$variables['page']` from a preprocess.
- **Default styles** match the charter text style recorded in the brief
  (family, size, weight, line height), not only the unit's own Contract.
- **No internal id** in the diff (`grep -nE '\b(REQ|D|G|P|T)-[0-9]+'`):
  code, comments, test names, fixtures, commit messages.
- **Visual comparison with Figma in Chrome** (`screenshots.md`): every
  breakpoint, every state (hover, focus, disabled, error, open), on the demo
  pages. Fix spacing, typography and colour gaps.
- A quick `curl` check of a page needs a browser `User-Agent`: the starter's
  `.htaccess` answers 403 to unknown bots.
- Visual references are **not** created at delivery: the spec keeps
  `ACCEPTED = false` until the PO or client accepts the unit (`testing.md`).

## 8. End validations — both, in this order

1. **`drupal-rgaa`** on the real rendering, with the unit id, its demo pages
   and the breakpoints.
2. **`/gm:review`** on the branch diff (`git diff origin/develop...HEAD`, or
   against the parent branch when stacked). Without `gm:review`, review the
   diff yourself for correctness, security (access, XSS in Twig `|raw`,
   untrusted input), cacheability (cache tags and contexts on custom render
   arrays), and the starter's conventions.

Fix every blocking point, re-run Step 7 and the validations it affects. Go
to Step 9 only with a clean verdict from both.

## 9. Delivery

1. **Captures**: `make screenshots unit=<id>`, then upload them
   (`screenshots.md`).
2. **UAT** in French, **local only** — the preprod is filled by the client,
   no content is created there and the UAT never points to it. One check
   per line, each with its **absolute local URL**: every demo page in every
   language, and the back-office pages to test (add, edit, translate forms,
   media library, terms). Give the same list in the end-of-unit summary,
   before the push question:

   ```markdown
   ## Recette (en local)

   Préalables : `git switch build/<id>`, `make cim`, `make demo`, `make npm-build`.
   Connexion : `make uli` (admin) ou `make drush c='user:login --name=demo-editor'`.

   - [ ] CDC §4.6 — https://<projet>.dev.localhost/fr/demo/paragraph-faq : cliquer une question → elle s'ouvre, l'autre se ferme.
   - [ ] CDC §4.6 — https://<projet>.dev.localhost/en/demo/paragraph-faq : même comportement sur la traduction.
   - [ ] CDC §4.6 — au clavier : Tab jusqu'à une question, Entrée → même comportement, focus visible.
   - [ ] Back-office (demo-editor) : https://<projet>.dev.localhost/fr/node/add/page → ajouter un bloc FAQ avec 2 questions → enregistré, rendu identique.
   ```

3. **Ask before pushing**, as its own question, never inside another
   choice. If the human prefers to wait, commit only, record « MR on
   request » in `state.md` and stop there.
   **`/gm:merge-request`**: Draft MR to `develop` (or to the parent branch
   when stacked). No ticket and **no chronogram reminder**: it is a build
   project. Description, in French: summary, CDC sections covered, gaps
   and decisions explained in plain words (no `REQ-`, `D-`, `G-` id: grep
   the text before posting), UAT, captures, results of phpcs, phpstan, `make test-all`,
   `drupal-rgaa` and the review; for an integration or a config under
   `config_ignore`, a « Prérequis de mise en production » section (accounts,
   keys, env variables, per environment and per site — done by the team,
   never by us). Without `gm:merge-request`: commit (no
   `Co-Authored-By` trailer), push, `glab mr create --draft`.
4. **`.build/`**: the unit row in `state.md` (`review`, branch, MR), the
   brief's Contract completed with what was actually built, new project-wide
   decisions in `decisions.md`. A stable convention discovered here goes to
   the project `CLAUDE.md` (in this MR), never progress.

Then end as the `drupal-build` orchestrator says: one line, `/clear`,
`/drupal-build`.

## Definition of done

- [ ] Every REQ of the unit is covered by an acceptance criterion, each
      criterion by a test level or a UAT line.
- [ ] phpcs, phpstan, build, `make test-all` green; `cex` clean, `cim`
      idempotent; no error in the logs.
- [ ] Compared with Figma at every breakpoint and state.
- [ ] `drupal-rgaa` and the review clean.
- [ ] Draft MR open with captures and UAT; never merged by us.
- [ ] Docblocks complete; no internal id outside `.build/`.
- [ ] Contract complete; `state.md` updated.
