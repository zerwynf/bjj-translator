# Design Guidance: Warm Gold Accent

The design system behind **BJJ Translator**, written so it can be reused in another web app. Everything here is taken from the live stylesheet (`css/styles.css`); the values are exact.

- **Look:** a warm, light interface: off-white paper background, deep Brazilian-flag green for primary actions, gold for highlights.
- **Basis:** the colour *role names* follow Material Design 3 (primary, on-primary, surface-container…), but the system is hand-written CSS. It does not use Material components, a generated tonal palette, or Material 3 Expressive.
- **Approach:** mobile-first, designed at 390×844, single centred column on wide screens.
- **Accessibility:** WCAG AA contrast for text, visible focus rings, reduced-motion support.

---

## 1. Design tokens

Copy this block into the new app's stylesheet as the starting point. Every component below uses these variables, never raw values.

```css
:root {
    /* Colour roles */
    --primary: #2E7D4F;                /* app bar, selected chip, primary button */
    --primary-text: #297348;           /* green text and links on light backgrounds */
    --on-primary: #FFFFFF;             /* text and icons on --primary */
    --primary-container: #D4F5E0;      /* soft green fills (tags, badges) */
    --gold-accent: #886407;            /* gold text: section labels, highlights */
    --gold-container: #FFF3D6;         /* soft gold fill (featured-card gradient start) */
    --secondary-container: #FFEDB3;    /* stronger gold fill (callout boxes) */
    --on-gold: #3D2E00;                /* dark text on any gold fill */
    --surface: #FFFEF8;                /* page background */
    --surface-container: #F5F0E4;      /* cards, inputs, chips */
    --surface-container-high: #EDE6D5; /* hover fill for cards and chips */
    --on-surface: #1A1C19;             /* main text */
    --outline: #6A6559;                /* secondary text, placeholders, chevrons, icons */
    --focus: #297348;                  /* keyboard focus ring */

    /* Spacing: 4px scale */
    --space-1: 4px;
    --space-2: 8px;
    --space-3: 12px;
    --space-4: 16px;
    --space-5: 20px;
    --space-6: 24px;
    --space-8: 32px;

    /* Shape */
    --radius-sm: 10px;    /* info panels */
    --radius-md: 12px;    /* list cards, empty states */
    --radius-lg: 16px;    /* featured card */
    --radius-pill: 999px; /* chips, search, buttons, icon buttons */

    /* Layout */
    --content-width: 640px;

    /* Type */
    --font: "DM Sans", system-ui, -apple-system, "Segoe UI", sans-serif;
}
```

Also set the browser UI colour to the primary green:

```html
<meta name="theme-color" content="#2E7D4F">
```

---

## 2. Colour

### Palette

| Token | Hex | Role |
|---|---|---|
| `--primary` | `#2E7D4F` | The brand green. App bar, selected state, primary buttons. |
| `--primary-text` | `#297348` | A slightly darker green for *text* (links, translations, secondary headings). Use this, not `--primary`, for green text. |
| `--on-primary` | `#FFFFFF` | Anything placed on `--primary`. |
| `--primary-container` | `#D4F5E0` | Soft mint fill for tags and badges. |
| `--gold-accent` | `#886407` | Gold text: section labels, italic sub-text on the featured card. |
| `--gold-container` | `#FFF3D6` | Soft cream-gold fill. |
| `--secondary-container` | `#FFEDB3` | Brighter gold fill for callouts (e.g. usage examples). |
| `--on-gold` | `#3D2E00` | Dark brown text on any gold fill. |
| `--surface` | `#FFFEF8` | Page background: warm off-white, never pure white. |
| `--surface-container` | `#F5F0E4` | Default fill for cards, inputs and chips. |
| `--surface-container-high` | `#EDE6D5` | Hover fill. |
| `--on-surface` | `#1A1C19` | Body text and headings. |
| `--outline` | `#6A6559` | Muted text, placeholders, chevrons, icons. |
| `--focus` | `#297348` | Focus ring. |

### How the colours are used

- **Surfaces are tonal, not shadowed.** Cards sit on the page by being a slightly darker warm tone (`--surface-container` on `--surface`), with no borders and no shadows. The one exception is the featured card's hover shadow.
- **Green means "brand or selected"**: the app bar, the active chip, primary buttons, links.
- **Gold means "highlighted or special"**: the featured card, section labels, callout boxes. Use it sparingly, about one gold element per screen area.
- **The featured card gradient** runs gold to green: `linear-gradient(135deg, var(--gold-container) 0%, var(--primary-container) 100%)`.

### Contrast (WCAG 2.x)

Measured ratios. AA needs **4.5:1** for normal text and **3:1** for large text (24px+, or 18.66px+ bold) and UI parts.

| Text | On | Ratio | |
|---|---|---|---|
| `--on-surface` | `--surface` | 16.98 | ✅ |
| `--on-surface` | `--surface-container` | 15.09 | ✅ |
| `--on-gold` | `--gold-container` / `--secondary-container` / `--primary-container` | 11.3–12.0 | ✅ |
| `--on-surface` | `--surface-container-high` | 13.79 | ✅ |
| `--outline` | `--surface` | 5.74 | ✅ |
| `--primary-text` | `--surface` | 5.71 | ✅ |
| `--gold-accent` | `--surface` | 5.37 | ✅ |
| `--primary-text` | `--gold-container` | 5.23 | ✅ |
| `--outline` | `--surface-container` | 5.10 | ✅ |
| `--primary-text` | `--surface-container` | 5.07 | ✅ |
| `--on-primary` | `--primary` | 5.05 | ✅ |
| `--primary-text` | `--primary-container` | 4.93 | ✅ |
| `--gold-accent` | `--gold-container` | 4.92 | ✅ |
| `--outline` | `--surface-container-high` | 4.66 | ✅ |
| `--primary-text` | `--surface-container-high` | 4.64 | ✅ |
| `--gold-accent` | `--primary-container` | 4.63 | ✅ |
| `--gold-accent` | `--surface-container-high` | 4.36 | ⚠️ large text only |

Every pairing the app uses passes AA. The last row is the one to avoid: don't put small gold text on a hovered card.

**The closest margins** are small text on a hovered card (`--surface-container-high`) and gold text over the green end of the featured-card gradient (about 4.6:1). They were tuned to pass; if you lighten a text colour or darken a fill, check these first.

---

## 3. Typography

**Font:** [DM Sans](https://fonts.google.com/specimen/DM+Sans) from Google Fonts, weights 400, 500, 700 and 400 italic.

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=DM+Sans:ital,wght@0,400;0,500;0,700;1,400&display=swap" rel="stylesheet">
```

**Base:** `16px`, line-height `1.5`, colour `--on-surface`. Reset the default margins on `h1, h2, h3, p` to `0` and space things with the spacing scale instead.

### Type scale

There's no formal named scale; these are the sizes in use. Reuse them rather than adding new ones.

| Use | Size | Weight | Line height | Colour |
|---|---|---|---|---|
| Page title (detail page hero) | 32px | 700 | 1.15 | `--on-surface` |
| Large empty/error heading | 24px | 700 | — | `--on-surface` |
| App bar title | 20px | 700 | 1.2 | `--on-primary` |
| Subtitle under the page title | 20px | 400 | — | `--outline` |
| Section heading | 18px | 700 | — | `--on-surface` |
| Featured card title | 18px | 700 | 1.3 | `--on-gold` |
| Card title / sub-section heading | 16px | 700 | — | `--on-surface` |
| Body copy | 16px | 400 | 1.65 for long text | `--on-surface` |
| Callout text | 15px | 400 | — | `--on-gold` |
| Emphasised value (e.g. category) | 15px | 700 | — | `--primary-text` |
| Card subtitle | 14px | 400 | — | `--primary-text` |
| Chip label | 14px | 500 (700 when selected) | — | `--on-surface` |
| Section label (above a block) | 14px | 700 | — | `--gold-accent` |
| Pronunciation/tag pill | 14px | 700 | — | `--primary-text` |
| Meta text (counts) | 13px | 400 | — | `--outline` |
| Featured card sub-text | 13px | 400 italic | — | `--gold-accent` |
| Small label | 12px | 700 | — | `--outline` |
| Small note | 12px | 400 italic | — | `--outline` |

Rules:
- **Bold (700) carries hierarchy;** 500 is used only for chip labels and inline links.
- **Inputs are always 16px,** which stops iOS Safari zooming in when they're focused.
- **Italic** is for secondary flavour text only (pronunciations, notes).

---

## 4. Spacing and layout

- **4px scale:** 4, 8, 12, 16, 20, 24, 32 (`--space-1` … `--space-8`). Don't use values off the scale (the one exception: a 2px nudge between stacked small text).
- **Page:** `main` is centred, `max-width: 640px`, padding `16px 16px 32px`.
- **App bar** lines its content up with that same 640px column on wide screens:
  `padding-inline: max(16px, calc((100% - 640px) / 2 + 16px))`.
- **Vertical rhythm between sections:** 20px (`--space-5`) between related blocks, 24px (`--space-6`) before a new section.
- **Lists of cards:** a vertical stack with an 8px gap.
- **Breakpoint:** one, at `700px`. Below it, chip rows scroll sideways; at 700px and above they wrap onto multiple lines.
- **Mobile edge-to-edge scrollers:** let a horizontal row bleed to the screen edges with a negative margin, add back the 16px with padding, and set `scroll-padding-inline: 16px` so snapping lines up with the content instead of the screen edge.

---

## 5. Shape and elevation

| Element | Radius |
|---|---|
| Chips, search field, buttons, icon buttons, tag pills | `--radius-pill` (fully rounded) |
| Featured card | `--radius-lg` 16px |
| List cards, empty states | `--radius-md` 12px |
| Info panels and callouts | `--radius-sm` 10px |

**Elevation:** flat. No borders, no resting shadows. Depth comes from tone (`--surface` → `--surface-container` → `--surface-container-high`). The only shadow is the featured card's hover: `0 4px 14px rgba(61, 46, 0, 0.12)`, with a 1px lift.

---

## 6. Components

### App bar
- Sticky at the top, `min-height: 56px`, background `--primary`, text `--on-primary`.
- Title 20px/700. An optional back arrow on the left: a 40×40 round icon button, hover fill `rgba(255,255,255,0.14)`, white focus ring.
- On sub-pages the title is the section name (e.g. the category) rather than the app name.

### Search field
- Height 48px, pill-shaped, fill `--surface-container`, 2px transparent border.
- Search icon (20px magnifier stroked in `--outline`) placed 16px from the left; text padding `0 48px 0 44px`.
- **Focus:** border becomes `--primary` and the fill switches to `--surface`, with no outline.
- Placeholder in `--outline` at full opacity.
- **Clear button:** a 36×36 round `×` inside the right edge, shown only when there's text. Hide the browser's own clear button (`::-webkit-search-cancel-button`), because iOS only shows it while the field is focused.

### Filter chips
- Height 36px, padding `0 16px`, pill-shaped, no border, 14px/500.
- Rest: `--surface-container` fill, `--on-surface` text. Hover: `--surface-container-high`.
- **Selected:** `--primary` fill, `--on-primary` text, weight 700. Set `aria-pressed`.
- Row: 8px gap. Under 700px it scrolls sideways with snap, a hidden scrollbar and a 32px fade on the right edge (`mask-image`) as a hint that it scrolls. From 700px it wraps.

### List card
- A whole-card link: flex row, `min-height: 64px`, padding `12px 16px`, `--radius-md`, `--surface-container` fill; hover `--surface-container-high`.
- Left: title 16px/700 `--on-surface` above a subtitle 14px `--primary-text`, with an optional 12px italic `--outline` note under that.
- Right: a `›` chevron, 22px, `--outline`.

### Featured card
- Same shape as a list card but `--radius-lg`, padding `12px 20px`, gold-to-green gradient fill, `--on-gold` text.
- Title 18px/700; sub-text 13px italic `--gold-accent`; chevron in `--gold-accent`.
- Hover: lift 1px plus the soft shadow.
- Put a 14px/700 `--gold-accent` section label above it.

### Info panel (label + value)
- Padding `12px 16px`, `--radius-sm`, `--surface-container` fill.
- Label 12px/700 `--outline`, value 15px/700 `--primary-text` (underlined on hover when it's a link).

### Callout
- Padding `12px 16px`, `--radius-sm`, `--secondary-container` fill, `--on-gold` text at 15px. Bold the lead-in word ("**Usage:**").

### Tag / pronunciation pill
- Inline-block, padding `6px 16px`, pill-shaped, `--primary-container` fill, `--primary-text` at 14px/700.

### Buttons
- **Primary:** pill, padding `12px 20px`, `--primary` fill, `--on-primary` text, 700.
- **Text link button:** no fill or border, `--primary-text`, 700, underlined with a 2px offset. Use it for inline actions such as "Show 24 more".
- **Icon button:** 36–40px round, transparent; hover fill `--surface-container-high` (or translucent white on the app bar).

### Inline links in body text
- `--primary-text`, weight 500, 1px underline offset 3px; the underline thickens to 2px on hover.

### Empty state
- Centred, padding `32px 16px`, `--radius-md`, `--surface-container` fill, `--outline` text, with a bold `--on-surface` first line ("No terms found") above the hint.

### Meta line
- 13px `--outline` text under a heading, e.g. a result count. It can carry a text link button after a `·` separator.

---

## 7. Interaction and motion

- **Hover** changes the fill tone (`--surface-container` → `--surface-container-high`); no outline or border appears.
- **Transitions** are short and plain: `0.15s ease` on `background-color`, `color`, `transform` and `box-shadow`.
- **Focus:** every interactive element gets `outline: 3px solid var(--focus); outline-offset: 2px` on `:focus-visible`. Inside the app bar, the outline is white.
- **Reduced motion:** turn off all transitions under `@media (prefers-reduced-motion: reduce)`.
- **Mobile keyboards:** pressing Enter/Search in a search field blurs it, closing the keyboard so the results show.

---

## 8. Accessibility checklist

- Text meets AA contrast (see the table in section 2, including the three pairs to avoid).
- Focus is always visible (3px ring).
- Inputs have a real `<label>` (visually hidden is fine) and are 16px.
- Toggle chips use `<button>` with `aria-pressed`; a chip row is a `role="group"` with an `aria-label`.
- Live counts use `aria-live="polite"`.
- Decorative glyphs (chevrons, the `×`) are `aria-hidden` or the button has an `aria-label`.
- Text in another language gets a `lang` attribute (e.g. `lang="pt-BR"`).
- Touch targets are at least 36px, and 40px+ for primary controls.

---

## 9. Icon and favicon

The favicon is a rounded green square (`--primary`, 14/64 corner radius) with a cream (`--gold-container`) diamond and a green dot in the centre, echoing the Brazilian flag. A new app can reuse the shape with its own centre mark:

```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 64 64">
  <rect width="64" height="64" rx="14" fill="#2E7D4F"/>
  <path d="M32 12 52 32 32 52 12 32Z" fill="#FFF3D6"/>
  <circle cx="32" cy="32" r="8" fill="#2E7D4F"/>
</svg>
```

Other icons in the app are text glyphs (`›`, `←`, `×`) or a small inline SVG stroked in `--outline` at 2.2px with round caps (the search magnifier). Keep that style: simple strokes, one colour, no icon font.

---

## 10. Base CSS to start from

The reset and global rules from BJJ Translator, to go under the tokens:

```css
*, *::before, *::after { box-sizing: border-box; }

html { -webkit-text-size-adjust: 100%; }

body {
    margin: 0;
    background: var(--surface);
    color: var(--on-surface);
    font-family: var(--font);
    font-size: 16px;
    line-height: 1.5;
}

h1, h2, h3, p { margin: 0; }

a { color: inherit; text-decoration: none; }

:focus-visible {
    outline: 3px solid var(--focus);
    outline-offset: 2px;
}

.visually-hidden {
    position: absolute;
    width: 1px;
    height: 1px;
    padding: 0;
    margin: -1px;
    overflow: hidden;
    clip: rect(0 0 0 0);
    white-space: nowrap;
    border: 0;
}

main {
    max-width: var(--content-width);
    margin: 0 auto;
    padding: var(--space-4) var(--space-4) var(--space-8);
}

[hidden] { display: none !important; }

@media (prefers-reduced-motion: reduce) {
    * { transition: none !important; }
}
```

---

## 11. What the system doesn't cover yet

Decide these for the new app rather than assuming they exist:

- **Dark mode.** There are no dark tokens. Every role above would need a dark value (and new contrast checks).
- **Forms beyond search:** text areas, selects, checkboxes, radios, validation and error colours. There's no error or success colour role.
- **Dialogs, toasts, menus, tabs and navigation beyond the app bar.**
- **Wide-screen layouts** beyond a single 640px column.
- **Material 3 Expressive.** Not used; see the note at the top.
