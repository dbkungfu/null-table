# NULL//TABLE

**▶ [Live demo: dbkungfu.github.io/null-table](https://dbkungfu.github.io/null-table/)**

**A game-night companion in one HTML file.** It's a score tracker, a countdown timer, a 3D dice roller and a set of table kits (teams, spinner, first player, turns and ambience music) in one, built for a phone that gets passed around the table.

Null Table has a gritty noir-meets-cyberpunk look: a dark room, a single lamp and holographic cards that flicker and glitch. There's nothing to install and no account to create, and everything except the music works without an internet connection. Open it and play.

<p>
  <img src="media/intro.gif" width="280" alt="Null Table booting up to the start page">
</p>

## Features

### Score tracker
- 2 to 12 players, each with a name, a colour and one of 80 hand-drawn noir icons: critters, heroes, myths, storybook villains and world legends (grumpy cat, brave knight, snake-hair Medusa, the big bad wolf, the Monkey King, Anubis, Zeus and friends)
- Tap a card to add or take away points on a keypad with quick ±1, ±5 and ±10 chips
- Cards re-sort by rank automatically, and the leader is called out
- Opens straight in Play mode; players are set up on the Lineup page (or with the Setup slide lock)
- Undo, a first-player marker you can pass along, highest-wins or lowest-wins scoring, and drag-to-reorder seats
- **Game Over** reveals the standings from last place to first, then saves the results as a picture to share

<p>
  <img src="media/score.gif" width="280" alt="Adding 15 points to a player and watching the cards re-rank">
</p>

### Countdown timer
- One-tap presets from 0:30 to 5:00, or set a custom time
- Keeps running while you switch to another tool
- Urgent final 10 seconds, plus an alarm when time runs out

<p>
  <img src="media/timer.gif" width="280" alt="Starting a 30-second countdown">
</p>

### 3D dice
- d4, d6, d8, d10, d12, d20 and a true 100-sided d100
- Fill the tray from gumball-style tubes, then throw them onto a physics table. Tap **Throw**, or give your phone a shake
- Fair rolls from your device's secure random number generator, with squishy see-through jelly dice
- Settled dice line up sorted by value, high to low or low to high, and the view zooms in so a few dice fill the table

<p>
  <img src="media/dicesetup.gif" width="280" alt="Choosing dice from the tubes">
  &nbsp;
  <img src="media/dice.gif" width="280" alt="Throwing six dice; the camera zooms in once they settle and line up">
</p>

### Table kits
- **Players:** the lineup, opened from the top of the start page. Add a suspect, tap a mugshot to change the name, colour or critter, and hold and drag to change seats. Every kit uses this one list
- **Teams:** split the players into 2 to 6 gangs, or deal a random seating order
- **Spin:** a spinner wheel of players or your own slices
- **First:** everyone puts a finger on the screen and the app picks who goes first
- **Turns:** whose turn it is, the round count, time used per player and an optional turn limit
- **Music:** ambience soundtracks in 11 mood tabs (fantasy, sci-fi, war, horror, mystery, calm and more) from YouTube, plus a random track roulette. Add your own YouTube links too; they're saved in your browser. Music keeps playing while you use the other tools; tap the little music note at the top right to jump back to it. It needs an internet connection and plays from the web version (YouTube won't play inside a file opened from your disk)
- **Info:** a how-to for every tool, an about page and a list of what's new

<p>
  <img src="media/lineup.gif" width="280" alt="Booking a new suspect on the lineup and dragging a mugshot to a new seat">
</p>

### Everywhere
- A single file that works fully offline (except Music)
- Phone and desktop/TV layouts, and a mute button for the sound effects
- Everything is saved in your browser, so your players, scores and dice are still there next time you open it

## How to use

The quickest way: open the **[live demo](https://dbkungfu.github.io/null-table/)** on your phone and add it to your home screen. To keep your own offline copy:

1. Download [`index.html`](index.html). You can rename it, for example to `NullTable.html`.
2. Open it in Chrome, Edge or Safari.
3. On a phone, add it to your home screen for full-screen use.

## Deploy on GitHub Pages

You can host your own copy so anyone at the table can open it from a link.

1. Fork this repository, or push its files to a repository of your own.
2. On GitHub, open the repository's **Settings** and go to **Pages**.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
4. Pick your default branch (usually `main`) and the `/ (root)` folder, then click **Save**.
5. After a minute or two, the app is live at:
   `https://<your-username>.github.io/<repository-name>/`

The app file is already named `index.html`, so no extra setup is needed.

On a phone, open the link and use **Add to Home Screen** for an app-like, full-screen experience.

## License

Null Table is licensed under the **[PolyForm Noncommercial License 1.0.0](LICENSE.md)**.

- ✅ You may use it for yourself, your family and friends, a hobby, study or research, and in schools, charities and similar organisations.
- ✅ You may change it and share it, as long as it stays non-commercial and you pass on the license and its "Required Notice" line.
- ❌ You may **not** sell it, sell copies of it or something built from it, include it in a paid product or service, or use it to make money.

For commercial use, ask the author first. [LICENSE.md](LICENSE.md) has the full terms.

Third-party parts keep their own licenses. The fonts Bebas Neue and Share Tech Mono are under the SIL Open Font License 1.1, and three.js, cannon-es and fflate are under the MIT License.

## Credits

Designed by **[dbkungfu](https://boardgamegeek.com/profile/dbkungfu)**.

Check out more apps at **[github.com/dbkungfu](https://github.com/dbkungfu/)**.
