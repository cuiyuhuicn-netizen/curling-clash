# 🥌 Curling Clash

A complete curling match in **one HTML file** — no libraries, no build step, no assets.
Open `index.html` in any browser (phone or desktop) and play.

## How to play

1. **Pick a curl** — left, straight, or right. Curl bends the stone late in its slide, as it slows down.
2. **Drag up on the ice** to aim and set the weight; release to throw. A dotted line previews the path and stops at the first stone it would touch. The white marks on the power bar show guard / draw-to-the-button / takeout weight.
3. **Hold SWEEP** (or `Space`) while your stone slides — sweeping cuts friction and straightens the line, so the stone travels farther.
4. Knock the gold stones out of the house and park your red stones closest to the button.

Keyboard: `←`/`→` aim, `↑`/`↓` weight, `Enter` throw, `Space` sweep, `R` restart.
The UI switches between English and 中文 with one tap.

## Rules implemented

- 2 ends, 6 stones per team, alternating throws; hammer shown on the scoreboard and passes to the team that did not score.
- Stones that stop before the hog line (without touching another stone), leave the sheet, or cross the back line are removed.
- Only the team with the stone closest to the button scores each end — one point per stone closer than the opponent's best.
- The closest stone is crowned (♛) so the current shot is always readable.

## What's under the ice

- **Physics** — friction, spin-driven curl that grows as the stone slows, sweeping that reduces both friction and curl, and elastic stone-on-stone collisions with energy loss, integrated in substeps.
- **AI opponent** — reads the actual position every throw and chooses between a guard, a draw (allowing for its own curl), or a takeout. Three difficulties (Rookie / Pro / Champion) scale its aim and weight error.
- **Sound** — every click, sweep and score jingle is synthesized with WebAudio; there are no audio files.
- **Presentation** — pebbled ice, stone trails, collision particles, screen shake on big hits, a pulsing ring on the shot stone, and a bilingual interface.

## Run it

```bash
# just open the file, or serve it:
python3 -m http.server 8000
# then visit http://localhost:8000
```

Built with an AI coding agent for the make.fun “Make the best curling game” bounty.
