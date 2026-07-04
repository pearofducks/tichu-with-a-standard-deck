# Tichu — Standard 52-Card Deck Port

> A complete port of the classic partnership climbing game **Tichu** to a single
> standard deck of playing cards. **No special deck required** — you just pull the
> four `2`s and turn them into the four special cards.

|                |                                             |
| -------------- | ------------------------------------------- |
| **Players**    | 4 (two teams of 2, partners sit opposite)   |
| **Deck**       | One standard 52-card deck                   |
| **Play time**  | 45–90 minutes                               |
| **Goal**       | First team to **1000 points**               |

> [!NOTE]
> Tichu's "number cards" are already identical to a standard deck (ranks `2`–`A`
> in four suits). The **only** thing a normal deck is missing is Tichu's four
> special cards. This port solves that by removing the four `2`s and relabeling
> them — so the whole game fits in exactly **52 cards**.

---

## Table of Contents

- [What You Need](#what-you-need)
- [The Four Special Cards](#the-four-special-cards)
- [Card Ranking](#card-ranking)
- [Setup and Deal](#setup-and-deal)
- [Tichu Calls](#tichu-calls)
- [Card Passing](#card-passing)
- [Combinations](#combinations)
- [Playing a Trick](#playing-a-trick)
- [Going Out and Double Victory](#going-out-and-double-victory)
- [Scoring](#scoring)
- [Winning the Game](#winning-the-game)
- [Rules Questions and Edge Cases](#rules-questions-and-edge-cases)
- [Companion Sheets](#companion-sheets)

---

## What You Need

1. One standard 52-card deck.
2. **Remove all four `2`s.** The remaining 48 cards (ranks `3`–`A`) are your
   **number cards**.
3. Turn the four `2`s into the four **special cards** (mark them, or see
   [`CARD-LABELS.md`](CARD-LABELS.md) for a print-and-play option):

| Card | Becomes        | Rank        | Points   |
| ---- | -------------- | ----------- | -------- |
| `2♠` | **Dragon**     | 15 (top)    | **+25**  |
| `2♥` | **Phoenix**    | wild        | **−25**  |
| `2♦` | **Mah Jong**   | 2 (bottom)  | 0        |
| `2♣` | **Dog**        | none        | 0        |

The deck is now `48 number cards + 4 special cards = 52 cards`.

> [!TIP]
> Have a couple of **jokers** handy? Use them for the **Dragon** and **Phoenix**
> (the flashiest cards) and only relabel two `2`s for the **Mah Jong** and
> **Dog**. Put the leftover two `2`s back in the box. The game plays identically.

### Point cards

Only these cards are worth anything when scoring — everything else is 0:

| Card          | Value    |
| ------------- | -------- |
| Every `5`     | 5 points |
| Every `10`    | 10 points|
| Every `K`     | 10 points|
| **Dragon**    | +25 points |
| **Phoenix**   | −25 points |

That's **100 points** on the table every hand.

---

## The Four Special Cards

<details>
<summary><b>Mah Jong</b> — the lowest card, leads first, grants a wish</summary>

<br>

- Ranks as **2** (the lowest card in the game).
- Whoever holds it **leads the very first trick** of the hand.
- When you play it, you may **make a wish** for any ordinary rank
  (e.g. *"I wish for a 9"*). The next player who is *able* to legally play that
  rank **must** do so. The wish stays active until it is fulfilled.
- You may **not** wish for a special card.
- It can be used inside a straight at the low end (`Mah Jong`-`3`-`4`-`5`-`6`).
- Worth **0** points.

</details>

<details>
<summary><b>Dog</b> — hand the lead straight to your partner</summary>

<br>

- Has **no rank** and **cannot be beaten**.
- Can only be played **when you have the lead** (starting a trick), and only
  **by itself**.
- Playing it immediately passes the lead to your **partner**. If your partner
  has already gone out, the lead passes to the next player after them.
- The "trick" collects no cards.
- Worth **0** points.

</details>

<details>
<summary><b>Phoenix</b> — the wild card</summary>

<br>

- **As a single:** it beats any single card by **+0.5** (played on a `K` it
  counts as 13.5). It **cannot** beat the Dragon. Led on its own, it counts as
  **1.5** (so any `3` or higher beats it).
- **Inside a combination** (pair, triple, full house, straight, or stairs): it
  stands in for **any rank** you need.
- It **cannot** be part of a bomb.
- Worth **−25** points. *(Yes — negative. Try not to get stuck with it.)*

</details>

<details>
<summary><b>Dragon</b> — the highest single card</summary>

<br>

- Ranks **15** — above the Ace. It is the highest single in the game.
- It is a **single only**: it cannot join a combination or a straight.
- It beats every other single, including the Ace and the Phoenix.
- **Catch:** when you win a trick with the Dragon, you must **give that entire
  trick to an opponent** of your choice.
- Worth **+25** points.

</details>

---

## Card Ranking

From highest to lowest:

```text
Dragon > A > K > Q > J > 10 > 9 > 8 > 7 > 6 > 5 > 4 > 3 > Mah Jong
```

- **Phoenix** is wild and has no fixed place (see above).
- **Dog** has no rank at all.
- **Suits do not matter** for ranking — the only time suit matters is a
  **straight-flush bomb**.

---

## Setup and Deal

1. Choose partners. **Partners sit opposite** each other, so play alternates
   opponent–partner–opponent around the table.
2. Shuffle all 52 cards. The dealer deals **8 cards** to each player, one at a
   time.
3. **Grand Tichu window:** after looking at their first 8 cards — and *before*
   receiving any more — any player may call [**Grand Tichu**](#tichu-calls).
4. Deal the remaining **5 cards** to each player (hands are now **13** cards).
5. [**Pass three cards**](#card-passing).
6. The player holding the **Mah Jong** leads the first trick.

> [!NOTE]
> The deal rotates one seat to the left each hand. Because the Mah Jong always
> leads, it doesn't actually matter who deals — rotate it for fairness.

### Table layout

Partners sit **directly across** from each other, so you always sit between your
two opponents. Play proceeds **clockwise**.

```mermaid
flowchart TB
    N["North · Team A"]:::a
    subgraph seats [" "]
      direction LR
      W["West · Team B"]:::b
      E["East · Team B"]:::b
    end
    S["South · Team A"]:::a
    N --- seats --- S
    classDef a fill:#dbeafe,stroke:#1e40af,color:#1e3a8a;
    classDef b fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d;
```

**North & South** are one team, **East & West** the other. Turn order runs
`North → East → South → West → North`.

---

## Tichu Calls

Before the hand, or early in it, you may bet that **you personally** will be the
**first player to empty your hand**. Your partner finishing first does *not*
count — it has to be you.

| Call            | When you may call it                                   | Success | Failure |
| --------------- | ------------------------------------------------------ | ------- | ------- |
| **Grand Tichu** | After seeing your first 8 cards, before the rest       | **+200**| **−200**|
| **Tichu**       | Any time before you play your **first card** this hand | **+100**| **−100**|

- The bonus (or penalty) is applied on top of your team's card points.
- You may still call regular **Tichu** after passing, and even after watching
  others make their first plays — as long as **you** haven't played a card yet.
- Only one bet per player per hand. Grand Tichu already includes the promise, so
  you don't also call Tichu.

---

## Card Passing

After everyone has their full 13-card hand, each player chooses **three cards**
and passes them out — face down, all at the same time:

- **1 card to the left-hand opponent**
- **1 card to your partner** (across the table)
- **1 card to the right-hand opponent**

In other words, **one card to each of the other three players**.

```mermaid
flowchart LR
    You(("You")):::you -->|1 card| L["Left<br/>opponent"]:::b
    You -->|1 card| P["Partner<br/>(across)"]:::a
    You -->|1 card| R["Right<br/>opponent"]:::b
    classDef you fill:#fef9c3,stroke:#a16207,color:#713f12;
    classDef a fill:#dbeafe,stroke:#1e40af,color:#1e3a8a;
    classDef b fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d;
```

Everyone passes **at the same time**, so as you give three cards away you also
receive one from each of the other three. Pick up your received cards before
anyone plays; hands return to 13.

> [!TIP]
> Passing is where partnerships are won and lost. Feed your partner power cards;
> dump your junk (and, ideally, the Phoenix) on opponents.

---

## Combinations

On their turn, a player leads **one** combination. Every follow-up play in that
trick must be the **same type and the same number of cards**, but **higher**
(bombs are the exception — see below).

| Combination            | Cards               | Example                     | Compared by      |
| ---------------------- | ------------------- | --------------------------- | ---------------- |
| **Single**             | 1                   | `Q`                         | the card         |
| **Pair**               | 2 of a rank         | `9♠ 9♦`                     | the rank         |
| **Triple**             | 3 of a rank         | `4♣ 4♥ 4♠`                  | the rank         |
| **Full House**         | triple + pair (5)   | `6 6 6` + `J J`             | the **triple**   |
| **Straight**           | 5+ in a row         | `3 4 5 6 7`                 | the highest card |
| **Stairs**             | 2+ pairs in a row   | `8 8 9 9`                   | the highest pair |
| **Bomb — Four of a Kind** | 4 of a rank      | `10 10 10 10`               | the rank         |
| **Bomb — Straight Flush** | 5+ in a row, one suit | `5♥ 6♥ 7♥ 8♥ 9♥`      | the highest card |

Notes:

- A **straight** may be any mix of suits and must be at least **5** cards.
- **Stairs** must be consecutive pairs (an even number of cards, minimum 4).
- The **Phoenix** can substitute for a missing card in any non-bomb combination.
- The **Dragon** and **Dog** are never part of a combination.

> [!IMPORTANT]
> You must match length exactly. A 6-card straight can only be beaten by a
> **higher 6-card straight**, never a 5-card or 7-card one.

### Bombs

A bomb is the trump of Tichu:

- A bomb may be played **at almost any moment — even out of turn** — to smash the
  current trick.
- A bomb beats **any** non-bomb combination, regardless of type or size.
- A **Straight Flush** beats a **Four of a Kind**. Between two of the same kind,
  the higher one wins; a longer straight flush beats a shorter one.
- The Phoenix can **never** be part of a bomb.

---

## Playing a Trick

The leader plays a combination. Going clockwise, each player either plays a
**higher combination of the same type** (or a **bomb**), or **passes**. Passing
does **not** knock you out of the trick — you may play again later in the same
trick if it comes back around.

When **three players pass in a row**, the last player to have played **wins the
trick**, collects all its cards face-down in front of them, and **leads the next
trick**.

```mermaid
flowchart TD
    Start([New trick]) --> Lead[Leader plays any combination]
    Lead --> Turn[Next player in turn order]
    Turn --> Choice{Beat the current play?}
    Choice -->|Play higher, same type| Beat[This is now the play to beat]
    Choice -->|Drop a bomb| Beat
    Choice -->|Pass| Pass[Player passes]
    Beat --> Turn
    Pass --> Check{3 passes in a row?}
    Check -->|No| Turn
    Check -->|Yes| Win[Last player to play wins the trick]
    Win --> Take[Winner takes the cards and leads next]
    Take --> Start
```

### Reminders during a trick

- **The wish** (from the Mah Jong): if you can legally play the wished rank, you
  must — even if it means breaking up a combination. You are never *forced* to
  play a bomb to satisfy a wish.
- **The Dog:** legal only as a lead; hands the lead to your partner.
- **The Dragon:** if it wins the trick, give the whole trick to an opponent.

---

## Going Out and Double Victory

Players keep playing until they run out of cards. **The order in which players go
out matters.**

- A hand ends as soon as **three players are out**. The last player still holding
  cards is the **loser** of the hand.

> [!IMPORTANT]
> **Double Victory (One-Two):** If both partners on a team go out **first and
> second** — before either opponent goes out — that team scores a flat **200
> points** for the hand, and **no card points are counted**. Any Tichu / Grand
> Tichu bonuses are still added on top.

---

## Scoring

If the hand did **not** end in a Double Victory, resolve the leftovers, then
count card points:

1. The **loser** gives all the **tricks they won** during the hand to the
   **player who went out first**.
2. The **loser** gives the **cards remaining in their hand** to the
   **opposing team**.
3. Each team totals the point cards in everything they've collected
   (`5`s, `10`s, `K`s, Dragon, Phoenix). The 100 points get split between the two
   teams.
4. Apply any **Tichu / Grand Tichu** bonuses or penalties.

<details>
<summary>Worked example</summary>

<br>

Teams: **A** = A1 + A2, **B** = B1 + B2. Out order: **A1 first**, then B1, then
A2, and **B2 last (the loser)**. A1 had called **Tichu**.

Point cards collected during play:

| Pile                     | Points |
| ------------------------ | ------ |
| A1's tricks              | 30     |
| B1's tricks              | 15     |
| A2's tricks              | 20     |
| B2's tricks (the loser)  | 25     |
| B2's leftover hand       | 10     |
| **Total**                | **100**|

Resolve the loser:

- B2's **tricks (25)** → go to first-out **A1** → Team A.
- B2's **hand (10)** → go to the opponents → Team A.

Count:

| Team | Card points                     | Tichu bonus | **Hand total** |
| ---- | ------------------------------- | ----------- | -------------- |
| A    | 30 + 20 + 25 + 10 = **85**      | +100 (A1)   | **185**        |
| B    | 15 = **15**                     | —           | **15**         |

</details>

> [!NOTE]
> Scores can go **negative** — a failed Grand Tichu is a swing of 400 points
> against the naive.

---

## Winning the Game

Play hands until at least one team reaches **1000 points**. The team with the
higher total wins.

- If both teams cross 1000 in the same hand, the **higher score** wins.
- On an exact tie, play additional hands until the tie is broken.

---

## Rules Questions and Edge Cases

<details>
<summary>Can the Phoenix beat the Dragon?</summary>

<br>

No. The Phoenix beats any *other* single by +0.5, but the Dragon is immune.
</details>

<details>
<summary>Can the Phoenix be used in a bomb?</summary>

<br>

No. Bombs (four of a kind and straight flushes) must be natural cards.
</details>

<details>
<summary>Can the Dragon be part of a straight?</summary>

<br>

No. The Dragon is a single only. Your highest straight tops out at the Ace.
</details>

<details>
<summary>What if I play the Dog but my partner has already gone out?</summary>

<br>

The lead passes to the next player *after* your partner in turn order.
</details>

<details>
<summary>How binding is a wish, exactly?</summary>

<br>

If you can make **any legal play** on the current trick that includes the wished
rank, you must — even breaking up a set to do so. If you genuinely cannot play
the rank legally, you play normally or pass. You are never forced to play a
**bomb** just to honor a wish. The wish persists across turns until someone
fulfills it.
</details>

<details>
<summary>When exactly is it too late to call regular Tichu?</summary>

<br>

The moment you play your first card of the hand. Until then — even after passing
and watching opponents lead — you may still call Tichu.
</details>

---

## Companion Sheets

- **[`PLAYER-REFERENCE.md`](PLAYER-REFERENCE.md)** — a one-page cheat sheet to
  keep at the table.
- **[`CARD-LABELS.md`](CARD-LABELS.md)** — how to convert the four `2`s into the
  special cards, plus a full deck checklist.
- **[`STRATEGY.md`](STRATEGY.md)** — how to actually win: hand evaluation,
  passing, special-card timing, and partnership play.
- **[`VARIANTS.md`](VARIANTS.md)** — rules for 2 and 3 players, plus a menu of
  house rules.

---

<sub>This is a fan-made adaptation of the card game <b>Tichu</b>, designed by Urs
Hostettler and published by Fata Morgana Spiele / Rio Grande Games. It exists so
you can play with a deck you already own. Please support the official edition.</sub>
