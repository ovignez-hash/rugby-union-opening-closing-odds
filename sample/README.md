# Rugby Union Opening & Closing Odds — Pinnacle, Bet365 and 15 more books (2016–2026)

10,500 rugby union matches of 12 competitions, February 6, 2016 to November 30, 2026: the opening and the closing price of 17 bookmakers on the match result, the handicap and the total points, plus the first half at Pinnacle. Every price comes with the time it was recorded (UTC). Two tables, one row per match, joined on `match_id`.

## At a glance

|  |  |
|---|---|
| Matches | 10,500 |
| Competitions | Top 14 · Pro D2 · Premiership · United Rugby Championship · Champions Cup · Challenge Cup · Super Rugby · Six Nations · Rugby Championship · World Cup · International tests · Lions tours and representative matches |
| Main table | 11 books: Pinnacle · Bet365 · Betclic · Betsson · William Hill · Betway · BetVictor · 888sport · bwin · 10bet · Unibet |
| UK books table | 5,216 matches (2016 to 2018, then since 2024), 6 more books: Midnite · Betfred · Paddy Power · Sky Bet · Spreadex · Betfair Exchange |
| Markets | 1X2 · 2-way match winner · handicap · total points · Pinnacle: also first-half winner, handicap and total |
| Prices | 1,078,788 decimal odds, each with its UTC time |
| Results | Half-time (10,489 matches), 80 minutes, extra time, final |

**Coverage differs a lot from one book to the next, and from one season to the next: read the two tables below before you buy.**

## Files

| File | Content |
|---|---|
| Rugby_Union_Opening_Closing_Odds.csv / .xlsx | Main table: 10,500 rows, 305 columns. |
| Rugby_Union_UK_Books_Opening_Closing_Odds.csv / .xlsx | UK books table: 5,216 rows, 93 columns. |
| README.md | This file. |
| MANIFEST.csv | Rows, size and SHA-256 of each file. |

CSV: comma-separated, UTF-8 with BOM, "." decimals. XLSX: typed (numbers are numbers, text stays text), header frozen, filters on.

```python
import pandas as pd
odds = pd.read_csv("Rugby_Union_Opening_Closing_Odds.csv", dtype={"match_id": str})
uk = pd.read_csv("Rugby_Union_UK_Books_Opening_Closing_Odds.csv", dtype={"match_id": str})
both = odds.merge(uk.drop(columns=[c for c in uk.columns if c in odds.columns and c != "match_id"]), on="match_id", how="left")
```

## Matches

| Competition | Seasons | Matches | With UK books (2nd table) |
|---|---|---:|---:|
| Pro D2 | 2016/2017 to 2026/2027 | 2,463 | 1,144 |
| Top 14 | 2016/2017 to 2026/2027 | 1,880 | 953 |
| United Rugby Championship | 2016/2017 to 2026/2027 | 1,475 | 757 |
| Premiership Rugby | 2016/2017 to 2026/2027 | 1,243 | 547 |
| Super Rugby | 2016 to 2026 | 1,150 | 665 |
| International Tests | 2016 to 2026 | 637 | 375 |
| European Rugby Champions Cup | 2016/2017 to 2026/2027 | 630 | 310 |
| European Rugby Challenge Cup | 2016/2017 to 2026/2027 | 545 | 261 |
| Six Nations | 2016 to 2026 | 165 | 85 |
| Representative & Tour Matches | 2016 to 2026 | 123 | 59 |
| Rugby Championship | 2016 to 2025 | 96 | 60 |
| Rugby World Cup | 2019 to 2023 | 93 | 0 |

Men's senior rugby only. Matches that were played, and that have at least one price. The United Rugby Championship includes the Pro12, the Pro14 and the 2021 Rainbow Cup; Super Rugby includes Aotearoa and AU (2020 and 2021), Unlocked 2020, Trans-Tasman 2021 and Pacific. `tournament` names the international window or tournament (Autumn window, Nations Championship, Pacific Nations Cup, World Cup qualification, Lions tour...).

## Coverage: closing odds

Share of the matches of each season with a closing price, in %, rounded down (1 = 1 % or less). "–": none. Super Rugby and international matches are counted under their calendar year: 2021 is in 21/22.

| Book | Market | 16/17 | 17/18 | 18/19 | 19/20 | 20/21 | 21/22 | 22/23 | 23/24 | 24/25 | 25/26 | 26/27 |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Pinnacle | 2-way | – | – | – | – | 36 | 83 | 91 | 93 | 92 | 9 | – |
|  | Handicap | – | – | – | – | 39 | 96 | 97 | 99 | 96 | 9 | – |
|  | Total | – | – | – | – | 38 | 90 | 96 | 99 | 95 | 9 | – |
|  | 1st half 2-way | – | – | – | – | 37 | 89 | 96 | 91 | 88 | 9 | – |
|  | 1st half handicap | – | – | – | – | 37 | 89 | 97 | 92 | 88 | 9 | – |
|  | 1st half total | – | – | – | – | 37 | 88 | 96 | 92 | 88 | 9 | – |
| Bet365 | 1X2 | 98 | 97 | 98 | 99 | 82 | 47 | 54 | 78 | 94 | 91 | 78 |
|  | 2-way | – | – | – | 9 | 88 | 94 | 99 | 99 | 99 | 99 | 98 |
|  | Handicap | 80 | 71 | 71 | 99 | 95 | 94 | 99 | 99 | 99 | 99 | 99 |
|  | Total | 84 | 85 | 85 | 89 | 93 | 92 | 95 | 99 | 99 | 99 | 99 |
| Betclic | 1X2 | – | 53 | 97 | 97 | 88 | 91 | 96 | 99 | 40 | – | – |
| Betsson | 1X2 | – | – | – | – | – | – | 81 | 94 | 36 | 11 | 1 |
|  | 2-way | – | – | – | – | – | – | 66 | 90 | 34 | 10 | 5 |
|  | Handicap | – | – | – | – | – | – | 60 | 78 | 12 | – | 6 |
|  | Total | – | – | – | – | – | – | 52 | 31 | 1 | – | 2 |
| William Hill | 1X2 | 98 | 79 | 57 | 97 | 91 | 89 | 94 | 97 | 98 | 33 | 86 |
|  | Handicap | 76 | 59 | 36 | 79 | 78 | 75 | 77 | 93 | 96 | 21 | 29 |
|  | Total | – | – | – | – | – | – | – | – | – | 18 | 73 |
| Betway | 1X2 | 96 | 95 | 95 | 96 | 91 | 89 | 97 | 96 | 96 | 72 | 89 |
|  | Handicap | 77 | 80 | 83 | 88 | 92 | 91 | 98 | 98 | 96 | 94 | 95 |
|  | Total | 75 | 75 | 77 | 80 | 91 | 90 | 98 | 97 | 94 | 93 | 94 |
| BetVictor | 1X2 | 95 | 94 | 93 | 16 | – | – | – | – | – | 80 | 97 |
|  | Handicap | 59 | 55 | 57 | 34 | 84 | 92 | 97 | 98 | 98 | 47 | 96 |
|  | Total | 52 | 47 | 48 | 22 | 82 | 92 | 97 | 98 | 98 | 97 | 96 |
| 888sport | 1X2 | 94 | 93 | 87 | 84 | 80 | 75 | 97 | 94 | 93 | 90 | 88 |
|  | Handicap | 95 | 93 | 88 | 79 | 72 | 76 | 96 | 96 | 95 | 95 | 89 |
|  | Total | 74 | 70 | 72 | 75 | 64 | 20 | – | – | – | 58 | 87 |
| bwin | 1X2 | 95 | 92 | 94 | 97 | 91 | 92 | 55 | 86 | 98 | 66 | 47 |
|  | Handicap | 8 | 45 | 65 | 72 | 86 | 86 | 91 | 11 | 1 | 56 | 49 |
|  | Total | 53 | 30 | 25 | – | – | – | – | 57 | 1 | 1 | – |
| 10bet | 1X2 | 92 | 91 | 96 | 97 | 90 | 91 | 98 | 17 | 88 | 91 | 57 |
|  | Handicap | 76 | 79 | 96 | 97 | 69 | 39 | 98 | 17 | 61 | 68 | 39 |
|  | Total | 69 | 74 | 80 | 80 | 71 | 88 | 96 | 12 | – | 19 | 35 |
| Unibet | 1X2 | – | – | – | – | – | – | 81 | 63 | 86 | 97 | 94 |
|  | Handicap | – | – | – | – | – | – | 80 | 90 | 89 | 6 | – |
|  | Total | – | – | – | – | – | – | 62 | 75 | 69 | 5 | – |

**UK books table** (same base: all the matches of the season)

| Book | Market | 16/17 | 17/18 | 18/19 | 23/24 | 24/25 | 25/26 | 26/27 |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| Midnite | 1X2 | – | – | – | – | 75 | 95 | 89 |
|  | Handicap | – | – | – | – | 75 | 97 | 88 |
| Betfred | 1X2 | 71 | 67 | 13 | – | – | 1 | 67 |
|  | Handicap | – | – | – | – | 77 | 89 | 20 |
|  | Total | 16 | 7 | 1 | 18 | 64 | 63 | 65 |
| Paddy Power | 1X2 | 86 | 96 | 39 | – | – | 84 | 93 |
| Sky Bet | 1X2 | – | – | – | – | – | 55 | 92 |
|  | Total | – | – | – | – | – | 54 | 92 |
| Spreadex | 1X2 | – | – | – | – | – | 69 | 94 |
|  | Handicap | – | – | – | 15 | 93 | 99 | 98 |
| Betfair Exchange | 1X2 | 55 | 46 | 2 | – | – | – | 37 |

## Coverage: opening odds

| Book | Market | 16/17 | 17/18 | 18/19 | 19/20 | 20/21 | 21/22 | 22/23 | 23/24 | 24/25 | 25/26 | 26/27 |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Pinnacle | 2-way | – | – | – | – | 36 | 83 | 91 | 94 | 93 | 9 | – |
|  | Handicap | – | – | – | – | 38 | 96 | 97 | 99 | 96 | 9 | – |
|  | Total | – | – | – | – | 38 | 90 | 96 | 99 | 95 | 9 | – |
|  | 1st half 2-way | – | – | – | – | 37 | 89 | 96 | 91 | 88 | 9 | – |
|  | 1st half handicap | – | – | – | – | 37 | 89 | 97 | 92 | 89 | 9 | – |
|  | 1st half total | – | – | – | – | 37 | 88 | 96 | 92 | 89 | 9 | – |
| Bet365 | 1X2 | 96 | 95 | 96 | 99 | 84 | 48 | 54 | 80 | 95 | 92 | 79 |
|  | 2-way | – | – | – | 9 | 88 | 94 | 99 | 99 | 99 | 99 | 99 |
|  | Handicap | 52 | – | 1 | 86 | 95 | 94 | 99 | 99 | 100 | 99 | 99 |
|  | Total | 84 | 80 | 82 | 89 | 93 | 92 | 95 | 99 | 99 | 99 | 99 |
| Betclic | 1X2 | – | 53 | 97 | 99 | 88 | 91 | 97 | 99 | 40 | – | – |
| Betsson | 1X2 | – | – | – | – | – | – | 81 | 94 | 36 | 11 | 1 |
|  | 2-way | – | – | – | – | – | – | 66 | 90 | 34 | 10 | 5 |
|  | Handicap | – | – | – | – | – | – | 60 | 78 | 12 | – | 6 |
|  | Total | – | – | – | – | – | – | 52 | 31 | 1 | – | 2 |
| William Hill | 1X2 | 98 | 81 | 58 | 98 | 92 | 92 | 98 | 97 | 98 | 35 | 85 |
|  | Handicap | 77 | 60 | 36 | 80 | 78 | 76 | 78 | 93 | 96 | 33 | 85 |
|  | Total | – | – | – | – | – | – | – | – | – | 19 | 82 |
| Betway | 1X2 | 97 | 95 | 95 | 97 | 92 | 89 | 97 | 97 | 96 | 79 | 90 |
|  | Handicap | 77 | 80 | 84 | 89 | 93 | 92 | 98 | 98 | 97 | 95 | 96 |
|  | Total | 75 | 75 | 78 | 81 | 91 | 90 | 98 | 97 | 95 | 94 | 95 |
| BetVictor | 1X2 | 95 | 91 | 91 | 17 | – | – | – | – | – | 79 | 96 |
|  | Handicap | 59 | 56 | 57 | 37 | 84 | 93 | 98 | 99 | 99 | 47 | 98 |
|  | Total | 51 | 47 | 48 | 21 | 82 | 92 | 97 | 98 | 98 | 97 | 96 |
| 888sport | 1X2 | 95 | 94 | 94 | 95 | 90 | 79 | 96 | 96 | 96 | 92 | 90 |
|  | Handicap | 95 | 95 | 95 | 96 | 85 | 81 | 96 | 98 | 98 | 96 | 92 |
|  | Total | 74 | 69 | 73 | 76 | 64 | 20 | – | – | – | 58 | 88 |
| bwin | 1X2 | 97 | 94 | 95 | 98 | 92 | 92 | 56 | 87 | 98 | 68 | 71 |
|  | Handicap | 8 | 45 | 66 | 72 | 87 | 86 | 91 | 11 | 1 | 57 | 73 |
|  | Total | 54 | 30 | 25 | – | – | – | – | 57 | 1 | 1 | – |
| 10bet | 1X2 | 93 | 91 | 96 | 98 | 91 | 92 | 98 | 17 | 88 | 94 | 59 |
|  | Handicap | 77 | 79 | 96 | 97 | 71 | 39 | 98 | 17 | 61 | 68 | 39 |
|  | Total | 69 | 74 | 80 | 80 | 72 | 88 | 96 | 12 | – | 19 | 35 |
| Unibet | 1X2 | – | – | – | – | – | – | 83 | 69 | 88 | 97 | 94 |
|  | Handicap | – | – | – | – | – | – | 84 | 98 | 93 | 7 | – |
|  | Total | – | – | – | – | – | – | 63 | 76 | 71 | 5 | – |

**UK books table**

| Book | Market | 16/17 | 17/18 | 18/19 | 23/24 | 24/25 | 25/26 | 26/27 |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| Midnite | 1X2 | – | – | – | – | 75 | 96 | 89 |
|  | Handicap | – | – | – | – | 75 | 97 | 90 |
| Betfred | 1X2 | 71 | 67 | 14 | – | – | 1 | 67 |
|  | Handicap | – | – | – | – | 80 | 93 | 21 |
|  | Total | 16 | 7 | 1 | 18 | 64 | 63 | 65 |
| Paddy Power | 1X2 | 86 | 96 | 39 | – | – | 84 | 94 |
| Sky Bet | 1X2 | – | – | – | – | – | 55 | 92 |
|  | Total | – | – | – | – | – | 54 | 93 |
| Spreadex | 1X2 | – | – | – | – | – | 70 | 95 |
|  | Handicap | – | – | – | 15 | 93 | 99 | 99 |

## How the prices are defined

- **Opening**: the first price the book published on that market. **Closing**: the last price before kickoff. A price is recorded when it changes: an old time means a price that no longer moved.
- **1X2 and 2-way**: two different bets. In the 1X2 the draw is a third outcome; in the 2-way winner market (`ml`) the bet is void or settled by the book's own rule if the match is drawn. Do not mix them.
- **Handicap and total**: the main line of each book, that is the line whose two prices are closest to 50/50. The line can differ from one book to the next, and between the opening and the closing: each has its own `_line` column. The handicap is given for the home team: -7.5 means the home team starts 7.5 points down.
- **Settlement**: the 1X2, the handicap and the total are bets on 80 minutes plus stoppage time: `score_home_80min`, `score_away_80min` and `result_80min` hold that score. Pinnacle is the exception: the scores it settled on include extra time and golden points (`score_*_final`), which changes the score on 9 matches of this file (12 went to extra time with a Pinnacle price).
- **Decimal odds**, as the book displays them: two decimals, three at Pinnacle and for Bet365 prices below 1.01. Until December 3, 2022, one of our records cut the Bet365 prices to two decimals instead of rounding them: 12,128 of them were put back to the book's own rounding (1.90 became 1.91, 2.37 became 2.38).
- **Times** are UTC, ISO 8601 with the T and the Z.

How long before kickoff, by book:

| Book | Market | Opening published (median) | Closing recorded (median) | Closing older than 24 h |
|---|---|---:|---:|---:|
| Pinnacle | 2-way | 34 h before | 2 min before | 0 % |
| Pinnacle | Handicap | 65 h before | 2 min before | 0 % |
| Bet365 | 1X2 | 4 days before | 4 h before | 20.0 % |
| Bet365 | Handicap | 4 days before | 51 min before | 8.9 % |
| Betclic | 1X2 | 4 days before | 2 h before | 7.2 % |
| Betsson | 1X2 | 44 h before | 1 min before | 2.2 % |
| Betsson | Handicap | 3 days before | 8 min before | 1.0 % |
| William Hill | 1X2 | 4 days before | 10 h before | 36.8 % |
| William Hill | Handicap | 25 h before | 7 h before | 19.1 % |
| Betway | 1X2 | 3 days before | 28 min before | 13.1 % |
| Betway | Handicap | 3 days before | 90 min before | 10.7 % |
| BetVictor | 1X2 | 4 days before | 3 h before | 16.8 % |
| BetVictor | Handicap | 4 days before | 13 min before | 10.1 % |
| 888sport | 1X2 | 4 days before | 2 h before | 4.6 % |
| 888sport | Handicap | 3 days before | 3 h before | 7.7 % |
| bwin | 1X2 | 3 days before | 16 h before | 39.8 % |
| bwin | Handicap | 51 h before | 11 h before | 36.1 % |
| 10bet | 1X2 | 3 days before | 77 min before | 6.8 % |
| 10bet | Handicap | 53 h before | 2 h before | 8.8 % |
| Unibet | 1X2 | 3 days before | 3 h before | 2.2 % |
| Unibet | Handicap | 59 h before | 4 h before | 5.5 % |
| Midnite | 1X2 | 4 days before | 13 min before | 0.8 % |
| Midnite | Handicap | 4 days before | 23 min before | 1.6 % |
| Betfred | 1X2 | 4 days before | 2 h before | 19.0 % |
| Betfred | Handicap | 4 days before | 23 min before | 1.1 % |
| Paddy Power | 1X2 | 5 days before | 2 h before | 9.0 % |
| Sky Bet | 1X2 | 5 days before | 3 h before | 1.5 % |
| Spreadex | 1X2 | 27 h before | 21 min before | 3.6 % |
| Spreadex | Handicap | 27 h before | 49 min before | 6.6 % |
| Betfair Exchange | 1X2 | – | 3 min before | 0.1 % |

## How the file was checked

- Every set of prices is complete and plausible: no missing side, no margin outside 0 to 18 % on two-way markets or -1 to 24 % on the 1X2.
- Wherever at least three other books priced the match, each price was compared with their median: 197 closing sets contradicted by the others, or old and far from them, were left empty, as well as 101 openings that were clearly a mistake of the book, 13 handicaps whose sign went against the winner market of the same book, and 3 1X2 sets with an impossible draw price. Each price was then compared with what the other books showed at the same moment: 75 more sets, contradicted by at least two books and backed by none, were left empty. A handicap line of 0 recorded instead of the real one (Betfred, 888sport, Betway) is never used. When the source had swapped the draw and the outsider of a 1X2, the two prices were put back in place (23 sets). An early opening that the book then moved step by step is kept: it was a real price.
- At every book, the favourite of the closing odds won 73 to 78 % of the matches, about what its prices announce: home and away are the right way round.
- Final scores and half-times were compared with up to three other sources; the half-time given is the one most sources agree on.
- No opening after its closing, no duplicated match.

## Said plainly, before you pay

- **Pinnacle runs from January 1, 2021 to June 14, 2025.** Nothing before, nothing after.
- **Bet365** runs over the whole period. Its handicap has almost no opening between December 2016 and April 2019 (1,880 matches with a closing only). Its 1X2 is missing on about half of the matches between May 2021 and November 2023, when the 2-way market was shown instead: use the 2-way there (from June 2020). On 2,126 of the 34,383 closings, most of them before 2020, the last pre-match price is not in the record: the price displayed at kickoff is given instead.
- **Betclic** runs from November 2017 to November 2024, 1X2 only. **Betsson**: good in 2022/23 and 2023/24, partial in 2024/25, a few matches since.
- **William Hill, Betway, BetVictor, 888sport, bwin and 10bet** start in February 2016, **Unibet** in July 2022. The holes to know: BetVictor has no 1X2 between October 2019 and August 2025, and almost nothing at all between October 2019 and July 2020; William Hill has almost nothing between March and October 2018, nothing between October 2025 and March 2026, and no total before April 2026; 888sport has no total between November 2021 and October 2025; Unibet has no handicap and no total after early September 2025; bwin has few totals, few handicaps before December 2017, none or almost between July 2023 and July 2025, and almost no 1X2 in the first half of 2023 and from March to July 2026; 10bet has almost nothing between September 2023 and May 2024, no handicap between April 2021 and January 2022, and no total between September 2023 and January 2026.
- **The UK books table has two periods.** 2016 to 2018: Betfred, Paddy Power and Betfair Exchange (2 matches of February 2019 also have a Betfred opening). Since 2024: Betfred handicap and total from September and February 2024 (its 1X2 is back in June 2026, and its handicap stops at the same time), Spreadex handicap from April 2024 and 1X2 from October 2025, Midnite from September 2024, Paddy Power from August 2025, Sky Bet from November 2025, Betfair Exchange from September 2026. Since September 2025, Sky Bet, Midnite and Paddy Power have at times offered a much longer price than the others on the draw (more than 1.5 times their median on 111, 93 and 47 closings): these are the prices of the books.
- **Betfair Exchange**: closing 1X2 only, on 1,301 matches, back prices as displayed on the exchange, commission not deducted.
- **Prices that stood still**: some books, above all bwin, William Hill and Bet365, leave a rugby price untouched for a day or more. The last column of the table above says how often. Against the other books, those old closings are almost as accurate as the fresh ones, but filter on the `_close_utc` columns if you need prices taken minutes before kickoff.
- **Closings are older before 2020**: 16 to 19 % of them, depending on the season, were recorded more than 24 hours before kickoff, against 6 to 11 % since. On the 1X2: 55 % against 27 at William Hill, 49 against 33 at bwin, 30 against 3 at Betway.
- **10bet, European cups, October 2016 to December 2017**: on 94 closings the draw is much shorter than at the other books, usually between 9 and 15 against 21. The home and away prices agree with the others. We could not prove a mistake, so the prices are given as recorded.
- **Uneven lines**: when the balanced line of a book is not in the record, the closest one is given, with uneven prices such as 1.62 / 2.25: 230 of the 1,764 Betfred closing handicaps (405 of 1,829 openings), 226 of the 2,677 at Unibet, 192 of the 7,741 at BetVictor and 316 of the 9,384 at 888sport, these last two mostly before 2020.
- **Closings recorded in the two minutes after the scheduled kickoff**: 445 sets out of 228,604. Most of the time the match started a little late; a few are the first price of the live market. The `_close_utc` column tells which.
- **Matches with no price at all are not in the file**: 74 matches, mostly minor tests, and a few Pro D2 matches of 2016 to 2019. They are in our Rugby Union Stats & Game Info file, with the same `match_id`.
- **Extra time**: 21 matches. 7 were still level after it: Munster – Toulouse (May 7, 2022; Toulouse won 4-2 on place kicks), Biarritz – Bayonne (June 12, 2021; Biarritz won on place kicks), Sharks – Munster (May 31, 2025; Sharks won 6-4 on place kicks), Toulon – Lyon (May 18, 2018) and Exeter – Montpellier (April 2, 2023), both decided on the number of tries, and two draws of the Super Rugby season, Rebels – Reds (July 10, 2020) and Western Force – Hurricanes (April 19, 2025). `score_*_final` includes extra time, not the kicks.
- **Premiership 2022/23**: 7 matches played by Wasps and Worcester before they left the league are in the file, although their results were later removed from the table.
- **No player props, no try markets, no live odds.** They exist for some books and seasons: ask for a custom extract.

## Column dictionary

| Column | Meaning |
|---|---|
| `match_id` | Unique id of the match, text. Same id in the two tables and in our Rugby Union Stats & Game Info file. |
| `competition / tournament / fixture_type` | Competition; tournament or test window; Club, Test or Representative. |
| `season / round` | 2024/2025 form for the northern club competitions, 2025 for Super Rugby and international rugby. Round number of the regular season (`Pool stage` for the 2019 World Cup), then the knockout stage: Round of 16, Quarter-final (it includes the play-off ties before the semi-finals), Semi-final, Final, and the matches for 3rd, 5th and 7th place. `Play-off`: last qualification ties for the Champions Cup. `Access Match`: promotion or relegation tie between the Top 14 and Pro D2, or Pro D2 and the division below. `Game 1` to `Game 4` and `First Test` to `Fourth Test`: the 2026 New Zealand tour of South Africa. `2nd v 2nd` to `6th v 6th`: last weekend of the 2026 Nations Championship. Empty for the tests played outside a tournament. |
| `kickoff_utc / kickoff_epoch` | Scheduled kickoff, ISO 8601 UTC and epoch seconds. |
| `home_team_id / home_team / away_team_id / away_team` | Teams, one name and one id each over the whole file. |
| `score_*_h1 / score_*_h2` | Points scored in each half. Empty when the half-time score is not known. |
| `score_*_80min / result_80min` | Score after 80 minutes, and H, D or A. The score these markets settle on. |
| `score_*_extra_time / score_*_final / result_final / went_to_extra_time` | Points in extra time, final score (place kicks not included), result, 1 when extra time was played. |
| `{book}_1x2_{open|close}_{home|draw|away}` | 1X2 prices. |
| `{book}_ml_{open|close}_{home|away}` | 2-way match winner prices. |
| `{book}_handicap_{open|close}_{line|home|away}` | Handicap of the home team, and the two prices. |
| `{book}_total_{open|close}_{line|over|under}` | Total points line, and the two prices. |
| `pinnacle_h1_...` | The same markets on the first half, Pinnacle only. |
| `..._utc` | Time the price was recorded. |
| empty cell | No price known. A gap is never filled with an estimate. |

`{book}`: pinnacle, bet365, betclic, betsson, williamhill, betway, betvictor, 888sport, bwin, 10bet, unibet; second table: midnite, betfred, paddypower, skybet, spreadex, betfair_exchange.

## Monthly updates

This file runs through November 30, 2026. The monthly updates subscription adds the new matches month by month, starting with December 2026: same columns, ready to append.

## License

Single commercial user. Use the data as you wish, including the models, predictions and products you sell. Redistribution and resale of the files, or of the raw data in another format, are not permitted.

A question, an invoice or a custom extract: contact@oliviersportsdata.com

Olivier Sports Data — From Chicken Area 🐔
