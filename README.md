# Gong Zhu tracker

A score tracker for Gong Zhu Qian Yang (拱猪), a four-player Chinese trick-taking card game. The whole tracker is one web page: [`gong-zhu-tracker.html`](gong-zhu-tracker.html).

The rules it scores by are in [RULES.md](RULES.md).

## Using it

1. Download `gong-zhu-tracker.html` and put it in its own folder.
2. Open it in Chrome or Edge.
3. When it asks, click **Choose folder** and pick the folder the file is in.

Every game you save is written to `gong-zhu-data.csv` in that folder. Each time you open the tracker, it also makes a copy called `gong-zhu-data-backup.csv`.

Other browsers can't write files to a folder. In those, use **Open CSV** to load your data and **Save CSV** before you close the page.

Your game data never leaves your computer. The page only goes online to load its fonts.

## What it does

- **Two ways to enter a game, and you can switch between them at any point.**
  - **Game summary:** after the last round, tap each scoring card and who won it.
  - **Round by round:** record every card as it's played. Tap the cards, or type a rank and then a suit (`T` is 10). Backspace undoes the last card. Before the first round, keys 1 to 4 choose who leads.
- **Selling (卖):** before a game starts, mark which cards were sold and who sold them.
- **Score sheet:** every game in a match, with running totals and a line graph of how the scores moved.
- **Stats:** per-player numbers and a table of who took which heart.
- **CSV:** download the data for one match or for all of them.

## Data format

`gong-zhu-data.csv` has one row per game. Each row records:

- When the match started and the game number.
- The four players, in seat order.
- Who won each of the 16 scoring cards, and which cards were sold and by whom.
- Each player's points for that game and their running total.
- The match's rules.
- For games entered round by round, every card in the order it was played.

This repository doesn't include anyone's game records: `.gitignore` leaves out every `.csv` file.

## License

MIT: see [LICENSE](LICENSE).
