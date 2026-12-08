---
name: drupal-rgaa
description: >
  RGAA accessibility check of a Drupal component or page on its real
  rendering, returning a French verdict per criterion (conforme, non
  conforme, non applicable) with evidence, the blocking points to fix and
  the points left to a human. Aligned with the agency quality checklist
  (« Checklist qualité GM v2 », rows tagged Drupal: the ACCESSIBILITÉ
  category plus the related rows of other categories): each checked RGAA
  4.1.2 criterion cites its CQ row, and each row is tested the way its
  fiche says (keyboard, focus, states, console probes, code greps, Drupal
  pitfalls), checked in Chrome. Its call contract is frozen so its content
  can grow without touching the skills that call it. Use when
  drupal-build-unit or drupal-build-foundations reaches its end
  validations, or when the user asks for an RGAA / accessibility check of a
  Drupal page or component. IMPORTANT: it checks the rendered page, never
  the templates alone; axe is an input, not the verdict.
---

# Drupal RGAA check

The criteria are those of the agency checklist **« Checklist qualité GM v2 »**
(Notion template), rows tagged **Drupal**: the 35 rows of the ACCESSIBILITÉ
category and the rows of other categories that cover an RGAA criterion
(CQ-12, CQ-17, CQ-26). Each row's fiche gives its RGAA 4.1.2 criteria and
its test; this skill applies them to the unit so the pre-launch audit
(`/gm:checklist-quality-audit`) finds nothing left on the unit's scope.
Only this file changes as it grows; the contract does not. When the template
changes (new row, new criterion), update the row tables below.

## Call contract (frozen)

**Input** — given by the caller, asked if missing:

| Field | Example |
|---|---|
| `unit` | `paragraph-faq` |
| `category` | `foundations`, `header`, `footer`, `recurring`, `media`, `paragraph-block`, `taxonomy`, `content-type`, `integration`, or `page` |
| `pages` | local URLs of the demo pages (`/demo/paragraph-faq`, `/styleguide#buttons`) |
| `breakpoints` | from `.build/state.md` (`375, 768, 1440`) |
| `scope` | optional CSS selector of the component; the whole page otherwise |

**Output** — in French, ready to paste in the MR:

```markdown
## RGAA — <unit>

Verdict : conforme | non conforme (<n> bloquants)
Référentiel : RGAA 4.1.2, lignes Drupal de la checklist qualité GM v2 applicables au composant.

| Critère | Statut | Preuve / remarque | Bloquant |
|---|---|---|---|
| 7.3 Composants contrôlables au clavier (CQ-112) | C | Entrée/Espace ouvrent l'élément, Échap ferme | — |
| 10.7 Focus visible (CQ-90) | NC | Bouton « Fermer » : contour 1 px, ratio 1.9:1 sur fond gris | oui |
| 1.3 Alternatives pertinentes (CQ-84) | C | `alt` présents ; à valider (contenu) : formulation des `alt` de la démo | — |
| 5.x Tableaux (CQ-110) | NA | Aucun tableau | — |

À valider par un humain :
- Lecteur d'écran (NVDA + Firefox ou VoiceOver + Safari) : annonce de l'état de l'accordéon (CQ-112).
```

`C` conforme, `NC` non conforme, `NA` non applicable. The CQ ref goes in the
criterion cell (several when a criterion has several rows). **Bloquant** = a
non-conformity on a criterion the unit is responsible for. Return the list
of blocking points first, each with the fix to make; the caller fixes them
and calls again with the same input.

Status rules, from the checklist:

- What the agent cannot prove (screen reader rendering, wording an editor
  or the client writes: `alt`, captions, transcripts, link texts in content)
  is never `NC` by default: the criterion is judged on the markup and the
  demo content, and the rest goes to « À valider par un humain » with the
  exact test. Never blocking.
- `NA` needs a reason (« aucun tableau », « aucun média temporel »).
- axe finding nothing never makes a criterion `C` on its own.

## Procedure

Load the `claude-in-chrome` skill and the Chrome tools in one `ToolSearch`
call. For each page, at each breakpoint:

1. **States.** Check each page in every state the unit has: default, each
   disclosure open (menu, submenu, accordion, dropdown), each modal open,
   each form submitted empty and with a wrong format, AJAX content loaded
   (« charger plus », filters, tabs), and after cookie consent when the unit
   embeds third-party content. axe and the probes only see what is in the
   DOM at that moment.
2. **axe first** (already in `make test-e2e`, `@axe-core/playwright`): read
   its result for the pages and states. Target: **0 violation**, except
   `color-contrast`, which step 4 judges (CQ-76). Each violation is a lead
   mapped to its row; each « needs review » item is checked by hand.
3. **Rendered checks**, row by row (tables below): keyboard, focus, states,
   accessibility tree (`read_page`, computed names and roles), console
   probes. Stop on a row as soon as the verdict is certain.
4. **Contrast** (RGAA 3.2, 3.3; the checklist leaves it to the mockup):
   text 4.5:1 (3:1 large), UI components and meaningful icons 3:1 —
   computed on the rendered colours (`getComputedStyle`), including hover,
   focus, disabled and error states, and text over images. A pair imposed
   by the Figma is reported with its colours as « décision maquette »
   (UI/client), blocking only when the code departs from the Figma. Colours
   the editor picks from a palette are « dépend de la contribution » with
   the decision of `decisions.md`; only the default pairs and the pairs of
   the demo content can be blocking.
5. **Code checks** on the unit's diff (complement, never a verdict alone).
6. **Human list**: the screen reader tests and the content wording the
   rows ask for, one line each with the row ref.

### Console probes

Run them with `javascript_tool` on each page and state:

```javascript
// CQ-94 duplicate ids (after opening menus, modals, AJAX content): []
[...document.querySelectorAll('[id]')].map(e => e.id).filter((id, i, a) => a.indexOf(id) !== i);
// CQ-98 one visible main: 1
document.querySelectorAll('main:not([hidden])').length;
// CQ-100 iframe titles
[...document.querySelectorAll('iframe, frame')].map(f => [f.title || '(sans title)', f.src]);
// CQ-110 table captions
[...document.querySelectorAll('table')].map(t => t.caption ? t.caption.textContent.trim() : '(pas de caption)');
// CQ-75 autocomplete of each field (axe does not report a missing one)
[...document.querySelectorAll('input, select, textarea')].map(el => [el.name, el.type, el.getAttribute('autocomplete') || '(absent)']);
// CQ-17 overflow at 320 px (hidden carousel slides may show up: ignore them)
[...document.querySelectorAll('body *')].filter(el => el.getBoundingClientRect().right > document.documentElement.clientWidth);
```

### Code checks

On the files of the unit's diff (templates, CSS, JS), outside `vendor` and
`node_modules`:

| Row | Pattern | Expected |
|---|---|---|
| CQ-90 | `outline:\s*(none\|0)` in CSS | each one with a replacement focus style |
| CQ-79 | `tabindex="?[1-9]` | none |
| CQ-92 | `line-height:\s*[0-9.]+(px\|em\|rem\|%)` | none (unitless) |
| CQ-108 | `autoplay` | `muted`, or ≤ 3 s, or a stop button |
| CQ-85 | `mousedown\|touchstart\|pointerdown` | no definitive action on press |
| CQ-96 | `href="#"`, `href="javascript:`, `onclick` on `div`/`span` | none used as an action |
| CQ-118 | `<p>&nbsp;</p>`, `<font`, `<center`, ` align=`, ` bgcolor=`, inline `style=` | none |
| CQ-114 | `target="_blank"`, `window.open`, navigation on `change` | announced in the name, or a button |
| CQ-120 | `user-scalable=no`, `maximum-scale=1` in the viewport meta | none |

## Checklist rows (Drupal) and RGAA criteria

« MEL » marks a row blocking for launch in the checklist. Apply the rows of
the unit's category (next section), plus any row the component obviously
touches, and the unit's `a11y` requirements.

### Images and media

| Row | RGAA | Check on the rendering |
|---|---|---|
| CQ-84 Alternative of informative images | 1.1, 1.3, 1.6, 1.8, 1.9 | axe `image-alt`, `svg-img-alt`; informative `<svg>` has `role="img"` + `aria-label`/`aria-labelledby`; image link `alt` = destination; no file name; text in images is HTML (logo aside); `<figure>` with caption has `role="figure"` + `aria-label` = `figcaption`; no `longdesc`. Back office: `alt` not required, an empty one renders `alt=""` |
| CQ-86 Decorative images hidden | 1.2, 10.8 | `alt=""` without `title`/`aria-label`; decorative `<svg>` `aria-hidden="true"` without `<title>`/`<desc>`; icon fonts `aria-hidden`; absent from the accessibility tree; never `aria-hidden` on or around a focusable (axe `aria-hidden-focus`); `visually-hidden` text present in the tree |
| CQ-102 Captions | 4.1, 4.3, 4.4 | local `<video>`: `<track kind="captions">` (not `subtitles`) whose `.vtt` answers 200; oEmbed: captions on the platform; audio: adjacent transcript. Caption quality: human |
| CQ-104 Media identified | 4.7 | a heading or text immediately before or after the player, in the HTML order |
| CQ-106 Charts, canvas, maps | 1.1, 1.3, 1.6, 1.7, 4.8, 4.9, 4.12 | `<canvas>`/chart `<svg>`: `role="img"` + short alternative; adjacent data alternative (table, list) kept in sync with filters; map or slideshow usable by keyboard with an adjacent alternative. axe does not catch it: manual |
| CQ-108 Autoplayed sound | 4.10 | no sound on load, or ≤ 3 s, or a keyboard stop button |
| CQ-142 Accessible player | 4.11, 4.13 | every control by keyboard (Enter/Space, arrows for progress and volume), named with its state (« Lire » / « Pause »), focus visible; a facade thumbnail is a real `<button>` « Lire la vidéo : … »; axe `button-name` |

### Forms

| Row | RGAA | Check on the rendering |
|---|---|---|
| CQ-82 Labels and buttons | 11.1, 11.2, 11.3, 11.4, 11.9 | each field has a tied `<label>` (clicking it focuses the field); placeholder is not a label; a visually hidden label has a visible hint (adjacent button, text, `title`); `aria-label`/`title` contains the visible text; same field, same label across the site; buttons say the action, icon buttons named; axe `label` |
| CQ-124 Groups | 11.5, 11.6, 11.7, 11.8 | radios, checkboxes, multi-field dates and phones, repeated address blocks in `<fieldset>` + relevant `<legend>` (may be visually hidden, the fieldset never); grouped options in `<optgroup label>` |
| CQ-73 Errors | 11.10, 11.11 | required fields indicated before submit (text or explained asterisk + `required`); format in the label or a help tied by `aria-describedby`; submit empty and wrong format: explicit message with an example, tied to its field, `aria-invalid="true"`, not colour alone (greyscale), focus on the first error or a summary |
| CQ-75 Autocomplete | 11.13 | personal-data fields have a valid token (`given-name`, `family-name`, `email`, `tel`, `postal-code`…), never `on` alone |
| CQ-85 Cancellation | 11.12, 13.11 | critical action (delete, send, buy) offers confirm, review or undo; press then drag out cancels; confirmation dialog takes the focus, Escape/« Annuler » has no effect |

### Keyboard and interactions

| Row | RGAA | Check on the rendering |
|---|---|---|
| CQ-88 Skip links | 12.6, 12.7 | first Tab shows « Aller au contenu » (visible on focus); Enter then Tab lands in the main content; target `#main-content` exists; same links, place and order on every page; axe `skip-link` |
| CQ-90 Focus visible | 10.7, 10.14 | Tab and Shift+Tab: every focusable shows an indicator, contrast ≥ 3:1 against its background (dark backgrounds, images, header, footer, modals included); content shown on hover also shows on focus |
| CQ-96 Links vs buttons | 7.1, 7.3 | `<a href>` navigates, `<button type="button">` acts (burger, accordion, modal, carousel); a button answers Enter and Space; disclosure buttons carry `aria-expanded`; roles and states right in the accessibility tree |
| CQ-112 Scripts by keyboard and pointer | 7.2, 7.3, 12.9 | every JS component reached and operated (Enter, Space, arrows, Escape per the APG pattern); no trap (Tab or Escape leaves); modal: focus inside, back on the opener at close; a toggled icon updates its accessible name; no action on hover only (touch, trackpad) |
| CQ-114 Context changes | 7.4, 13.2 | changing a `<select>` with the arrows does not navigate (button or warning); nothing opens on load; a link to a new tab says so in its name; a dynamic form update neither moves the focus nor goes unannounced |
| CQ-116 Status messages | 7.5 | live region (`role="status"`, `alert` for errors only) present empty in the initial DOM, then filled; focus not moved |
| CQ-122 Content on hover | 10.13, 10.14, 12.11 | shown on focus or activation too; its links follow the trigger in the Tab order; Escape closes it without moving the focus; hoverable and persistent; opens and closes by touch |
| CQ-79 Tab order | 12.8 | Tab and Shift+Tab in a coherent order, source order = visual order (beware CSS `order` and grid placement); no focus on hidden elements; AJAX content keeps the focus on the trigger or moves it to the new content |
| CQ-81 Moving and timed content | 13.1, 13.7, 13.8 | an autoplay carousel or animation over 5 s has a visible keyboard pause button (pausing on hover or focus is not enough); `prefers-reduced-motion` (DevTools Rendering) disables autoplay; toasts stay until closed or the auto-close can be disabled; ≤ 3 flashes per second |
| CQ-83 Complex gestures | 13.10 | swipe, pinch or drag has a single-tap alternative (previous/next buttons, map +/−), as keyboard buttons, on mobile too |

### Links and navigation

| Row | RGAA | Check on the rendering |
|---|---|---|
| CQ-78 Link purpose | 6.1, 6.2 | every link has a name (axe `link-name`); image links: `alt` = destination; repeated « En savoir plus » completed by `visually-hidden` text; `aria-label`/`title` contains the visible text; read the link list out of context. Content wording: human |
| CQ-80 Links in text | 10.6 | links in running text (WYSIWYG) differ from the text other than by colour (underline), and change other than by colour on hover and focus; otherwise ≥ 3:1 against the surrounding text; check with the achromatopsia emulation |
| CQ-77 Site map | 12.1, 12.3, 12.4 | two navigation systems (menu + HTML site map or search); site map page: nested lists, `h1`, generated from the menus, linked from every page at the same place, no broken link |

### Structure and presentation

| Row | RGAA | Check on the rendering |
|---|---|---|
| CQ-141 Page title (MEL) | 8.5, 8.6 | `<title>` not empty, « Contenu \| Site », unique, also on 404, search, paginated pages and forms in error (« Erreur : ») |
| CQ-12 Headings (MEL) | 9.1 | one `h1` on the main content (not the logo), no skipped level, no heading in header, menu or footer for style; heading levels fixed by the template, not by the editor |
| CQ-98 HTML5 structure | 5.6, 5.7, 9.2, 9.3, 9.4, 12.6 | `header`, `nav` (real navigations only, distinct `aria-label` when several), one visible `main`, `footer`, search `role="search"`; menus, breadcrumbs and card lists in `ul`/`ol`; quotes in `q`/`blockquote`; data table headers `th` with `scope`, `id`/`headers` or `role` |
| CQ-100 Frame titles | 2.1, 2.2 | every `iframe` has a relevant French `title` (not « YouTube video player »), after consent too; technical iframes `aria-hidden="true"` + `tabindex="-1"`; axe `frame-title` |
| CQ-110 Data tables | 5.1, 5.2, 5.4, 5.5 | a complex table (multi-level headers) has a summary in `<caption>` (or `aria-describedby`); a titled table has its title in `<caption>` or `aria-labelledby`, relevant |
| CQ-118 Semantics not for layout | 5.3, 5.8, 8.9, 9.1, 10.1, 10.5 | no empty paragraphs, no fake headings, layout tables `role="presentation"` without `th`/`caption`; no presentational tags or attributes; CSS off, the page stays understandable; a declared text colour has a declared background colour (and text over an image a fallback background) |
| CQ-94 Unique ids | 8.2 | console probe empty in every state; repeated components and a form shown twice included |
| CQ-26 Language (MEL) | 8.3, 8.4, 8.7, 8.8 | `<html lang>` equal to the displayed language on each translation; passages in another language (language switcher included) carry a valid `lang` |
| CQ-92 Text spacing | 10.4, 10.12 | Text Spacing (line height 1.5, paragraphs 2em, letters 0.12em, words 0.16em): no clipping or overlap; no fixed height or `overflow: hidden` on text containers |
| CQ-120 Zoom 200 % | 10.4 | browser zoom 200 % and text-only zoom 200 %: no text cut, hidden or overlapping, every feature usable; viewport meta allows zoom |
| CQ-17 Widths and orientation (MEL) | 10.11, 13.9 | 320 px wide: no horizontal scroll (data tables and maps aside), overflow probe empty; landscape and portrait both usable; between breakpoints, no break |

### Audit

| Row | RGAA | Check |
|---|---|---|
| CQ-76 Zero axe error | — (tool) | 0 axe violation in every page and state, `color-contrast` aside (step 4); « needs review » handled |

## Rows by category

Always: CQ-76, CQ-90, CQ-79, CQ-112, CQ-96, CQ-92, CQ-120, CQ-17, CQ-94,
CQ-86, plus contrast (step 4).

| Category | Rows |
|---|---|
| foundations | CQ-84, CQ-80, CQ-118, CQ-98, CQ-12, CQ-82, CQ-124, CQ-73, CQ-116 (design system: form elements, messages, headings, links, icons) |
| header | CQ-88, CQ-98, CQ-122, CQ-26 (language switcher), CQ-78, CQ-82 (search), CQ-141, CQ-12 |
| footer | CQ-78, CQ-114 (new tabs), CQ-98, CQ-84 (logos), CQ-77 (site map link) |
| recurring | CQ-84, CQ-78, CQ-82, CQ-124, CQ-73, CQ-75, CQ-85, CQ-114, CQ-116, CQ-81 (banners, toasts) |
| paragraph-block | CQ-84, CQ-12, CQ-118, CQ-80, CQ-110, CQ-122, CQ-81, CQ-83 (carousels), CQ-106 |
| media | CQ-84, CQ-102, CQ-104, CQ-108, CQ-142, CQ-100, CQ-106 |
| integration | CQ-100, CQ-114, CQ-81, CQ-116, CQ-83 (consent tool, widgets, maps) |
| taxonomy | CQ-78, CQ-12, CQ-98, CQ-82 (filters), CQ-141 |
| content-type | CQ-141, CQ-12, CQ-26, CQ-98, CQ-84, CQ-110, CQ-82 + CQ-114 + CQ-116 (exposed filters, result counts), CQ-77 |
| page | every row |

## Drupal pitfalls (from the checklist fiches)

- **Image fields** (media Image included): untick « Alt field required »,
  so an editor can leave a decorative image's `alt` empty; the rendering
  must then output `alt=""` (CQ-84, CQ-86).
- **Hidden text**: core class `visually-hidden`, `visually-hidden focusable`
  for an element shown on focus (CQ-86, CQ-78).
- **Local video**: core `file-video.html.twig` outputs only `<source>`:
  override it to add the `<track kind="captions">` (CQ-102). Remote video
  (Media oEmbed): captions on the platform; the oEmbed formatter's `title`
  comes from the provider, check it (CQ-100). Players: core « Fichier
  vidéo » / « Fichier audio » formatters with `controls` (CQ-142).
- **Form API**: `#title` renders the tied `<label>`; hide it with
  `'#title_display' => 'invisible'`, never by dropping `#title` (CQ-82).
  `radios` and `checkboxes` with a `#title` are already in a `<fieldset>`;
  `'#type' => 'fieldset'` renders `#title` as `<legend>` (CQ-124).
  `autocomplete` through `#attributes`, Webform through `'#autocomplete'`
  (default `on` is not enough; not `#autocomplete_route_name`) (CQ-75).
- **Errors**: enable core Inline Form Errors, then check the theme's form
  templates (CQ-73).
- **Status messages**: `Drupal.announce(text, 'assertive')` from
  `core/drupal.announce` (CQ-116).
- **Menus**: a parent item without a page uses `<button>` as its link
  (rendered as a focusable `<button type="button">`), not `<nolink>` (CQ-96,
  CQ-122).
- **Skip link**: keep core's « Skip to main content » of `html.html.twig`
  and the `main-content` anchor in `page.html.twig` (CQ-88); keep
  `<html{{ html_attributes }}>` for `lang` and `dir` (CQ-26);
  `page.html.twig` keeps `header`, `main`, `footer` (CQ-98).
- **Teaser links**: core's « Read more » includes the title in hidden text:
  do the same in views and custom templates (CQ-78).
- **Unique ids**: `Html::getUniqueId()` in PHP, `|clean_unique_id` in Twig
  (CQ-94).
- **Views**: table format: write the summary in « Caption for the table »
  (« Summary title » and « Table description » render a `<details>` inside
  the caption, not reliable per RGAA) (CQ-110). Better Exposed Filters:
  « Enable auto-submit » off, or warned (CQ-114).
- **CKEditor 5**: limit the heading levels offered, allow tables only for
  data (CQ-118, CQ-12); add the core « Language » button when content mixes
  languages (CQ-26); check that the format strips empty `<p>&nbsp;</p>`.
- **Metatag**: title pattern per content type, view and vocabulary (CQ-141).
- **Site map**: contrib `sitemap` module, generated from the menus and
  vocabularies (CQ-77).

## Under construction

Add here the Drupal pitfalls confirmed on real builds that no fiche covers
yet (core or contrib markup failing by default and the template to
override, admin forms an editor uses when the CDC puts the back office in
scope), and report them to the checklist owner so the template gets them.
