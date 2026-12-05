# Extra Cover design

The look used by Extra Cover's own match graphics (player cards, coin toss,
pitch report, replay wipe, field radar). Use it if you want your UI mod to
sit well next to them. Every value below is taken from those designs.

Sizes are in pixels on a 1920 × 1080 screen.

![Extra Cover replay wipe, held frame](images/wipe-hold.png)

> **The look is free to use. The name and logo are not.** Don't put the Extra
> Cover name or logo on your mod, or call it official. Players must be able to
> tell your work from ours.

---

## 1. Principles

- **Dark, calm, broadcast.** Solid dark navy panels, white text, one accent.
- **One accent colour.** Cricket blue, used sparingly: a hairline, a ring, a
  marker. Never as a large fill.
- **Team colour is an accent too.** A hairline or a pill, never a whole panel.
- **Readable first.** Large, high-contrast text; nothing important at low
  opacity.
- **No decoration for its own sake.** No glows, bevels or drop shadows on
  everything. Texture, if any, at 5–8 % white.

## 2. Colours

| Role | Hex | Notes |
|---|---|---|
| Accent (cricket blue) | `#4A8BF5` | Hairlines, timer ring, highlights, the bowler on the radar |
| Panel | `#0A0F1A` | Main bars and headers |
| Panel, deep | `#060A12` | Secondary areas, such as a stats panel under a name bar |
| Panel gradient | `#070B14` → `#101A2C` | Large areas (full-screen wipe); keep the change subtle |
| Text | `#FFFFFF` | Names and figures |
| Text, secondary | `#A7B4C6` | Details beside a name (batting or bowling style) |
| Label | `#8593A8` | Small labels above or beside figures |
| Ball / attention | `#FFB547` | The ball and its owner on the radar only |
| Team colour | from the game | Hairline (85 % opacity) and the runs pill; use the game's team text colour on top of it |

Avoid red: it is the Extra Cover logo's colour and the game's warning colour.

**Opacity.** Panels are solid where text sits on them (cards: 100 %). Panels
over the pitch can be slightly see-through: 92 % (coin toss), 85–95 % (pitch
report). Texture and sheen: white at 5–8 %.

## 3. Type

- **Use the game's own fonts.** Your mod can't rely on a font the player
  doesn't have.
- **Names in capitals, SemiBold.** Everything else in normal case.

Sizes on the player card (1320 × 162):

| Text | Size | Weight | Colour |
|---|---|---|---|
| Player name | 38 | SemiBold, capitals | Text |
| Style / detail | 23 | Normal | Text, secondary |
| How out | 23 | Medium | Text |
| Runs (in the pill) | 30 | Bold | Team text colour |
| Stat value | 27 | SemiBold | Text |
| Stat label | 16 | Medium | Label |

Rule of thumb: a figure is about 1.7 × the size of its label.

## 4. Shapes and layout

- **Corner radius 10** on panels; only the outer corners of a stacked group
  are rounded (name bar on top, stats panel below, one rounded outline).
- **Pills** fully rounded (radius = half the height).
- **Hairlines 3–4 px.** A second, finer rule (1.5 px, accent at 25 %) can sit
  just under a hairline.
- **Slants are gentle:** the wipe's seam rises about 80 px across the full
  1920 px width (about 2.4°).
- **Padding 24–28 px** inside panels; a team flag or logo 44 px tall.
- **Player card:** 1320 × 162, centred, 100 px above the bottom of the screen.
  Name bar 72 px over a 90 px stats panel, with the team hairline on the join.
- Keep clear of the score bar and the game's own controls.

## 5. Motion

- **Fast in, gentle out.** Things arrive quickly and leave slowly.
- **Replay wipe:** the screen is covered by about **0.5 s** (the game cuts to
  the replay when it judges the screen covered) and open again by about
  **0.9 s**. Never slower than the game's own 1 s.
- **One movement at a time.** A logo or title may pop in and settle once;
  nothing loops while the player is playing.

## 6. Do and don't

| Do | Don't |
|---|---|
| Solid dark panels behind text | Text straight over the pitch or crowd |
| One accent: cricket blue | Several bright colours competing |
| Team colour as a hairline or pill | Whole panels in team colours |
| Game fonts, names in capitals | Fonts the player may not have |
| Check it in a match, both teams, day and night | Judge it only from a screenshot |
| Your own name and logo | The Extra Cover name or logo |

---

Making a mod to be brought into Extra Cover? See the
[port guide](PORT_GUIDE.md). Questions? Ask on the
[Extra Cover Discord](https://discord.gg/zfvrW5uDj9).
