# Retro Arcade

A neon arcade hub — 18 games, one cabinet. Open `index.html` and play.

## Games

| # | Game | Notes |
|---|------|-------|
| 1 | 🎲 Dice & Boxes Duel | 2-player hotseat board duel |
| 2 | 🧪 Elemental Merge | Merge units, fight waves, defend your base |
| 3 | 💣 Bomb Battle | Neon paddle duel vs the CPU |
| 4 | 🕵️ Clue Hunt | Terminal mystery — solo works anywhere; multiplayer needs its server (`bash games/clue-hunt/start.sh`) |
| 5 | 🗼 GameTower | 20 floors of arcade challenges, 3 lives |
| 6 | 🐛 Chaos Bug Hunt | Jet shooter — hunt the bugs, beat the boss |
| 7 | 🧙 Hogwarts Game Room | Hosted at [jianran.github.io/hogwarts-game-room](https://jianran.github.io/hogwarts-game-room/) |
| 8 | ⛄ Snowman Bros | Platformer for 1–2 players |
| 9 | ♞ Neon Chess | Classic chess — 2P hotseat or VS CPU (4 levels incl. Master), full rules: castling, en passant, promotion |
| 10 | 😈 DOOM | Neon arena shooter — waves of demons, weapon drops, rarity loot |
| 11 | 🐉 Creature Clash | Draft a trio and battle with attribute matchups — attack, swap, self-destruct |
| 12 | 🐲 Dragon Flight | Flappy dragon — dodge obstacles, grab rings, solo or up to 3 players |
| 13 | 🚀 Rocket Forge | Design rockets from parts, fly to the Kármán line — heat, debris, parachute landing |
| 14 | 🐠 Aquarium Empire | Feed 41 fish species, open mystery packs, grow an idle empire — works fully offline |
| 15 | ⭕ Neon Tic-Tac-Toe | Three in a row — 2P hotseat or VS CPU; ties grow the board and the win line |
| 16 | 🔴 Neon Connect-4 | Four in a row — 2P hotseat or VS CPU (easy or alpha-beta hard) |
| 17 | ⚡ Quidditch Snitch Rush | Catch the snitch in 30s — a warm-up that leads into the Hogwarts Game Room |
| 18 | 🌊 Half-Blood Defense | A Percy Jackson fan game — water-blast monsters before they cross the camp border |

## Tokens

- 5 free tokens per day — unused ones stack up
- Elemental Merge, Chaos Bug Hunt, DOOM, Aquarium Empire, and Snowman Bros cost 3 tokens; all other games cost 1
- Buy 5 tokens for ₩1,000 in the Token Shop (🪙 button, top right) — via Toss Payments once automatic payments are switched on; until then the honor-system "I've paid" button works, optionally enforced with signed top-up codes from `topup.html`
- Automatic verified payments are built and ready (Supabase backend + PayPal checkout; an Alipay 当面付 variant also lives in the repo) — see `SETUP.md`
- Top-up codes: the arcade owner generates redeem links/strings with the private `topup.html` generator (kept out of this repo on purpose). The public site only holds the verification key, so codes can't be forged from the source. Each purchase gets a unique one, works once per device, and expires after a day.
- Balances live in Supabase (server-side) once the backend is enabled; the offline fallback uses localStorage per browser.

## Run locally

Double-click `index.html`, or serve it:

```bash
bash start.sh          # → http://127.0.0.1:8137/
```

Keys `1`–`18` launch games from the hub.
