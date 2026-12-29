# Gong Zhu Qian Yang: house rules

These are the rules our table plays Gong Zhu (拱猪, "chase the pig") by. The tracker in this repository scores games by these rules.

**Words used here**

- A **round** is one trick: each player plays one card.
- A **game** is one deal: 13 rounds, until every card has been played.
- A **match** is a run of games that ends when someone's total reaches −1000.

## Players and cards

- 4 players and a standard 52-card deck, without jokers.
- Each player is dealt 13 cards.
- Aces are high. There are no trumps.

## Playing a round

1. The leader plays any card.
2. Each other player plays one card in turn. If you have a card of the suit that was led, you must play one. If you don't, you can play any card.
3. The highest card of the suit led wins the round, and its winner takes all four cards.
4. The winner leads the next round.

The game ends after the 13th round. Agree before the match who leads the first round and which way play goes round the table. The tracker asks for both when you enter a game round by round.

## The scoring cards

Only 16 cards score. Every other card is worth nothing.

| Card | Name | Points |
|---|---|---|
| Q♠ | 猪 zhu, the pig | −100 |
| J♦ | 羊 yang, the sheep | +100 |
| 10♣ | 变压器 bian ya qi, the transformer | Doubles your score (see below) |
| A♥ | 红桃 hong tao, hearts | −50 |
| K♥ | | −40 |
| Q♥ | | −30 |
| J♥ | | −20 |
| 10♥, 9♥, 8♥, 7♥, 6♥, 5♥ | | −10 each |
| 4♥, 3♥, 2♥ | | 0 |

All 13 hearts together come to −200.

## Scoring a game

At the end of each game, every player scores the scoring cards they won in it, whichever round they won them in.

### The transformer (10♣)

- If you won the transformer and **any** other scoring card in the same game, it doubles your score for that game. This counts every card you won in that game, before or after you took the transformer. A 0-point heart counts as another scoring card.
- If the transformer is the only scoring card you won, it's worth **+50**.

### Taking all the hearts (全红)

- If you win all 13 hearts, they score **+200** instead of −200.
- The pig still counts −100 against you. The exception is if you won all 16 scoring cards: all the hearts, the pig, the sheep and the transformer. Then the pig counts **+100**.
- The transformer still doubles your score as usual.

### Selling (卖)

Before the first card of a game is played, players can sell (卖) scoring cards. Whoever holds the pig, the sheep or the transformer can sell it. The hearts can be sold as a set; in our games, whoever held the A♥ sold them. Selling makes the card count for more, for whoever wins it:

| Sold | Effect |
|---|---|
| The pig | −200 |
| The sheep | +200 |
| The transformer | Multiplies by 4 instead of 2, or +100 if it's your only scoring card |
| The hearts | Each heart counts double: A♥ −100, K♥ −80, Q♥ −60, J♥ −40, 10♥ to 5♥ −20 each, 4♥ to 2♥ still 0 |

Sold hearts always count against you, even if one player wins all 13; together they come to −400. A player who wins all 16 scoring cards still gets the pig as +100 when the hearts were sold.

The tracker records which player sold each card.

### Order of working out a score

1. **Hearts:** add up the hearts you won, doubled if they were sold. If you won all 13 unsold hearts, score +200 for them instead.
2. **Pig:** add −100, or −200 if it was sold. If you won all 16 scoring cards, add +100 instead (+200 if it was sold).
3. **Sheep:** add +100, or +200 if it was sold.
4. **Transformer:** if you also won any other scoring card, multiply your total by 2 (by 4 if it was sold). Otherwise score +50 (+100 if it was sold).

### Examples

Each of these was checked against the tracker's scoring.

| What one player won in a game | Score |
|---|---|
| K♥, Q♥, 5♥ and the pig | −180 |
| The same, plus the transformer | −360 |
| The same, with the transformer sold | −720 |
| Only the transformer | +50 |
| The transformer and the 2♥ | 0 |
| The sheep and the transformer | +200 |
| All 13 hearts | +200 |
| All 13 hearts and the pig | +100 |
| All 13 hearts and the pig, with the pig sold | 0 |
| All 16 scoring cards | +800 |
| All 16 scoring cards, with the pig sold | +1000 |
| The K♥, with the hearts sold | −80 |
| All 13 hearts, with the hearts sold | −400 |
| All 16 scoring cards, with the hearts sold | −400 |

## Winning and losing a match

- Keep a running total for each player across the games of a match.
- The match ends with the first game after which anyone's total is −1000 or lower.
- Whoever has the lowest total at that point loses the match and is the pig (猪).

The tracker marks that game but lets you keep playing.

## Changing the rules in the tracker

Under **Rules and players**, each match keeps its own settings. You can change:

- The heart values. There's also a "face value" preset.
- The points for the pig, the sheep, and the transformer when it's a player's only scoring card.
- Whether all 13 hearts score plus.
- Whether the pig also turns plus for a player who wins all 13 hearts, without needing all 16 scoring cards.
- Whether selling is allowed.
- The losing score. Leave it empty to play with no limit.

When you change a match's rules, the tracker rescores every game in that match.
