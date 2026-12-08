# Changelog

All notable changes to this plugin are documented here.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and the project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

What each bump means for a **skill pack**:

- **MAJOR** — a skill is removed or renamed, or a procedure changes in a way
  that invalidates a migration already in progress.
- **MINOR** — a new skill, or new capability in an existing one.
- **PATCH** — corrections, clarifications, new failure modes documented; no
  change to what a skill is for.

## [Unreleased]

## [2.5.0] — 2026-12-08

`drupal-rgaa` aligned with the agency quality checklist.

### Changed

- `drupal-rgaa`: aligned with the agency quality checklist (« Checklist
  qualité GM v2 », rows tagged Drupal): one table per sub-category maps each
  CQ row to its RGAA 4.1.2 criteria and its test; states to check (open
  disclosures, modals, form errors, AJAX, after consent); console probes and
  code greps from the fiches; Drupal pitfalls; zero axe violation outside
  contrast; content and screen reader points listed for a human instead of
  judged. The call contract is unchanged (CQ ref added in the criterion
  cell, « À valider par un humain » list appended).

## [2.4.0] — 2026-12-02

Field feedback from the unit loop (media, paragraph blocks, review threads).

### Added

- `drupal-build-unit`: Step 1 reads the cited CDC sections with their images
  (MHTML re-extracted) and Steps 4, 6 and 7 re-read them first; Step 2
  confronts every Figma instance of the block found in the phase 0
  inventories, saves the design contexts it takes values from, and takes
  default styles from the charter text style.
- `drupal-build-unit`: self-checks for complete docblocks, the response's
  `X-Drupal-Cache-Tags`, the charter style and internal ids in the diff; UAT
  lines with absolute local URLs (every language, back office); a
  `tests-backlog.md` when a decision defers tests.
- `drupal-build`: contrib before custom (unit plan lists the modules checked);
  internal ids (`REQ-`, `D-`, `G-`, `P-`, `T-`) never leave `.build/`;
  `#[Hook]` classes instead of `.module`; glab discussion resolve and
  `rebase --update-refs` pitfalls.

### Changed

- Project code goes to `<project>_site` and the demo module is
  `<project>_demo`: the starter's `gm_*` modules stay as shipped.
- PHPUnit is unit only (services mocked, config rules asserted on the
  `config/sync` YAML), with coverage on merge requests (CI job with pcov and
  Cobertura, `make test-coverage`); the demo generator test is a unit test.
- `/gm:drupal` loaded before any code of a unit, not only for backend work.

### Removed

- `/gm:archi-c4` milestones (orchestrator routing, `state.md` section,
  build memory).

## [2.3.0] — 2026-11-06

Field feedback from a first full run (intake, foundations, first unit).

### Added

- `drupal-build`: statuses `blocked` (from a `Pending` section in
  `state.md`) and `pushed` (MR on request); `step` mode, a pause before every
  step; a full plan view by dependency waves; the chosen unit's scope as a
  numbered list; a rule to downgrade a pending item after an interim answer.
- `drupal-build-intake`: `scripts/mht2txt.py` splits a Confluence or Word
  MHTML export into markdown and its images; `figma-inventory.py --blocks`
  identifies default-named blocks (y offset, size, instances, first texts),
  and `--texts` groups by direct child.
- `drupal-build-foundations`: an optional stacked split (tokens → components
  → style guide → tests), a component cross-check table against REQs and
  mockup instances, a preview recipe before `/styleguide` exists.

### Changed

- `drupal-build`: push and MR are always their own question; Step 0 handles
  a non-integration branch, unrelated uncommitted changes, `glab` missing and
  GitLab retargeting stacked MRs by itself.
- `drupal-build-intake`: pages are never dropped on their name (an archive
  may hold the only frames of a breakpoint); each Figma dump is copied to
  `raw/` at once; variables read on a page frame too; unbound fills listed by
  default; orphan style guide components flagged; points the CDC already
  settles listed apart, with quotes; multisite follow-ups asked in one round;
  open questions persisted in `state.md`; source-site triage table.
- `drupal-build-unit`: `/gm:drupal` loaded at plan time for backend units.
- `testing.md`: visual references frozen only after PO/client acceptance
  (`ACCEPTED` flag); PHPUnit CI job only when the pipeline runs on MRs.

### Fixed

- `demo-content.md`: phpstan level 5 errors in the generator, wrong `Yaml`
  class, token parsing of `--font-weight-*` and `--text-*--line-height`,
  pager page numbers renumbered by Twig `merge`; adds the form-states
  `FormBase`, an `h1`, the inverted context and the `authenticated` partial
  split.
- `testing.md`: PHPUnit fatal at shutdown under Xdebug `develop`
  (`XDEBUG_MODE=off`), CORS error from the Vite dev host, sticky elements in
  element captures (`hideFloating`), silent pass of a broken Tab loop.
- `screenshots.md`: `require()` fails in an ES module project.
- `design-tokens.md`: named spacing tokens shadow `max-w-*` sizes.

## [2.2.0] — 2026-11-03

### Added

- `drupal-build`: orchestrator for building a Drupal site from a
  specification document (CDC) and a Figma mockup. Stateless and re-entrant:
  reads `.build/state.md`, recomputes statuses from git and `glab`, offers the
  units whose dependencies are met (optional auto mode for simple ones),
  rebases stacked units once their parent lands, proposes `/gm:archi-c4` at
  milestones. One unit per conversation. References: `build-memory.md` (the
  split `.build/` memory and its loading rules), `demo-content.md` (the
  local-only `gm_demo` module, its fixtures, Drush commands and locks),
  `testing.md` (PHPUnit, Playwright service, axe, visual regression, Make
  targets, CI), `screenshots.md` (Chrome for the Figma comparison, Playwright
  for the MR captures, GitLab uploads); templates for every `.build/` file.
- `drupal-build-intake`: phase 0 — full CDC reading and Figma inventory,
  `REQ-xxx` matrix, gap analysis, one round of blocking questions, build plan
  with dependency graph, `.build/` creation. No code.
- `drupal-build-foundations`: phase 1 — style guide to `@theme` tokens with an
  AA contrast report, base components in every state, editor styles,
  `gm_demo` with `/styleguide`, test tooling. Reference `design-tokens.md`.
- `drupal-build-unit`: the per-unit loop (scoping, Figma by node id, gaps,
  brief, branch, implementation, self-verification on every delivered unit,
  RGAA, review, captures, local UAT, Draft MR). One reference per category.
- `drupal-rgaa`: RGAA check with a frozen call contract; initial version
  applies the RGAA 4.1 criteria per component category.
- `drupal-build` family, after a dry run against a real CDC:
  - intake reads MHTML exports (Confluence / Word "web page") and their
    embedded mockup captures, flags inconsistencies inside the CDC, pending
    dated changes and browser targets older than Tailwind 4's baseline, and
    asks up front about multisite, client-customisable colours and a source
    site to port blocks from; the build always starts from the starter;
  - multisite reference (`multisite.md`): one codebase and theme, one database
    per site, `config_ignore`, per-site fixtures, tests and captures;
  - palette model in `design-tokens.md`: `palette` terms with a colour picker,
    CSS custom properties with Figma fallbacks, per-block colours through
    `--block-*` properties, contrast owned by a recorded decision;
  - new unit categories `media` (media types, pictograms, button field,
    CKEditor features) and `integration` (one third-party service per unit,
    secrets in env, production prerequisites in the MR);
  - oversized units split into sub-units; paragraph → paragraph dependencies
    and containers that accept any block;
  - Playwright blocks external hosts by default; the demo generator handles
    config entities (kept out of `config/sync` by the dev split) and per-site
    fixtures.
- `drupal-build` family, after a dry run against a real Figma file:
  - `drupal-build-intake/scripts/figma-inventory.py`: Figma metadata dumps
    (often over 100k characters) are never read raw; the script turns them
    into a short page inventory and prints documentation frames as tables;
  - a breakpoint or state the design does not draw is built in its simplest
    functional version, without a question; incomplete or inconsistent design
    (missing font files, missing components, documentation vs variables,
    validation status, design accessibility checklist) is asked case by case
    in the intake;
  - assets exported as SVG into the theme sources for the sprite build;
  - the header search only when the CDC asks; `drupal-rgaa` on RGAA 4.1.2.

## [2.1.1] — 2026-10-27

### Changed

- `lando-to-docker`: no `docker/node/Dockerfile` unless the imagemin toolchain
  is needed. A `FROM` + `WORKDIR`-only file duplicated the compose
  `working_dir`; the `node` service now uses `image: node:<LTS>-alpine`
  directly. The image-versions report points at the compose file.
- `gulp-to-vite`: once imagemin is gone, delete a `FROM` + `WORKDIR`-only node
  Dockerfile and switch the service to `image:`; the in-container verify build
  runs on `node:<LTS>-alpine` instead of a locally built `<project>-node` image.

## [2.1.0] — 2026-10-20

### Added

- `drupal-scaffold`: puts the scaffold files back under
  `drupal/core-composer-scaffold`. Every output is untracked and gitignored, and
  project changes move to `scaffold/*-prepend.txt` / `*-append.txt` or a full
  replacement. Each long-lived branch is diffed against the stock file of its own
  core version, and the merges that change a scaffold file without conflicting
  are listed. The skill checks that CI artifacts and the deploy regenerate the
  files (`--no-scripts` still scaffolds). Reference `htaccess.md` lists the
  position-independent directives, the generic force-www to restrict to the prod
  host, and the duplicate front controller that bypasses the hidden-path rule. It
  also gives a `preprod-auth` GitLab CI job that replaces a committed `.htpasswd`.
- `lando-to-docker`: Step 1 resolves every image tag at migration time
  (`references/image-versions.md`) instead of copying the baseline. Dev-only
  tools take their newest release; PHP, Node and the database take the newest
  LTS / supported version that production and the CI image also run. The MR
  carries an Image / File / Status / Newer version table.
- `php-docker-upgrade`: step 0 decides whether a bump is needed at all. It looks
  at the current image, the project and framework constraints, the support
  cycles, the CI image and the production runtime, and never runs local ahead
  of production.
- `d11`: step 2 lets `php-docker-upgrade` pick the PHP target (8.4 is the floor)
  and refreshes the other images in the same MR (Node Active LTS, CI image to
  match). Step 6 gains "Security and freshness": the advisory block is restored,
  `composer audit` must be clean on the day the MR ships, and the front audit
  and image check are re-run. When `gm:security` is available, `d11` delegates
  the check to it. Its package updates go into the MR; larger fixes are listed as
  follow-ups.
- `gulp-to-vite`: images go through `sharp` + `svgo` (new `vite-images` plugin,
  tested on `node:24-alpine` / arm64) instead of `imagemin-*`, and `tinyglobby`
  replaces `fast-glob`. The imagemin chain (`bin-build` → `decompress`, `got`…)
  and `fast-glob` → `braces` carry critical advisories with no fix. Every
  devDependency is installed at its latest version. Node is the current Active
  LTS (24) in the node image, `engines` and the CI image. Verification adds
  `npm audit` and an image size and list check.
- `gulp-to-vite`: lessons from the first run of the above. `sass` from 1.92.0
  rewrites `mixed-decls` output (cascade reorder): snapshot and compare the
  outputs, and pin `~1.91.0` until `sass-migrator` has fixed the source. npm 11
  `allowScripts` (approve esbuild, deny `node-gyp` rebuilds). `>` in a `make`
  argument is a shell redirection.
- `sass-migrator`: the mixed-decls step is the gate for bumping `sass` past 1.91.

### Changed

- `lando-to-docker`: the node image is `node:24-alpine` (Active LTS); the
  toolchain form only serves legacy imagemin builds.
- `lando-to-docker`: baseline tags refreshed (`adminer:6.1.2`,
  `axllent/mailpit:v1.31.6`, `redis:8-alpine`).

## [2.0.4] — 2026-10-16

### Changed

- `d11`: production prerequisites are never checked on the servers. Step 0
  forbids SSH into preprod/prod and asking the user for server access; the
  database and PHP 8.4 requirements only go into the MRs' "Production actions".
  The uninstall-hook reference no longer confirms installed modules on the
  servers: the integration branch's `core.extension.yml` is the only source.

## [2.0.3] — 2026-10-12

### Changed

- `d11`: lessons from the Project A review. Step 0 checks the production
  prerequisites read-only (database version, PHP 8.4 on the web runtime, not
  only the CLI). Step 2 keeps `require.php` untouched (raised in step 6) and its
  MR lists the server-side actions (FPM/vhost, crontabs, `sid_length`) and says
  it does not ship before step 4.
- `d11`: step 6 documents config changes made by `updb` that `cim` reverts on
  deploy when `config/sync` or a split patch keeps the old shape
  (`system.performance` `gzip` → `compress`), language overrides left
  "Only in DB", and the deploy recipe pitfalls on a core bump (`cr` before
  `updatedb`, maintenance left before publish).
- `d11`: purge hooks also clear runtime data (state, `update_fetch_task`,
  `uc-progress`, locale tracking, Ultimate Cron logs), with discovery queries
  and checks on the replayed dump; the Honeypot replay guards a missing module.

## [2.0.2] — 2026-10-08

### Changed

- `d11`: uninstall hooks rewritten after a review on Project F. No hook for a
  module absent from the integration branch's `core.extension.yml`; two
  deploys with `uninstall($modules, FALSE)` when the code can stay; otherwise
  an explicit purge naming every module, config object (dependents such as
  `ultimate_cron.job.*` included) and table (cache bins), replacing the
  generic prefix-matching helper and its post-update cleanup.
- `d11`: verifying on a pre-removal dump documents the `make db-import`
  failure under the new core, the table prefix in `drush sqlq`, and the
  post-deploy checks.

## [2.0.1] — 2026-10-07

### Changed

- `php-standards`, `phpcbf`, `phpcs`, `phpstan`: hard rule against calling the
  Agent or Workflow tool during a pass; a phpcs run had spawned 6 subagents
  and exhausted the user's quota.

## [2.0.0] — 2026-10-07

### Changed

- **Breaking:** `phpcs-standards` is split into an orchestrator, `php-standards`,
  and three pass skills, `phpcbf`, `phpcs` and `phpstan`, one commit each.
  Each pass runs in its own conversation and ends by proposing `/clear` then
  `/php-standards`, so the loop never runs on a large context. A campaign
  started with `phpcs-standards` resumes with `/php-standards`: it reads the
  existing commits and `phpcs.xml`.
- The references moved with their pass: `phpcbf-unblocking.md` → `phpcbf`,
  `risky-sniffs-uat.md` → `phpcs`, `phpstan.md` → `phpstan`;
  `ci-pipelines.md` and `verification.md` stay in `php-standards`.
- The CI jobs are amended into the last QA commit instead of being part of
  the phpstan commit, so they also work when PHPStan is not run.

### Added

- `php-standards`: the campaign state lives in the repo, not in the
  conversation — standard and severity in `phpcs.xml` (errors only now sets
  `warning-severity` to 0 instead of passing `-n` everywhere), the answers,
  baselines, the pass in progress and the uncommitted UAT lines in
  `.git/php-standards.md`, and the final counts and UAT lines in the commit
  bodies, from which the MR's `### UAT manuelle` and `## Vérification` are
  rebuilt.
- `php-standards`: a routing step that detects which passes are committed or
  interrupted and invokes the next one.
- `phpcs` / `phpstan`: a pass interrupted by a `/clear` resumes from the
  working tree and the pending UAT lines in the notes file.

## [1.5.0] — 2026-10-07

### Added

- `phpcs-standards`: a Rector pass (`references/phpstan.md` §5.1, `make rector`)
  writes the type declarations PHPStan asks for before the hand fixes, with a
  `rector.php` template that leaves `.install` files out.
- `phpcs-standards`: a token-budget section — start from a clean conversation,
  no subagent per module, summary/source reports and `git diff --stat` only,
  one re-run per category. A Project A run that chained the D11 campaign
  and this skill in one conversation reached 830 turns on a 560k context.

### Changed

- `phpcs-standards`: exactly three commits — phpcbf output (with the phpcs
  tooling), the hand phpcs fixes, the Rector + PHPStan fixes (with
  `phpstan.neon`, `rector.php` and the CI files) — instead of a tooling commit
  plus one or two commits per module. The work runs over the whole tree, one
  sniff / error shape at a time; risky fixes stay UAT'd, with each UAT line
  naming the file and the change.
- `phpcs-standards`: PHP-CS-Fixer is a non-goal (no Drupal rule set, its
  output is rewritten back by phpcbf).

## [1.4.0] — 2026-10-06

### Added

- `sass-migrator`: order-aware verification. `strict.mjs` requires the same
  rule sequence and declarations and flags reordered interacting properties
  (shorthand/longhand, `font`/`line-height`, `inset`/sides), which the
  last-wins `cssdiff.mjs` cannot see. The harness also gains `compile.mjs`
  (every entrypoint, all warnings tallied by type with `verbose: true`),
  `culprits.mjs` (mixed-decls sites by causing include) and `hook.mjs`.
- `sass-migrator`: the `@content` slot for mixins that emit declarations and
  nested rules, so callers that override one of their properties keep the
  original cascade order.
- `sass-migrator`: new failure modes from the Project A run — nested
  `@import` turned into `meta.load-css()` (extends do not reach it), mixins
  defined twice across files (pre-scan included), lost contextual `@extend`
  cross-products, migrator-unnamespaced default arguments, `max()` shims
  bound to an unrelated module, the `if-function` migrator on an older Sass
  pin, and zsh word-splitting of the entrypoint list.

### Changed

- `sass-migrator`: `& {}` is no longer recommended for mixed-decls
  collisions. It lands after the mixin's `@media` and overrides it at that
  breakpoint.
- `sass-migrator`: a `MISSING RULE` is no longer assumed benign. A
  `<context> <extender>` mirroring a `<context> .target` override is a lost
  contextual override.
- `sass-migrator`: `reorder.mjs` only carries plain declarations (an
  `@include` in the run could emit nested rules), and both CSS parsers keep
  a last declaration written without `;`.

## [1.3.2] — 2026-10-05

### Changed

- `phpcs-standards`: the template `phpstan.neon` ignores
  `offsetAccess.nonOffsetAccessible`. Nested offset reads on render arrays
  and hook parameters no longer get an inline `@var array{…}` that only
  restates the Drupal structure; a `@var` or a guard is still owed where
  the value feeds a typed function, a `foreach` or a method call. Projects
  set up with 1.3.0 or 1.3.1 get a one-pass cleanup procedure.

## [1.3.1] — 2026-10-05

### Changed

- `phpcs-standards`: the CI QA jobs now reuse the existing composer job
  (without `--no-dev`) when the server rebuilds `vendor/` with
  `composer install --no-dev`, which is the agency's Deployer default. A
  separate `composer_qa` install is kept only for pipelines whose CI
  `vendor/` ships. The contrib directories are excluded from the deploy
  upload in that case.

## [1.3.0] — 2026-10-05

### Added

- **`phpcs-standards`** now covers PHPStan as well as phpcs. Step 0 asks for the
  level. `references/phpstan.md` has the dependencies, a `phpstan.neon`
  template and the fix catalogue for level `max` on Drupal code (typed hooks,
  inline `@var` array shapes, `instanceof` / `is_array()` guards, `.install`
  files annotated only), with which fixes change runtime behaviour and need a
  UAT line. It also covers the conflicts with DrupalPractice.
- **`phpcs-standards`** can add the phpcs and phpstan GitLab CI jobs with their
  SonarQube report converters (`references/ci-pipelines.md`). That includes a
  separate `composer_qa` install, because the deploy install is `--no-dev`,
  the Deployer excludes for the QA files, and an optional scanner job. Step 0
  asks for the branches, report-only vs gating, and Sonar now or later.

### Documented

- The agency `phpstan.neon` ignore patterns for hooks were written for
  PHPStan 1 ("no typehint specified"). Under PHPStan 2 they match nothing,
  and `reportUnmatchedIgnoredErrors: false` hides that.
- The template jobs run the tools with `|| true`, so they never fail on a
  violation. `sonar-project.properties` without a scanner job sends nothing to
  SonarQube. A scanner job in the same stage as the QA jobs never receives
  their reports.
- Makefile targets that read `ARGS=` silently drop `c='…'`.

## [1.2.1] — 2026-09-30

### Fixed

Every item below was a finding in the review of the Project C migration MRs
(Lando → Docker, Gulp → Vite) and traced back to a template in these skills.

- **`lando-to-docker`** — `xdebug.ini` was mounted over
  `docker-php-ext-xdebug.ini`, replacing the `zend_extension` line written by
  `install-php-extensions`: Xdebug never loaded. Now mounted as
  `zz-xdebug.ini`, and the php service always carries
  `extra_hosts: host.docker.internal:host-gateway` (Linux hosts).
- **`lando-to-docker`** — `make db-import` tested `-n` before `sql-drop`, so a
  typo in the path wiped the local DB. Now `test -f`.
- **`lando-to-docker`** — `make init` regenerated `HASH_SALT` on every run
  (invalidating sessions and `uli` links). Now generated only when empty, with a
  portable `sed -i.bak` instead of the uname branch; `init` no longer runs `up`
  twice.
- **`lando-to-docker`** — the catch-all `%:` no-op swallowed mistyped targets
  (`make updv` exited 0). It now only swallows the positional words.
- **`lando-to-docker`** — Mailpit was documented as catching all mail while the
  transport lives in the imported DB, so local sends went through the real
  transport. `drupal-glue.md` now overrides every symfony_mailer transport (and
  covers the smtp module / `php_mail`), and the verification requires a real
  send observed in Mailpit.
- **`lando-to-docker`** — the extension installer is pinned instead of
  `releases/latest`; redundant `build-essential` and the entrypoint DB wait
  loop (duplicate of `service_healthy`) removed; `error_reporting = E_ALL` in
  dev; the mysql driver namespace is `Drupal\mysql\Driver\Database\mysql`.
- **`lando-to-docker`** / **`gulp-to-vite`** — the Vite dev server shipped with
  `cors: true`, `root: 'web'` and a port published on `0.0.0.0`: the raw
  docroot (`settings.php`, `.env`) was readable from the LAN and from any
  visited site. CORS is now limited to `HOME_URL`, `server.fs.deny` covers
  PHP/YAML/env files, and Option B publishes no port (Option A binds
  `127.0.0.1`). `watch.ignored` now excludes core and contrib.
- **`gulp-to-vite`** — the manifest fallback became dead code once the manifest
  was retired, and docs/`CLAUDE.md` kept claiming a "top-level globals"
  invariant the IIFE had removed. `vendor-libs-to-libraries.md` now requires
  removing both in the same diff.
- **`gulp-to-vite`** — a sharp variant of the images plugin with lossless PNG
  (never `palette: true`, which quantises to 256 colours); the sprite plugin
  skips icons without a `viewBox` instead of writing `viewBox="undefined"`; the
  sass plugin no longer silences `legacy-js-api`, which `compile()` never emits.
- **`lando-to-docker`** / **`gulp-to-vite`** — Verify steps now test the failure
  paths above (mistyped target, missing dump, `init` twice, `php -m`, dev-server
  exposure, image quantisation, stale docs) and the house coding rules (return
  types, JSDoc) before the MR.

## [1.2.0] — 2026-09-09

### Added

- **`gulp-to-vite`** — `references/vendor-libs-to-libraries.md`, the follow-up
  that retires a root concat manifest (`site.json`'s `jsFiles`) in favour of real
  `*.libraries.yml` entries served from the theme's own `node_modules`. It covers
  the second `package.json` the theme needs — library paths resolve relative to
  the defining extension, so the repo-root `node_modules` is unreachable — load
  order coming from `weight` rather than YAML order and verified against the
  served HTML, and the deployment rule that hinges on one character: an
  unanchored `--exclude=node_modules` also skips the theme's copy and 404s every
  library in production, with the `rsync --dry-run` commands that prove it.
- **`gulp-to-vite`** — the jQuery `noConflict` trap. Dropping a theme's bundled
  jQuery for `core/jquery` looks like a free win because it removes a real double
  load, but core runs `jQuery.noConflict()` in `core/misc/drupal.init.js` and
  deletes `window.$`, which the bundled copy was re-creating afterwards. That side
  effect is load-bearing; removing it throws `$ is not a function` on the first
  line of the theme bundle. Includes the three pre-flight greps to run before
  wrapping the file in `(function ($) { … })(jQuery)`, since the wrapper also
  scopes every top-level name.
- **`gulp-to-vite`** — what the approach exposes and what it costs, both stated
  up front: a theme's `node_modules` sits inside the docroot, so npm metadata
  becomes publicly readable (`package.json`, READMEs and `.map` files all answer
  200) and lets anyone enumerate library versions against known CVEs — Drupal's
  `.htaccess` blocks `composer.json`, not `package.json`, so the rule is added —
  and 8.1 MB / 511 files for five libraries, 3.2 MB of it a jQuery pulled in
  transitively and never served.
- **`gulp-to-vite`** — step 1 now classifies the two classic-JS shapes, because
  per-file copy and concat manifest need different plugins, and tells you to give
  the concat plugin a fallback so deleting the manifest later is a no-op.
- **`gulp-to-vite`** — two new gotchas: a plugin that writes the file type it
  watches rebuilds forever, since the Arch B outputs live inside Vite's root, so
  `server.watch.ignored` must exclude them *and* each plugin must ignore its own
  output; and `ps | grep -c` self-matches and reports a live dev server as dead,
  which is how you end up handing the user a `Port already in use`.

## [1.1.0] — 2026-09-02

### Added

- **`jquery-4-migration`** — a **compatibility gate** that must be walked before
  any polyfill is written. The npm registry is not the source of truth: a
  package frozen for years there can have a live repository whose jQuery-4 fix
  ships as a git tag only, so the skill now walks registry → tags/releases →
  default-branch HEAD → active forks, audits the candidate file itself with the
  token scan instead of trusting its changelog, and requires the "no compatible
  version exists" verdict to be written into the merge request with its evidence.
- **`jquery-4-migration`** — how to vendor a library from a git tag: why the
  asset stays first-party rather than served from a CDN (privacy, aggregation,
  cache partitioning, mutable refs), pinning to a tag or commit SHA, the
  provenance header every vendored file carries, diffing the current copy
  against its own upstream release to detect a local patch before swapping, and
  updating every shipped copy including an unreferenced minified twin.

### Fixed

- **`jquery-4-migration`** said `$.isEmptyObject` and `$.proxy` were "still
  present but watch for removal", which read as a reason to shim them. They are
  shipped by jQuery 4.0.0 — `$.proxy` deprecated, not removed — alongside
  `$.uniqueSort`. A library calling only these needs no shim at all.

## [1.0.1] — 2026-09-02

### Fixed

- **Installation instructions** assumed a local clone (`/plugin marketplace add
  ./`), which is the contributor path, not the user path. The README now leads
  with `/plugin marketplace add JMAILLY/claude-migration-skills` and keeps the
  `directory`-source clone as a separate "working on the skills" section.
- **`phpcs-standards`** said the manual-UAT entries go in the MR "in French".
  They go in whatever language the team writes its merge requests in; the
  French examples are labelled as such.

## [1.0.0] — 2026-09-02

First public release. Eight skills for migrating and modernizing web projects
that are Dockerized and driven by a `Makefile`.

### Added

- **`lando-to-docker`** (Drupal) — local dev from Lando to Docker Compose + a
  `Makefile`: Traefik on `*.dev.localhost`, PHP-FPM + Apache, MariaDB, Redis,
  Adminer, Mailpit. Single-site and multisite. Produces the `Makefile` the rest
  of the pack depends on.
- **`d11`** (Drupal) — orchestrator for the Drupal 10 → 11 upgrade: the safe
  step order, cascading branches with one Draft MR per step, module cleanup with
  deployable uninstall update hooks, contrib bump, core bump and apply.
- **`php-deprecations-audit`** (Drupal) — deprecated-API audit and fixes with
  `upgrade_status`, `drupal-rector` and PHPStan, looped until zero. Must run
  while core is still on the old major.
- **`gulp-to-vite`** (Drupal theme) — Gulp → Vite build migration that leaves
  `*.libraries.yml` untouched, with the dev HMR wiring and the Drupal/Apache
  caching layers that have to be off for HMR to work.
- **`jquery-4-migration`** (Drupal theme) — jQuery 3 → 4: removed APIs, native
  replacements, and a scoped local polyfill for third-party libraries that are
  not ready.
- **`phpcs-standards`** (any PHP framework) — PHP_CodeSniffer setup or
  verification, then a zero-violation pass over the custom code. Asks which
  standard (Drupal + DrupalPractice, or PSR-12) and which severity; works around
  phpcbf's silent `FAILED TO FIX`; records every behaviour-changing fix as a
  manual UAT step in the merge request.
- **`php-docker-upgrade`** (any PHP framework) — PHP version bump of the
  containers, target version as a parameter, plus the Composer platform pin.
- **`sass-migrator`** (any stack) — migration off deprecated Dart Sass syntax
  with a harness that proves the compiled CSS is byte-identical.

[Unreleased]: https://github.com/JMAILLY/claude-migration-skills/compare/v2.5.0...HEAD
[2.5.0]: https://github.com/JMAILLY/claude-migration-skills/compare/v2.4.0...v2.5.0
[2.4.0]: https://github.com/JMAILLY/claude-migration-skills/compare/v2.3.0...v2.4.0
[2.3.0]: https://github.com/JMAILLY/claude-migration-skills/compare/v2.2.0...v2.3.0
[2.2.0]: https://github.com/JMAILLY/claude-migration-skills/compare/v2.1.1...v2.2.0
[2.1.1]: https://github.com/JMAILLY/claude-migration-skills/compare/v2.1.0...v2.1.1
[2.1.0]: https://github.com/JMAILLY/claude-migration-skills/compare/v2.0.4...v2.1.0
[2.0.4]: https://github.com/JMAILLY/claude-migration-skills/compare/v2.0.3...v2.0.4
[2.0.3]: https://github.com/JMAILLY/claude-migration-skills/compare/v2.0.2...v2.0.3
[2.0.2]: https://github.com/JMAILLY/claude-migration-skills/compare/v2.0.1...v2.0.2
[2.0.1]: https://github.com/JMAILLY/claude-migration-skills/compare/v2.0.0...v2.0.1
[2.0.0]: https://github.com/JMAILLY/claude-migration-skills/compare/v1.5.0...v2.0.0
[1.5.0]: https://github.com/JMAILLY/claude-migration-skills/compare/v1.4.0...v1.5.0
[1.4.0]: https://github.com/JMAILLY/claude-migration-skills/compare/v1.3.2...v1.4.0
[1.3.2]: https://github.com/JMAILLY/claude-migration-skills/compare/v1.3.1...v1.3.2
[1.3.1]: https://github.com/JMAILLY/claude-migration-skills/compare/v1.3.0...v1.3.1
[1.3.0]: https://github.com/JMAILLY/claude-migration-skills/compare/v1.2.1...v1.3.0
[1.2.1]: https://github.com/JMAILLY/claude-migration-skills/compare/v1.2.0...v1.2.1
[1.2.0]: https://github.com/JMAILLY/claude-migration-skills/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/JMAILLY/claude-migration-skills/compare/v1.0.1...v1.1.0
[1.0.1]: https://github.com/JMAILLY/claude-migration-skills/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/JMAILLY/claude-migration-skills/releases/tag/v1.0.0
