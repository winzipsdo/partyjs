<div align="center">

<img src="public/partyjs.svg" width="72" alt="PartyJS logo" />

# PartyJS

**One phone, a table of friends, ten party games. No app, no sign-up.**

Open the link, pass the phone around, and play.

[**▶ Play now: winzipsdo.github.io/partyjs**](https://winzipsdo.github.io/partyjs/)

</div>

<p align="center">
  <img src=".github/screenshots/home.jpg" width="200" alt="Game picker" />
  <img src=".github/screenshots/crocodile-dentist.jpg" width="200" alt="Crocodile Dentist" />
  <img src=".github/screenshots/russian-roulette.jpg" width="200" alt="Russian Roulette" />
  <img src=".github/screenshots/othello.jpg" width="200" alt="Othello" />
</p>

## The games

| | Game | What it's for |
|---|---|---|
| 🎲 | [Dice Roll](https://winzipsdo.github.io/partyjs/dice-roll/) | Forgot the dice? Tap to roll, with history and stats. |
| 🔫 | [Russian Roulette](https://winzipsdo.github.io/partyjs/russian-roulette/) | Six chambers, one bullet. Pass the phone and pull the trigger. |
| 🃏 | [Liar Card](https://winzipsdo.github.io/partyjs/liar-card/) | Draw a card in secret and bluff your way through. |
| 🦷 | [Crocodile Dentist](https://winzipsdo.github.io/partyjs/crocodile-dentist/) | Press the teeth one by one. One of them bites. |
| 🎨 | [Color Memory](https://winzipsdo.github.io/partyjs/color-memory-quest/) | Two players race to flip the right colors. |
| ⚫ | [Gomoku](https://winzipsdo.github.io/partyjs/gomoku/) | Five in a row, two players on one screen. |
| ⚪ | [Othello](https://winzipsdo.github.io/partyjs/othello/) | Flip to conquer, with undo and game history. |
| 🔢 | [Schulte Table](https://winzipsdo.github.io/partyjs/schulte-table/) | Find 1 to 25 as fast as you can. |
| ⚔️ | [Schulte Battle](https://winzipsdo.github.io/partyjs/schulte-battle/) | Head-to-head Schulte with a 30-second life clock and power-ups. |
| 🧘 | [Kegel Trainer](https://winzipsdo.github.io/partyjs/kegel-trainer/) | A daily follow-along timer. Not a party game, but it lives here too. |

Everything runs in the browser and works on phones and desktops.

## Run it locally

```bash
git clone https://github.com/winzipsdo/partyjs.git
cd partyjs
pnpm install
pnpm dev
```

`pnpm build` writes the static site to `docs/`, which GitHub Pages serves. Each game gets its own prerendered HTML page and an entry in the sitemap.

## Built with

React 18, TypeScript, Vite, Tailwind CSS, shadcn/ui, TanStack Router, Zustand and PixiJS. Most of the code was written with AI pair-programming (Cursor and Claude Code).

## License

[MIT](LICENSE)
