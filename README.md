# Pickleball Scoreboard

**Version 1.0.0**

A single-page, mobile-first scoreboard for pickleball. Tap the side that won the rally and the app keeps the score, tracks who serves, from which court, and to whom — following the USA Pickleball rules.

**Live app:** https://hsinyu-wu.github.io/pickleball-scoreboard/ (requires GitHub Pages to be enabled for this repository)

The interface is in Traditional Chinese. Everything lives in one self-contained `index.html` — no build step, no dependencies, no server.

## Features

### Two modes

| | Simple mode | Pro mode |
|---|---|---|
| Format | Singles or doubles | Singles or doubles |
| Scoring | Traditional side-out | Traditional side-out or rally scoring |
| Game length | 11 / 15 / 21 / custom, win by 2 | 11 / 15 / 21 / custom, win by 2 or 1 |
| Match length | Single game | Best of 1, 3 or 5 |
| First server | Pick a side or let the app pick at random | Pick a team or let the app pick at random |
| Names | Fixed team colours (green / orange) | Custom team and player names |
| Court view | Big scores with service-court indicators | Full court diagram with player positions and a serve arrow |
| Extras | Score correction, swap serve, server 1⇄2 | Score correction, side-out, swap server, server number, swap positions, timeouts, change ends, award a game, end the match, rally log |

### Rules engine

- **Side-out scoring:** only the serving side scores.
- **Doubles:** score is called as *server score – receiver score – server number*. Each game starts at **0-0-2** (first-server exception). After a side-out, the player in the right court serves first.
- **Positions:** the serving team switches sides after every point it wins; the receiving team never switches. When a team's score is even, the player who started the game on the right is in the right court, and on odd scores they are in the left court. The receiver is always diagonal to the server.
- **Singles:** the server serves from the right court on an even score and from the left court on an odd score.
- **Rally scoring (provisional USA Pickleball rule):** every rally scores, except that the game-winning point can only be won by the serving side. Doubles uses one server per side-out, and the score is called with two numbers.
- **End changes:** an optional reminder at the halfway point (6 / 8 / 11) in a single-game match or in the deciding game.

### Usability

- One tap per rally, with **undo** for every action, including across game boundaries.
- The app asks you to **confirm** the end of each game. You can confirm, undo the last rally, or keep playing.
- **Portrait and landscape** layouts, which switch automatically when you rotate the device. In landscape, the court is shown side by side with the service courts facing the real direction.
- Phones and tablets (iPad), including notched screens (safe-area insets).
- A **double-tap guard** stops a second tap from landing on a dialog that has just appeared.
- **Saved automatically** in the browser (`localStorage`), so a reload or accidental close doesn't lose the match.
- **Built-in issue reporting:** opens a pre-filled GitHub issue, optionally including the current match state and recent rallies.

## Usage

1. Open the live app, or download `index.html` and open it in any modern browser.
2. Choose **Simple mode** or **Pro mode** on the home screen.
3. Set up the game and choose who serves first (or tap 🎲 for a random pick).
4. During play, tap the half of the court belonging to the team that **won the rally**.
5. Use **↶ Undo** to fix mistakes, and the menu for manual corrections.

**Tip:** on a phone, use the browser's "Add to Home Screen" to launch it like an app.

## Hosting with GitHub Pages

1. Go to **Settings → Pages** in this repository.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select branch **main** and folder **/ (root)**, then click **Save**.
4. After a minute or two the app is available at `https://hsinyu-wu.github.io/pickleball-scoreboard/`.

## Development

- Everything is in `index.html`: CSS, the scoring engine and the UI.
- The scoring engine is a pure, DOM-free module exposed as `window.PB`. For example, `PB.createMatch`, `PB.startGame`, `PB.rally` and `PB.scoreCall` can be tested on their own.
- The UI re-renders from a single state object. Undo keeps a stack of state snapshots.

## Reporting issues

Use the 🐞 **report** button inside the app, or open an issue in this repository. Include the device, the screen orientation and the steps that led to the problem.

## Versioning

The app follows [Semantic Versioning](https://semver.org/). The current version is shown at the bottom of the home screen and is included automatically in issue reports. It is defined in `index.html` as `APP_VERSION`.

### Changelog

- **1.0.0** (2026-12-12) – First release:
  - Simple and Pro modes, with singles or doubles.
  - Side-out and rally scoring, with server tracking.
  - Random first server.
  - Undo and manual corrections.
  - Portrait and landscape layouts, with tablet support.
  - In-app issue reporting.

## References

- [USA Pickleball – Rules summary](https://usapickleball.org/what-is-pickleball/official-rules/rules-summary/)
- [USA Pickleball – Scoring & positioning](https://usapickleball.org/pickleball-basics/scoring-position)
