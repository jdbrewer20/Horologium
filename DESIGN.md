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
| Data | Atkinson Hyperlegible Next with fixed-width figures (`tabular-nums`) | Times, numbers and measurements in tables, such as 07:58, 24° or 7h 53m. Labels above them are sentence case in the muted colour, never spaced capitals |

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
- **Paragraphs are no more than 5 lines on a phone** (about 200 characters at 390px wide). Allow 6 only where splitting would break the sense. Long text from data, such as star lore and feast stories, is split automatically by `setParas`.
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
| **Rhythm card** (`beat`) | A numbered card with time, title and content. The current card has a day-colour border and a "Now" chip beside its title, on today only | Only "The day's rhythm" | — |
| **Row list** (`counsel`, `ssf`, `offices`, `mlist`, `dcl`, `srcl`) | Label on the left, content on the right, hairlines between | Facts that share a shape: glance, Say aloud / Imagine / Feel, hours, month events, correspondences, sources | Not for prose, and not for fewer than three rows |
| **Quote** (`qc`, `aquote`) | `--bg` fill, 12px radius, body-size text, caption below | Every quote and prayer, except the two carousels | Don't italicise. Don't put a quote in a quote. |
| **Example box** (`sex`) | The same as a quote, with a small label | Examples and "Check yourself" in a lesson | — |
| **Carousel** (`car`) | Five swipeable cards with previous and next buttons and a count | Only the two "Words" sections | Not for content people must see |
| **Path** (`turn`) | Hollow dot, line, move in italics, filled day-colour dot | "From shadow to virtue" | No boxes |
| **Link** (`xlink`, `glink`, `dgo`) | Underlined, 600 weight, with a → arrow | Moving to another tab or section. Wording is "Go to Sky", or names the destination. | Not for actions on the page. Use a button. |
| **Inline link** | An underlined word inside a sentence | When the sentence already names the place, such as "today's virtue, kindness" | Not for more than one link in a sentence |
| **Button** | A pill or a 44px circle with a 1px border | Actions: previous, next, close, play | Labels are plain verbs or nouns, and never read as already done |
| **Badge** (`symBadge`) | A circle in the day colour with a planet, virtue or art icon | Page headers, the day window, lists of the seven | Not as decoration in body text |
| **Moon badge** (`mbadge`) | The moon in its current phase, 44px, drawn with the same shapes as the Sky page moon | The Sky page header, where the other main pages have a badge | Not in body text |
| **More drop-down** (`more`) | A row between two hairlines: a symbol in the day colour (no circle, so it never competes with the page badge), a bold title and a muted subtitle saying what is inside, and a chevron. Opens in place; the text lines up under the title | Optional extras that support the page without being the main task, such as Dante's pairing of the art and its planet on Study. Shared by all arts and lessons | Not for anything people must read to do the task. 48px above and below when it stands between sections |
| **Disclosure** (`details`) | A row with a chevron | FAQs, prayers under each hour, "Show answer" | Not for anything people need first |
| **Chip** | A small rounded label, such as "Now" | Live state only: the current hour of prayer and the current rhythm card | Not for categories or tags |
| **Play button** (`playn`) | A pill with a triangle and "Play", 44px tall; pressed state is filled ink | The day's note in the day window | Never plays by itself |
| **Drone** (`drone`, `drst`, `drbar`) | A Play-style button reading Drone, then Stop; beside it "Breathe in" / "Breathe out"; under it a bar in the day colour that grows and shrinks with the swell | Under each prayer in the hours of prayer | One drone at a time |
| **Day window** | A dialog for one day: virtue, art, correspondences (metal, element, season, old date), feasts, sky | Tapping a star, a calendar day, or "More about today" on Home | — |
| **Introduction** | A dialog shown once, on the first visit: what it is, morning–day–evening, location, "not astrology", then Begin | First visit only, and from About | Never more than one screen. Location is offered, never required. |
| **Location button** | A pill with a crosshair icon: "Use my location" | In the introduction and the Settings place panel, beside "Choose a place" | Never ask for location without saying why and that it stays on the phone |
| **Status message** (`toast`) | A short message above the tab bar that a screen reader announces, then fades | To confirm an action that changes nothing on screen, such as "This browser can’t play sound." | Never for errors that need action, and never instead of changing a button's label |
| **Listen box** (`listen`) | A bordered box labelled Listen, with rows of a label and a Play button | Music lessons, where hearing the idea makes it clear | Never plays by itself |
| **Monochord** (`mono`) | One string with a stop for each chosen length; length buttons in one fixed row that toggle on and off (corner tick, day-colour border; nothing moves when selected); a full-width dark Together button that plays the chosen lengths as a chord; a caption saying the length and ratio | Lessons about ratios of a string: the octave, the fifth and the fourth | Keep to the fractions the lesson teaches |
| **Reference entry** (`dgod`) | A badge in the day colour, the name, then labelled rows (`gdl`): each label above its text | The 7 days and their gods, and any page that compares the same facts across the seven days | Every entry ends with "How sure we are" when its facts rest on thin or late sources |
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
| Day window opens | Rises gently from the star or day tapped, with a soft glow in the day colour that fades. Contents settle in 80ms apart, and the badge fades up. | 680ms, glow 1.8s |
| Day window closes | Settles back towards where it came from and fades | 420ms |
| Sheets | Rise 28px on phones, or 8px on larger screens, and fade in | 680ms in, 420ms out |
| Link arrow | Moves 3px on hover | 200ms |

**Rules:**

- With reduced motion on, nothing moves. Windows simply appear and disappear.
- Nothing loops, except the play button in the night sky.
- Motion should show where something came from or went. Never move something only to decorate it.
- Motion is calm: small distances, soft easing that slows to a stop, and nothing that bounces, spins or snaps.

## Accessibility checklist

- Every control can be reached and used by keyboard, in a logical order.
- Focus is visible, and dialogs trap and return focus.
- Each page has one `h1`, then `h2` sections in order.
- Text contrast is at least 4.5:1, or 3:1 for large text and icons.
- Tap targets are at least 44 by 44px.
- Reduced motion is respected.
- Colour is never the only signal.

## Content rules

- **Today at a glance has five rows:** planet, virtue, liberal art, sky and feasts. Each row links to where it goes deeper. Anything else about the day goes in the day window or its own tab, not here.
- **One evening question.** The evening repeats the morning intention, then asks one question. No other tab asks a reflection question.
- **Say the cadence.** Where content changes on different schedules on one page, say so once near the top, such as "The lesson and the thinker change each week."
- **The current hour comes first.** The prayer for the current hour is open, and the rest are folded. If someone closes it, it stays closed for that hour.
- **Every quote has a source,** and every source is listed on the Sources page with its date and translation. When you add a quote, add its source to the list in `buildSources`.
- **Instructions are literal.** On Practice and in the day window, say exactly what to do and when. Keep images and myth for the parts meant for reflection, never for the step itself.

## Hosting files

| File | Purpose |
|---|---|
| `index.html` | The app |
| `manifest.webmanifest` | Name, colours and icons for "Add to Home Screen" |
| `sw.js` | Keeps a copy so the app works offline. Change `VERSION` in it whenever `index.html` changes. |
| `icon-192.png`, `icon-512.png`, `apple-touch-icon.png` | Home-screen icons |
| `FONT-LICENCES.txt` | Licences for the embedded fonts |
| `DESIGN.md` | This file |

### Lesson diagram (`lfig`)

A small static SVG placed after a named paragraph of a lesson (set in `LFIG`). Day colour marks the notes or parts the text is about; everything else is neutral. Always has an `aria-label` that says the same thing in words, and a one-line caption that tells the reader how to read it.

### Home layout

The week star is the way into the app. It has no card and sits on the page background at the full content width. Planet circles are at least 44px across so each is a comfortable tap target, with the day labels set well clear of them. A single line under it, "Tap a day to open it", says what the star does. It is an instruction, so it has no full stop and uses the light weight (300) in the muted colour.

On phones the star fills the first screen, centred between the date and the tab bar. The top 20px of "Today at a glance" peeks above the tab bar to show there is more below. The glance list is a summary for people who scroll; the day window is the full version.

### Past lessons

The app saves the date it was first opened (`horo:since`, on the phone only). People who used the app before this feature count from the day before it arrived. Any day from then up to yesterday is unlocked: its day window shows "Go to this day’s lesson" under Liberal art. Locked and future days show nothing, not a greyed-out button. Study then shows that day's date with "Past lesson", the day's own colour and a "Back to today’s lesson" link. Leaving Study returns it to today.

### Links that move you

- **Within a page:** the page glides to the target over 450–900ms (longer for longer distances) with a gentle ease in and out. Touching, scrolling or pressing a key stops it at once.
- **To another page:** the new page opens at the target straight away and fades up 8px into place over 360ms. Tabs work the same way.
- **Reduced motion:** both jump straight there, with no glide or fade.

### Links between pages

A link to another page says what you will do there, starting with a verb, and names the day's virtue or art with a capital: "Practise Patience today", "Learn about Music", "Look at today’s sky", "See the feasts ahead", "Read Monday’s lesson". The same action uses the same words wherever it appears. Never "Go to [page]".

### Study page

The intro defines the art and says why it matters in one paragraph, then a muted line on when it comes round. A "More" drop-down follows ("Music and Mars"), then the week's lesson. There is no jump link to the lesson, because it starts on the first screen or just below.

### The 7 days and their gods

One line of intro, then the seven days as a list of "More" drop-downs: the planet symbol in that day's colour, the day, and its Roman and English gods ("Mars · Tīw"). All days start closed, because this is a reference page, not a tracker; today is already shown everywhere else. The one exception: "About Tuesday's gods" opens the page with that day expanded. The history and the general "How sure we are" sit at the end as two more drop-downs, 48px below the list. Stacked drop-downs share a single hairline between them.

### Inside drop-downs

Paragraphs, lists and definition lists inside any drop-down are spaced 12px apart. A source line stays 8px under the text it belongs to. Text retold from a source says so ("Retold from Dante’s Convivio, book 2"), names the person whose view it is in its first words ("Dante compared…"), and never states an old belief as fact.

### Menu

The menu holds the app's own structure (About, the 7 days, the 7 virtues, the 7 arts) and housekeeping (Sources, Legal and privacy, Settings). Supporting reference pages such as the 4 elements are not in the menu; they open from where their subject appears, such as "About the four elements" under Element in the day window and on Sky's year wheel.

### The 7 virtues and the 7 liberal arts

Built like the gods page: one line of intro, seven "More" drop-downs, then the background at the end. Each row shows the icon as a line drawing in the day's colour (no circle) and a subtitle with the day and one new fact: what the virtue means ("Tuesday · calm and endurance") or the art's family ("Tuesday · quadrivium"). Nothing in the subtitle is repeated inside.

- **Virtue, opened:** Shadow, then Metal.
- **Art, opened:** its definition, then Its master (the name in bold, from the Royal Portal of Chartres) and Its planet.
- **Sources are credited once,** at the end of the page, not on every item.

### Sources

A search box, then one "More" drop-down per part of the app where works are used (Prayer and scripture, The days and their gods, Practice, About), then one per art, in week order (Grammar, Music, Logic, Geometry, Rhetoric, Astronomy, Arithmetic), with no heading above them. Each group lists authors A–Z, once each, with their works beneath; a muted line gives the translation ("Our translation" or the translator) and marks "Further reading" or "Further listening". Every work is tagged in the data with where the app uses it, so a work can appear in more than one group. Search matches author or title, ignores accents, and labels each result with where it is used.

### Launch features

Two settings at the top of the launch block in `index.html` switch features on: `CFG.feedbackKey` (a Web3Forms access key) and `CFG.countCode` (a GoatCounter site code). Both only work on the public site, never inside Claude.

- **Feedback form** (end of About): one text box, 1,000 characters, a live count of characters left, a "Send" button and a status line. It says the message is sent by email and asks people not to include anything private. A hidden field catches spam robots.
- **Visit count:** one cookieless request per page view (the page name, referrer and screen width). The privacy text that says "no analytics" switches to "What we count" automatically when the code is set.
- **Add to Home Screen:** a card above the tab bar on the second visit, in the browser only, never in the installed app. iPhone shows the Share instructions; Android shows an Install button. Closing it means it never shows again.
- **Sharing:** title, description and `og.png` (1,200 × 630) for link previews.

### Sources and framing (content rules)

- Beliefs are always attributed ("Hermetic writers taught…", "Dante compared…"); the app's own voice never states an old belief as fact.
- Legendary attributions say so ("attributed to Hermes Trismegistus").
- About lists which correspondences are historical and which are the app's own.
- Perennialism is named as a way of reading the traditions, not presented as their shared view.
- Guénon and Jung appear in the About timeline as part of the history of these ideas, with Sedgwick in Further reading. The app does not quote Traditionalist authors such as Guénon or Julius Evola, and marketing copy never uses "Tradition" with a capital T.
- Claims about sound stay historical: no frequency is said to heal, calm or focus. The drone invites breathing with it; it does not promise an effect.
- A non-Christian prayer says how a Christian reader of the time used it, after its meaning ("Ficino, a Catholic priest, read hymns like this as songs to the planet’s qualities, not as worship.").
- The app is "a pocket companion to Western esotericism" (About and link previews). The loading screen reads "Old wisdom for each new day."

### Names

The second tab is **Practice** (the noun; links use the verb, "Practise Patience today"). It pairs with **Study**: practise a virtue, study an art.

### Prayers

Seven hours, after St Benedict's Rule, timed by the sun. Six are fixed and Christian: Lauds the Lord's Prayer, Terce Psalm 70:1, Sext the Jesus Prayer, None Psalm 46:10, Compline Psalm 4:8, Vespers "Lighten our darkness".

- **Prime changes with the day** (`PRIME`), chosen to fit the planet and the virtue: Boethius (Sunday, Friday), the Orphic hymns to the Moon and to Mars (Taylor, 1792), the Hermetic prayer of thanksgiving (Mead, 1906), Cleanthes (Blakeney, 1921), Psalm 90:12 (Saturday). Long verse lines are joined with " / "; short lines keep their breaks.
- **Vespers follows the season** (`prOf`): the Advent collect through Advent, the O Antiphons from 17 to 23 December (our translation), the Ash Wednesday collect through Lent and Holy Week.
- **Settings › Prayers:** Mixed (default) or Christian. Christian swaps Monday to Thursday's Prime for a King James verse on the same virtue (`PR_CHR`).
- Every text is public domain, taken from the original edition's wording, and listed in Sources.

### Sound

- **The day's note:** each planet's string on Nicomachus's seven-string lyre (around AD 100), Saturn lowest: Saturn E, Jupiter F, Mars G, the Sun A, Venus B♭, Mercury C, the Moon D, in Pythagorean ratios (`PNOTE`). Played from the Note row in the day window, through the same player and recorded lyre as the lessons. The home star is silent.
- **Volume:** every lyre sound plays at half level (`playLS` output gain 0.5).
- **The drone:** after the Byzantine ison, the day's note and the octave below, hummed (pure tones in slightly detuned threes), in a generated church echo, through a limiter. It fades in over 3 seconds, swells six times a minute (5 seconds in, 5 out), and stops after 5 minutes, when its prayer is closed or when the app is hidden, fading over 2.5 seconds.
- **On iPhone:** nothing plays before a tap; the app asks to be treated as media playback.

### Settings

Location, Appearance (Automatic, Light, Dark) and Prayers (Mixed, Christian). Each two- or three-way choice is a segmented control with one hint line that leads with the action.

### Lesson rotation

Lessons and thinkers take turns week by week through `rot()`. Up to the anchor week (15 December 2026) the old rule holds. From then on each week takes the next item in its list, so a lesson added later appears at the end of the cycle in progress and nothing already scheduled moves. To add a lesson: append it to its art's list and add its title to `ADDED` with the first date it may appear. "The planets and the modes" first appears on Tuesday 19 January 2027.

### Planetary hours

The section names the old scheme and the order of the planets once, in its intro, as an attributed belief. Then: a Now card (plain surface, "A moment to practise [virtue]"), "Coming up" with the next three hours (time, symbol, planet · virtue), and one line saying when the day's own planet rules again. On another day there is no Now: one line lists the times of that day's planet. No grids of symbols and no legend.

### Re-enchantment

The first section of About. Weber's "disenchantment of the world" (1917) is named and attributed; the app is "a small daily practice of the opposite", by attention, not belief. Josephson-Storm and Taylor are in Further reading. Each day's "Through the day" card ends with one noticing line (`NOTICE`), a literal instruction pairing the planet's old associations with the virtue, under a hairline and with no label.

### Lesson examples and Check yourself

The example itself, or the argument being judged, sits under a 2px rule on its left (`sex` first paragraph, `sarg`). Commentary follows as plain text. A question comes first and the passage after it, never run together, and passages that are not real quotations take no speech marks. Data: an example or a question may be a string or [main, second]. An example of `null` hides the Example box, for a lesson whose diagram is its worked example.

## Making it life-changing (agreed 21 December 2026)

What turns reading into change. Do in this order; each one is drafted as it will look first.

1. **Real users.** Start now: five people using it daily for a month, and saying where they stopped. Costs nothing, and shows which of the rest matter most.
2. **A thread from day to day.** On Sunday the app asks which virtue you struggled with most; that virtue stays quietly at the top of every day the following week. One choice, nothing written, nothing stored but the choice. (This makes real the About line "carry whichever line stings into the next week".) Not the rejected reflection note or weekly chart.
3. **A minimum for hard days.** One clear "If you do one thing today, do this", so missing the rest doesn't feel like failing. Mostly wording and order.
4. **An arc across the year.** Done (21 December 2026): the four stages of the alchemical Great Work, one per quarter of the year wheel (Water: facing the shadow, nigredo; Air: clearing, albedo; Fire: waking, citrinitas; Earth: ripening, rubedo). Shown under the year wheel in Sky as one line for the day's virtue (`ARC`, `ARCL` 7 × 4 lines, `arcOf`), and explained in About › The year's circle with a spiral diagram: the circle turns every year, each turn deeper. Pairing stages with seasons is the app's own, and About says so. Tried on Practice and removed as noise.
5. **Other people.** Share the day's virtue with one person and practise the same day together. Last, as it brings sharing and privacy questions.

## Next work (for a fresh session)

1. **Content into data files**: lessons, prayers, thinkers, quotes and readings, each with a fixed shape.
2. **Content calendar generated from those files** (the Claude Sheet "Horologium content calendar" is a snapshot and is out of date for Music from 19 January 2027).
3. **Rewrite three examples that are only commentary**: The five canons, Three kinds of music, The wandering pole.
4. **One diagram for every lesson**, built one art per session, Grammar and Logic first. Same style as `LFIG` (geometry drawings use the `qg-` classes: muted lines, day-colour strokes and fills for what the text is about): small static SVG, day colour for what the text is about, an `aria-label` saying it in words, a one-line caption on how to read it. Where a diagram would add nothing, use a very simple figure.

| Art | Lesson | Diagram |
|---|---|---|
| Grammar | The parts of speech | The sentence with each word's part of speech under it |
| Grammar | Active and passive | The two sentences, arrows showing the doer moving |
| Grammar | Word families | Done: the root spect (to look) branching to inspect, suspect, respect and prospect, root in the day colour; caption on suspect losing the b. Lesson also rebuilt to the lesson standard |
| Grammar | Main and subordinate clauses | Two boxes, one nested in the other |
| Grammar | The exact word | A scale from "very big" to "vast", the weak word struck through |
| Grammar | Punctuation as breath | A sentence over a line marking short and long pauses |
| Logic | Deduction and induction | Two arrows: general to particular, particular to general |
| Logic | Valid is not the same as true | Done: the argument set out with numbered premises, the two checks, and the rule in the day colour. It replaces the Example box (example `null`) |
| Logic | The hidden premise | Three stacked lines, the missing premise dashed |
| Logic | Correlation and cause | Hot weather with arrows to ice cream and to drownings |
| Logic | Necessary and sufficient | Nested circles |
| Logic | The principle of charity | Weak and strong versions of an argument side by side |
| Rhetoric | Ethos, pathos, logos | A triangle |
| Rhetoric | The five canons | Five numbered steps |
| Rhetoric | The shape of a speech | Five numbered steps |
| Rhetoric | The power of three | Three equal blocks |
| Rhetoric | Three styles | A dial from plain to grand |
| Rhetoric | Opposites side by side | Chiasmus drawn as an X (A B / B A) |
| Arithmetic | Squares and odd numbers | Dot squares growing by L-shapes |
| Arithmetic | The Fibonacci numbers | The spiral of squares |
| Arithmetic | Prime numbers | Planned: factor tree (60 = 2 × 2 × 3 × 5). The rewrite with the habit/analysis paragraph was rejected; redraft to the lesson standard before it next comes round |
| Arithmetic | Perfect numbers | 6 drawn as its parts, 1 + 2 + 3 |
| Arithmetic | Ratio and proportion | A bar split 2:3 |
| Arithmetic | Zero and place value | Columns for thousands, hundreds, tens and units |
| Geometry | Euclid’s first step | Done: Two circles and the equilateral triangle |
| Geometry | Pythagoras’s theorem | Done: The 3-4-5 triangle with squares on its sides |
| Geometry | Six round one | Done: three panels (compass marks, six 60° triangles, six coins round a seventh). The lesson explains why six: 6 × 60° = 360° |
| Geometry | The five perfect solids | Done: The five outlines |
| Geometry | Measuring the Earth | Done: Eratosthenes' sun rays and the angle |
| Geometry | Pi | Done: A circle with its diameter unrolled round it |
| Music | The octave | The string and its half |
| Music | The fifth and the fourth | Done |
| Music | Three kinds of music | Nested circles: cosmos, body and soul, sound |
| Music | Do, re, mi | A stave with ut, re, mi, fa, sol, la |
| Music | Plainchant | A line of neumes |
| Music | Rhythm and metre | Beat bars for three and two |
| Music | The planets and the modes | Gaffurio's stacked string, Moon to Saturn |
| Astronomy | The ecliptic | An arc across the sky with the Moon and planets on it |
| Astronomy | The moon’s phases | A ring of phases round the Earth |
| Astronomy | Retrograde motion | Mars's loop against the stars |
| Astronomy | Solstices and equinoxes | Sunrise points along the horizon through the year |
| Astronomy | The wandering pole | The circle of pole stars |
| Astronomy | Light from the past | A timeline: Moon, Sun, Polaris |

## Lesson standard

Every lesson, in every art, follows the same eight parts, in this order. The arc is: know it, see it, use it, live it, test it.

1. **Opening line: what you'll know.** One or two plain sentences stating the idea as a claim, not a definition.
2. **The idea: teach it.** Up to three short paragraphs, concrete first, then the name for it. One idea only. One sentence on who found it and when.
3. **Worked example: see it.** A diagram (`LFIG`), or an Example box until the diagram exists, never both. A case the reader can follow step by step, not a fact reported. One short caption saying how to read it.
4. **In daily life: use it.** One paragraph applying the real knowledge, not an analogy, to something the reader meets: a decision, a habit or something they'll notice. Test: is it true, and could it only follow this lesson? If it could follow any lesson, cut it.
5. **With [the day's virtue]: live it.** One or two sentences resting on something specific to this idea. Where the art and the virtue meet only through their shared planet, the link draws on how the art works, not on symbolism. If there's no honest link, one plain sentence, never a forced one.
6. **Try it: do it today.** One small action using the knowledge. It must differ from part 4: part 4 explains, Try it is something you do.
7. **Check yourself: test it.** One question on the idea in part 2; the answer, hidden until tapped, explains why. A question comes first, and any passage it asks about goes below it with a rule beside it.
8. **Key terms: look it up.** Two or three words, at the end.

Rules for the whole lesson:

- Every part adds something new; nothing repeats between parts.
- Paragraphs of no more than five lines on a phone.
- Beliefs attributed, facts checkable, and no speech marks unless it's a real quotation.
- The day's colour marks what's correct or the point to remember, never mistakes.
- About a three-minute read.

Data (planned): parts 4 and 5 are two new fields on each lesson, rendered under the headings "In daily life" and "With [virtue]", where the virtue is filled in from the day. Lessons without them render as before, so lessons can be upgraded in batches, alongside their diagrams.
