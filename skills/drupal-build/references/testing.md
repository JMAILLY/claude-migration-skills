# Testing — levels, setup, templates

## What `/gm:ticket` brings, reused here

- **Explicit acceptance criteria**, each tied to a `REQ-xxx`. A criterion
  deduced rather than read in the CDC is marked « (inféré) ».
- **Bug discipline.** A bug found during the build (regression of a delivered
  unit, wrong behaviour) gets a **failing test that reproduces it first**, then
  one change at a time, with the three-attempt rule: after three failed fixes,
  stop and go back to the root cause (`shared/root-cause.md` of the GM plugin
  when installed).

## Levels

| Level | Tool | Tests | Write it |
|---|---|---|---|
| Unit | PHPUnit `UnitTestCase` | The project's PHP (`<project>_site`, `<project>_demo`, theme includes): services with their dependencies mocked, hook classes and preprocess called directly, computations, the demo generator (idempotent generate, exact purge). Config rules the CDC imposes (translatability, allowed extensions, permissions, allowed paragraph types) asserted on the `config/sync` YAML. | As soon as a unit adds PHP logic or a config rule |
| E2E | Playwright | Per demo page and breakpoint: status 200, no console error, key elements present, interactions (mobile menu, accordion, carousel, form), keyboard navigation. | Always, at least one test per unit |
| Automatic a11y | `@axe-core/playwright` | Automatically detectable WCAG rules on every demo page. Complements `drupal-rgaa`, never replaces it. | Always |
| Visual regression | Playwright `toHaveScreenshot` | Reference captures per demo page, per breakpoint, and of `/styleguide`. Protects the delivered units. | Spec always; references only once the PO/client accepted the unit (below) |
| Manual UAT | MR description | Mockup fidelity, back-office editing, UX feel. | Always |

**Unit tests only**: no Kernel or Functional test. They are slow and mostly
test Drupal itself. Logic that would need one moves into a service whose
dependencies can be mocked.

**No test for the mere existence of config** (a field exists, a paragraph
type exists): `make cim` and the E2E tests already cover it. A rule on that
config is tested on the YAML.

The plan of each unit maps **every acceptance criterion to the level that
verifies it** (unit Step 4).

## Setup — in the foundations MR

The starter ships `drupal/core-dev` but no `phpunit.xml`, no Playwright and no
test target. All of it is created once, in `build/foundations`.

### PHPUnit

No test database: the suite is unit only. `phpunit.xml` at the root, with the
`<source>` the coverage measures:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<phpunit xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:noNamespaceSchemaLocation="vendor/phpunit/phpunit/phpunit.xsd"
         bootstrap="web/core/tests/bootstrap.php"
         colors="true"
         cacheResult="false"
         failOnWarning="true"
         beStrictAboutOutputDuringTests="true">
  <php>
    <ini name="error_reporting" value="32767"/>
    <ini name="memory_limit" value="-1"/>
    <env name="SYMFONY_DEPRECATIONS_HELPER" value="disabled"/>
  </php>
  <testsuites>
    <testsuite name="unit">
      <directory>web/modules/custom/*/tests/src/Unit</directory>
      <directory>web/themes/custom/*/tests/src/Unit</directory>
    </testsuite>
  </testsuites>
  <source>
    <include>
      <directory>web/modules/custom/*/src</directory>
      <directory suffix=".module">web/modules/custom/*</directory>
      <directory suffix=".inc">web/themes/custom/*/includes</directory>
      <directory suffix=".theme">web/themes/custom/*</directory>
    </include>
  </source>
</phpunit>
```

Config rules read the exported YAML through a test trait of the project
module (`tests/src/Traits/ConfigSyncTrait.php`):

```php
protected function syncConfig(string $name): array {
  $file = dirname($this->root) . "/config/sync/$name.yml";
  $this->assertFileExists($file);
  return Yaml::decode((string) file_get_contents($file));
}
```

`Drupal\Component\Serialization\Yaml`, not the `Core` one (unknown to
phpstan without a container).

Exclude `phpunit.xml`, `tests/` and `qa-reports/` from the deploy upload
(`references/demo-content.md`, lock 2); `qa-reports/` goes to `.gitignore`.

### Playwright service

Official image, in a Compose **profile** so `make up` never starts it. The
image tag and the `@playwright/test` version are **the same exact version**,
pinned in both places: a mismatch fails at launch, a floating tag changes the
reference captures.

```yaml
  playwright:
    image: mcr.microsoft.com/playwright:v1.56.1-noble
    profiles: [e2e]
    working_dir: /var/www/html
    volumes:
      - ./:/var/www/html
    environment:
      BASE_URL: https://${COMPOSE_PROJECT_NAME}.dev.localhost
      E2E_PROXY_HOST: ${E2E_PROXY_HOST:-traefik}
    ipc: host
    networks:
      - traefik-public
```

Pick the current Playwright release at setup time, never the example above.

**Chromium resolves every `*.localhost` name to loopback by itself**,
ignoring DNS, `/etc/hosts` and `extra_hosts`: inside the container that is the
container, not Traefik. The config maps the site's name to the Traefik
container on the shared network with `--host-resolver-rules`. Find its name
with `docker ps --filter network=traefik-public` and set `E2E_PROXY_HOST` in
`.env` when it is not `traefik`. Prove it on setup: the first test must reach
the site, not a connection refused.

`package.json` (the starter lists everything under `dependencies`; follow the
file's convention):

```json
"@playwright/test": "1.56.1",
"@axe-core/playwright": "4.11.0"
```

Install through `make npm-install`; the browsers come from the image.

`playwright.config.ts` at the root. The projects are **the breakpoints from
`.build/state.md`**:

```ts
import { defineConfig, devices } from '@playwright/test';

const breakpoints = { mobile: 375, tablet: 768, desktop: 1440 };

export default defineConfig({
  testDir: 'tests/e2e',
  fullyParallel: true,
  retries: 0,
  reporter: [['list']],
  expect: {
    toHaveScreenshot: { maxDiffPixelRatio: 0.001, animations: 'disabled', caret: 'hide' },
  },
  use: {
    baseURL: process.env.BASE_URL,
    ignoreHTTPSErrors: true,
    launchOptions: {
      args: [`--host-resolver-rules=MAP *.dev.localhost ${process.env.E2E_PROXY_HOST ?? 'traefik'}`],
    },
  },
  projects: Object.entries(breakpoints).map(([name, width]) => ({
    name,
    use: { ...devices['Desktop Chrome'], viewport: { width, height: 900 } },
  })),
});
```

E2E runs on Chromium only; other browsers are part of the manual UAT.

### Make targets

```make
DC_E2E = $(DC) --profile e2e run --rm playwright

test: ## Lance les tests unitaires PHPUnit, sans Xdebug (usage: make test [c='--filter FooterTest'])
	$(DC) exec -e XDEBUG_MODE=off --user www-data $(PHP) vendor/bin/phpunit -c phpunit.xml $(c)

test-coverage: ## Tests unitaires avec couverture (texte + rapport HTML dans qa-reports/coverage)
	$(DC) exec -e XDEBUG_MODE=coverage --user www-data $(PHP) vendor/bin/phpunit -c phpunit.xml --coverage-text --coverage-html qa-reports/coverage $(c)

test-e2e: ## Lance Playwright : E2E, axe, régression visuelle (usage: make test-e2e [c='tests/e2e/header.spec.ts'])
	$(DC_E2E) npx playwright test $(c)

test-e2e-update: ## Met à jour les captures de référence — écart voulu uniquement (usage: make test-e2e-update c='<spec>')
	$(DC_E2E) npx playwright test --update-snapshots $(c)

test-all: ## PHPUnit puis Playwright
	$(MAKE) test
	$(MAKE) test-e2e

screenshots: ## Captures de MR d'une unité dans .build/screenshots/ (usage: make screenshots unit=<id>)
	@[ -n "$(unit)" ] || { echo "Usage: make screenshots unit=<id>"; exit 1; }
	$(DC) --profile e2e run --rm -e UNIT=$(unit) playwright npx playwright test -c tests/screenshots/playwright.config.ts
```

Add the names to `.PHONY`. E2E tests use the demo data set: `make demo`
runs before `make test-e2e` on a fresh database.

`XDEBUG_MODE=off` because the starter runs Xdebug in `develop,debug` mode,
which slows the suite and stops on breakpoints; `test-coverage` switches it
to `coverage`.

### CI

PHPUnit joins the pipeline with **coverage shown on the merge requests**; E2E,
axe, visual regression and captures stay **local** (record it in
`decisions.md`). The job carries its own `rules:`, so it runs on merge
requests even when the rest of the pipeline only runs on delivery branches.
Use the team's PHP test image (PHP CLI, composer, pcov, no Xdebug) when it
has one; ask for its name rather than guessing. Do not touch the deploy
jobs' `--no-dev` installs.

```yaml
phpunit:
  stage: test
  image: <php test image with pcov>
  rules:
    - if: $CI_OPEN_MERGE_REQUESTS || $CI_COMMIT_BRANCH =~ /^(develop|release|master)$/
      variables:
        PHPUNIT_COVERAGE: "1"
    - if: $CI_COMMIT_BRANCH
  interruptible: true
  needs: []
  script:
    - composer install --optimize-autoloader --no-interaction --no-progress --no-scripts
    - cp .env.example .env
    - mkdir -p qa-reports
    - |
      COVERAGE_OPTIONS=""
      if [ -n "$PHPUNIT_COVERAGE" ]; then
        COVERAGE_OPTIONS="--coverage-text --coverage-cobertura qa-reports/cobertura.xml"
      fi
      php -d pcov.directory="$CI_PROJECT_DIR/web" -d pcov.enabled="${PHPUNIT_COVERAGE:-0}" \
        vendor/bin/phpunit -c phpunit.xml --colors=never --log-junit qa-reports/phpunit-junit.xml $COVERAGE_OPTIONS
  coverage: '/^\s*Lines:\s*(\d+\.\d+)%/'
  artifacts:
    when: always
    paths: [qa-reports/]
    reports:
      junit: qa-reports/phpunit-junit.xml
      coverage_report:
        coverage_format: cobertura
        path: qa-reports/cobertura.xml
    expire_in: 1 week
```

`cp .env.example .env` only when the settings load a `.env` file; the tests
need no secret. Coverage runs where GitLab reads it (merge requests and the
long-lived branches): pcov costs about 20 %.

### Third-party hosts

Analytics, consent tools, video hosts and client-imposed scripts make tests
slow, flaky and noisy (console errors, layout shifts in captures). Every E2E
and capture run **blocks external hosts by default** and stubs the few a test
needs, in `tests/e2e/helpers.ts`:

```ts
export async function isolate(page: Page, allow: string[] = []): Promise<void> {
  await page.route(/^https?:\/\//, (route) => {
    const host = new URL(route.request().url()).hostname;
    const local = host.endsWith('.dev.localhost') && !host.endsWith('-vite.dev.localhost');
    return local || allow.includes(host) ? route.continue() : route.abort('blockedbyclient');
  });
}
```

The Vite dev server host is blocked too: when `APP_ENV=local` the theme
attaches the HMR client, which logs a CORS error whenever `npm-dev` is not
running. Tests run on the built assets (`make npm-build`).

Call it before `page.goto` in `open()`; filter the resulting
`net::ERR_BLOCKED_BY_CLIENT` lines out of the console errors. A test that
checks an integration's local side (consent placeholder, opt-out widget)
fulfils the external script with a stub (`route.fulfill({ body: '' })`)
rather than allowing the real host.

### Multisite

With `sites:` in `state.md`, follow `multisite.md`: one Playwright project per
site × breakpoint, references per site, `make test-all` on every site.

## Conventions

- One spec per unit: `tests/e2e/<unit-id>.spec.ts`; the reference captures
  live next to it (`<unit-id>.spec.ts-snapshots/`) and are versioned.
- **References come after acceptance.** A reference frozen before the PO or
  client accepted the unit freezes a rendering that may still change. Each
  spec carries `const ACCEPTED = false;` and its visual tests start with
  `test.skip(!ACCEPTED, 'awaiting PO/client acceptance')`. Once accepted, a
  follow-up commit flips the flag and adds the references
  (`make test-e2e-update c='<spec>'`). Unit delivery does not wait for it.
- Reference captures are created and updated **only in the `playwright`
  container** (`make test-e2e-update`), and only for an intended change: the
  commit body says « écart voulu » and why.
- Locators by role and accessible name first (`getByRole('button', { name })`):
  they test the accessibility contract at the same time.
- Wait for fonts before any capture; mask what changes between runs (dates
  relative to now, random order, autoplay).
- A failing test of a delivered unit is a regression of this unit's branch
  until proven otherwise.

### Shared helpers — `tests/e2e/helpers.ts`

```ts
import { expect, type Page } from '@playwright/test';
import AxeBuilder from '@axe-core/playwright';

export async function open(page: Page, path: string, allow: string[] = []): Promise<string[]> {
  const errors: string[] = [];
  await isolate(page, allow);
  page.on('console', (message) => {
    if (message.type() === 'error' && !message.text().includes('ERR_BLOCKED_BY_CLIENT')) errors.push(message.text());
  });
  page.on('pageerror', (error) => errors.push(error.message));
  const response = await page.goto(path);
  expect(response?.status(), path).toBe(200);
  await page.evaluate(() => document.fonts.ready);
  return errors;
}

export async function expectAccessible(page: Page, selector?: string): Promise<void> {
  let builder = new AxeBuilder({ page }).withTags(['wcag2a', 'wcag2aa', 'wcag21a', 'wcag21aa']);
  if (selector) builder = builder.include(selector);
  const { violations } = await builder.analyze();
  expect(violations.map((v) => `${v.id} (${v.nodes.length}): ${v.help} — ${v.nodes.map((n) => n.target.join(' ')).slice(0, 3).join(', ')}`)).toEqual([]);
}

export async function tabThrough(page: Page, container: string, maxStops = 400): Promise<{ stops: number; missing: string[] }> {
  await page.locator('body').focus();
  const missing: string[] = [];
  const seen = new Set<string>();
  let stops = 0;
  for (let i = 0; i < maxStops; i++) {
    await page.keyboard.press('Tab');
    const state = await page.evaluate((selector) => {
      const el = document.activeElement as HTMLElement | null;
      if (!el || el === document.body) return null;
      const id = `${el.tagName.toLowerCase()}${el.id ? `#${el.id}` : ''}[${(el.getAttribute('aria-label') ?? el.textContent ?? '').trim().slice(0, 30)}]@${Math.round(el.getBoundingClientRect().top + window.scrollY)}`;
      const style = getComputedStyle(el);
      const visible = (style.outlineStyle !== 'none' && parseFloat(style.outlineWidth) > 0) || style.boxShadow !== 'none';
      return { id, inside: !!el.closest(selector), visible };
    }, container);
    if (!state || seen.has(state.id)) break;
    seen.add(state.id);
    if (!state.inside) continue;
    stops++;
    if (!state.visible) missing.push(state.id);
  }
  return { stops, missing };
}

export async function hideFloating(page: Page): Promise<void> {
  await page.evaluate(() => {
    for (const el of document.querySelectorAll<HTMLElement>('body *')) {
      if (['fixed', 'sticky'].includes(getComputedStyle(el).position)) el.style.visibility = 'hidden';
    }
  });
}
```

- `tabThrough` returns the number of stops inside the container: always
  assert a **minimum** (`expect(stops).toBeGreaterThan(n)`), otherwise a
  broken Tab loop that stops at once passes silently.
- `hideFloating` before any **element** capture: a sticky header or a
  floating editor toolbar otherwise lands in the middle of the image once
  the page scrolls to the element.

## Templates per unit category

Every spec has the same skeleton; the category adds its interactions.

```ts
import { test, expect } from '@playwright/test';
import { open, expectAccessible, hideFloating } from './helpers';

const ACCEPTED = false;
const PAGES = ['/demo/paragraph-faq', '/demo/paragraph-faq/long'];

for (const path of PAGES) {
  test.describe(path, () => {
    test('renders without error', async ({ page }) => {
      const errors = await open(page, path);
      await expect(page.getByRole('heading', { level: 2 }).first()).toBeVisible();
      expect(errors).toEqual([]);
    });

    test('is accessible (axe)', async ({ page }) => {
      await open(page, path);
      await expectAccessible(page, 'main');
    });

    test('matches the reference', async ({ page }) => {
      test.skip(!ACCEPTED, 'awaiting PO/client acceptance');
      await open(page, path);
      await hideFloating(page);
      await expect(page.locator('main')).toHaveScreenshot('main.png');
    });
  });
}
```

| Category | Interactions to cover |
|---|---|
| foundations | `/styleguide` 200 and axe; one capture per section (`#colors`, `#typography`, `#buttons`, `#forms`…); `tabThrough` reaches at least the expected number of interactive components, each with a visible focus. Demo node pages have no `h1` until `content-page`: check their first `h2` instead. |
| header | Skip link is the first Tab stop and moves focus to `main`; main menu reachable by keyboard; mobile menu opens and closes (button, `Escape`), `aria-expanded` toggles, focus stays inside while open and returns to the button; search submits; language switcher links to the translation. |
| footer | Menus and social links have accessible names; external links announced; legal links resolve (200); the consent link reopens the consent tool. |
| media | Each media type renders on its demo page; document size and format shown; audio player operable by keyboard; remote video shows its consent placeholder (external host blocked). |
| integration | Local side only, external hosts blocked or stubbed: consent gate before the script, opt-out widget placeholder, mail delivered to Mailpit with the expected recipient and body. |
| recurring | Card: the whole card is clickable through one link, title is the link text; 403 and 404 return their status and the custom template; cookie banner: focus, accept and refuse by keyboard, choice persisted; forms: required fields, error messages tied to fields (`aria-describedby`), success message. |
| paragraph-block | Every fixture case (minimal, maximal, long, empty optional fields); interactive blocks: accordion (Enter/Space, `aria-expanded`), tabs (arrow keys, `aria-selected`), carousel (pause control, no autoplay without it, keyboard). |
| taxonomy | Term page if the CDC has one (200, title, listing); filter by term on the listings that use it. |
| content-type | Full page, teaser and card displays on their demo pages; the Views listing (pagination, sort, exposed filters by keyboard); pathauto alias matches the pattern; metatags present (`title`, `description`, `og:*`, `hreflang` when multilingual). |

Unit templates: one test class per service, hook class or config area,
named after it (`NewsTeasersTest`, `MediaConfigTest`). Dependencies through
`$this->createMock()`; a container (`\Drupal::setContainer()`) only when the
code under test calls `\Drupal`, and then the next refactor injects it.
