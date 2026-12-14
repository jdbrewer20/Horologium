# Horologium design system

The rules for how the Horologium looks and reads. Check new screens against this file before they ship.

## Principles

1. **Each page makes sense on its own.** Never rely on something the reader saw on another tab.
2. **Say each thing once.** No line repeats the one next to it.
3. **Calm before clever.** A box, colour, icon or animation has to earn its place. If it only decorates, remove it.
4. **Room to breathe.** When in doubt, add space, not lines or boxes.
5. **Works for everyone.** WCAG 2.2 AA: keyboard, screen reader, contrast, reduced motion.

## Typography

There are three typefaces, each with one job. All are embedded in the app, so it makes no calls to font services and works offline. EB Garamond suits the Renaissance sources. Atkinson Hyperlegible Next was designed by the Braille Institute for low vision.

| Role | Typeface | Used for |
|---|---|---|
| Display | EB Garamond, Medium cut (Georgia fallback) | Page titles, section headings, card titles, virtue and art names, quotes in the two "Words" carousels |
| Body | Atkinson Hyperlegible Next (system sans fallback) | Everything people read: paragraphs, lists, labels, buttons, links |
| Data | JetBrains Mono (system mono fallback) | Times, numbers and measurements in tables, such as 07:58, 24° or 7h 53m |

### Sizes

| Token | Size / line height | Typeface | Use |
|---|---|---|---|
| Title | 36–50px / 1.1, scaling with screen | Display | The one `h1` per page |
| Heading | 24px / 1.2 | Display | Section `h2` |
| Dialog heading | 24px | Display | Day window and About titles |
| Card title | 19–21px / 1.2 | Display | Name of a lesson, virtue, art, reading or story |
| Quote, large | 18–20px / 1.4 | Display | Only the "Words for the day" and "Words on the art" carousels |
| Body | 15px / 1.6 | Body | Default text, quotes and prayers |
| Small | 14–14.5px / 1.5 | Body | Secondary lines under a title, links, captions |
| Label | 13px | Body | Eyebrows and row labels, such as "Morning", "Planet" or "Example" |
| Data | 13–15px | Data | Times and figures |

### Writing rules

- Use sentence case everywhere. Only proper nouns and titles of works take capitals.
- Use UK spelling, and en dashes in ranges and lists.
- Italicise titles of whole works, such as *Paradiso* or *The Elements of Style*. Use single quotes for short pieces, and no italics for scripture references.
- Quotes and prayers use the quote component, not italics.
- Use italics for questions to reflect on, and for the move in "From shadow to virtue".
- Use bold for the first words of a key line, such as **Try it.** or **For you:**, and never for whole sentences.

## Colour

### Neutrals (light / dark)

| Token | Light | Dark | Use |
|---|---|---|---|
| `--bg` | #EDF0F4 | #0C111C | Page background, and the inner fill of quotes and examples |
| `--surface` | #F8F9FB | #131A28 | Cards and panels |
| `--chip` | #E2E7EE | #1D2638 | Blocks inside a dialog, and quiet fills |
| `--ink` | #151D2B | #E3E8F0 | Main text |
| `--muted` | #576274 | #939EB2 | Secondary text, labels, captions |
| `--line` | #CBD2DC | #283248 | Hairlines between rows, and card borders |
| `--sun` | #B8661A | #F0A341 | Sunrise and sunset, the month list numbers |
| `--dome` | #111A2E | #0D1526 | Night-sky panels |

### Day colours

Each day has a deep shade for light mode and a bright shade for dark mode and for fills.

| Day | Planet | Deep | Bright |
|---|---|---|---|
| Sunday | Sun | #8A6500 | #F2C14E |
| Monday | Moon | #56637A | #D6DCE6 |
| Tuesday | Mars | #B02A22 | #EE5A52 |
| Wednesday | Mercury | #8A2F94 | #D27FD9 |
| Thursday | Jupiter | #2A5FA8 | #7FB2F0 |
| Friday | Venus | #1F7043 | #6CCB8E |
| Saturday | Saturn | #2E3347 | #8F97B0 |

**When to use day colours:**

- **Do** use them to mark the day: badges, the lit star, the dot on the virtue in "From shadow to virtue", the glow as the day window opens, the left rule on carousels.
- **Don't** use them for body text, backgrounds of whole sections, or decoration.
- Put text on a bright shade in #111A2E, never white.
- Never use colour alone to carry meaning. Pair it with a word, symbol or shape.

## Spacing

Spacing uses one 4px-based scale.

| Token | Value | Use |
|---|---|---|
| `--s-1` | 4px | Lines that belong together, such as a title and its subtitle |
| `--s-2` | 8px | A label to the text it introduces, items in a bulleted list |
| `--s-3` / `--s-4` | 12px | Blocks inside a card, paragraphs |
| `--s-5` | 16px | A section heading to its content, blocks within a section, dialog blocks |
| `--s-6` | 20px | Card padding |
| `--s-7` | 48px | Between sections of a page |

**Rules:**

1. The page header to the first section is 32px.
2. List rows have 12–14px above and below, divided by a 1px hairline in `--line`.
3. Tap targets are at least 44 by 44px. Smaller inline links are at least 36px tall.
4. The page column is at most 760px wide, centred on large screens.
5. A dialog card is at most 560px wide. On phones it is a bottom sheet.

## Components

| Component | What it is | When to use it | When not to |
|---|---|---|---|
| **Page header** | Label, `h1` title, optional badge, one-line subtitle | The top of every page, and only there | Never inside a section or dialog |
| **Opening line** | One plain sentence under the header | To say in one breath what the page is about | Don't repeat the subtitle |
| **Section** | `h2`, optional lede in `--muted`, then content | Every block of a page | Don't add a section with one line in it. Join it to its neighbour. |
| **Card** (`panel`, `scard`) | `--surface`, 1px `--line` border, 16px radius, 20px padding | To group several parts that belong together, such as a lesson, thinker or reading list | Never for a single paragraph or link. Never nest a card in a card. |
| **Rhythm card** (`beat`) | A numbered card with time, title and content | Only "The day's rhythm" | — |
| **Row list** (`counsel`, `ssf`, `offices`, `mlist`) | Label on the left, content on the right, hairlines between | Facts that share a shape: glance, Say aloud / See / Feel, hours, month events | Not for prose, and not for fewer than three rows |
| **Quote** (`qc`, `aquote`) | `--bg` fill, 12px radius, body-size text, caption below | Every quote and prayer, except the two carousels | Don't italicise. Don't put a quote in a quote. |
| **Example box** (`sex`) | The same as a quote, with a small label | Examples and "Check yourself" in a lesson | — |
| **Carousel** (`car`) | Five swipeable cards with previous and next buttons and a count | Only the two "Words" sections | Not for content people must see |
| **Path** (`turn`) | Hollow dot, line, move in italics, filled day-colour dot | "From shadow to virtue" | No boxes |
| **Link** (`xlink`, `glink`, `dgo`) | Underlined, 600 weight, with a → arrow | Moving to another tab or section. Wording is "Go to Sky", or names the destination. | Not for actions on the page. Use a button. |
| **Inline link** | An underlined word inside a sentence | When the sentence already names the place, such as "today's virtue, kindness" | Not for more than one link in a sentence |
| **Button** | A pill or a 44px circle with a 1px border | Actions: previous, next, close, play | Labels are plain verbs or nouns, and never read as already done |
| **Badge** (`symBadge`) | A circle in the day colour with a planet, virtue or art icon | Page headers, the day window, lists of the seven | Not as decoration in body text |
| **Disclosure** (`details`) | A row with a chevron | FAQs, prayers under each hour, "Show answer" | Not for anything people need first |
| **Chip** | A small rounded label, such as "Now" | Live state only | Not for categories or tags |
| **Day window** | A dialog for one day: virtue, art, feasts, sky | Tapping a star or a calendar day | — |
| **Sheet** (About and its pages) | A dialog for reference pages | Menu items | Not for the daily practice |
| **Tab bar** | Five tabs with an icon and a one-word label | Main navigation | No sixth tab |

## Icons

| Set | Style | Use |
|---|---|---|
| Planet symbols | Unicode astronomical symbols (☉ ☽ ♂ ☿ ♃ ♀ ♄), text style | Wherever a planet is named in short form |
| Virtue and art icons | 1.5px line icons on a 20px grid, inside a badge | Badges only |
| Sky icons | 1.5px line icons on a 20px grid | Sunrise, sunset, daylight, moon and events in the day window |
| Nature icons | 2px line icons on a 64px grid, in `--sun` | "Outside this month" only |
| Interface icons | 1.5px line icons, `currentColor` | Tab bar, menu, chevrons, close |

**Rules:**

- An icon always sits beside a word, except the close ✕, which has a label for screen readers.
- Icons are `aria-hidden`, and the word carries the meaning.
- Don't add icons to lists or rows to decorate them. They were removed from "Today at a glance" for that reason.

## Motion

| Moment | Motion | Time |
|---|---|---|
| Opening screen | The star draws itself, then the name rises | About 5 seconds, once per visit, and a tap skips it |
| Day window opens | Grows from the star or day tapped, glows in the day colour, contents cascade 45ms apart, badge pops in | 400ms |
| Day window closes | Shrinks back to where it came from | 260ms |
| Sheets | Slide up on phones, rise and fade on larger screens | 400ms in, 260ms out |
| Link arrow | Moves 3px on hover | 200ms |

**Rules:**

- With reduced motion on, nothing moves. Windows simply appear and disappear.
- Nothing loops, except the play button in the night sky.
- Motion should show where something came from or went. Never move something only to decorate it.

## Accessibility checklist

- Every control can be reached and used by keyboard, in a logical order.
- Focus is visible, and dialogs trap and return focus.
- Each page has one `h1`, then `h2` sections in order.
- Text contrast is at least 4.5:1, or 3:1 for large text and icons.
- Tap targets are at least 44 by 44px.
- Reduced motion is respected.
- Colour is never the only signal.
