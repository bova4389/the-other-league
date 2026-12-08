# THE OTHER LEAGUE — MASTER CONTEXT DOCUMENT
*Dynasty Fantasy Football · Sleeper Platform · Commissioner: Matt Bova*
*Last updated: June 2026 · 2026 Rookie Draft Complete · Tuesday Bot active Sep 9*

---

## LEAGUE IDENTITY

- **League Name:** The Other League
- **Platform:** Sleeper
- **League ID:** 1316225642072662016
- **Format:** Dynasty (approximately Year 4)
- **History:** League has been together ~15 years total, switched from redraft to dynasty ~3–4 seasons ago
- **Commissioner:** Matt Bova (user — this is MY league)

---

## ALL 12 TEAMS — REAL NAMES & CONTEXT

| Roster # | Owner | Team Name | Notes |
|----------|-------|-----------|-------|
| 1 | **Matt Bova** | Show Me Your Penix | Commissioner · MY TEAM |
| 2 | **Jake Bogardus (Bo)** | BoKnows723 | Co-owner: Katie (wife) · Contender |
| 3 | **Jared Hayes** | SirWinsAlot | |
| 4 | **Chris Bova** | Titsburg Feelers | Matt's brother · Contender |
| 5 | **Nick Bova** | Nabers in Paris | Matt's brother |
| 6 | **Erin Jacobs** | eejacobs | Only woman in league |
| 7 | **Jake Blackwell** | Nacua Matata | 2025 Champion 🏆 · Brother of Mitch |
| 8 | **Chris Merkel** | Your Team is the PITTsMAN | Brother of Nick Merkel · Heavy trader |
| 9 | **Mitch Blackwell** | i LOVE mendoza | Co-owner: Andrew Evans · Brother of Jake |
| 10 | **Nick Merkel** | Breeces Peanut ButterCups | Brother of Chris Merkel · Heavy trader · 2025 Consolation 🎖️ |
| 11 | **Andrew Bova** | Joshin Around | Sleeper: @TurtleNeckTie · Took over roster from Chris Jacobs (2026) |
| 12 | **Duane Gillenwater** | Enter the Maye-Trix | |

**Key relationships:**
- Matt Bova is commissioner and user I am assisting
- Chris Bova and Nick Bova are Matt's brothers
- Jake Blackwell and Mitch Blackwell are brothers
- Chris Merkel and Nick Merkel are brothers
- Jake Bogardus co-owns with wife Katie

**Tier assessment (as of 2026 post-draft):**
- **Contenders:** Chris Bova, Jake Bogardus — strongest all-around win-now rosters with depth
- **Champion:** Jake Blackwell — 2025 winner, pick 1.12 this year
- **Active traders:** Chris Merkel, Nick Merkel — most trade-active owners in the league
- **Matt (me):** Mid-tier, somewhere between contender and rebuild

---

## RIVALRY MATCHUPS

Each pair plays twice per season. Rivalry weeks are H2H only — no league median win available. Point totals serve as tiebreaker. These are must-win weeks with prize pool implications.

| Rival A | Rival B |
|---------|---------|
| Matt Bova | Duane Gillenwater |
| Jake Blackwell | Mitch Blackwell |
| Erin Jacobs | Andrew Bova |
| Chris Bova | Nick Bova |
| Chris Merkel | Nick Merkel |
| Jared Hayes | Jake Bogardus (Bo) |

**2025 Rivalry Week Results:**
1. djbogardus72 2-0 vs jhayes3134 (342.54 to 250.21)
2. jblack511 2-0 vs MJBlack (292.94 to 222.57)
3. CCJ 2-0 vs eejacobs (284.69 to 238.23)
4. NickBova 1-1 vs cbova1222 — NickBova wins overall (339.8 to 308.4)
5. MerkDaddy36 1-1 vs CHRISMERKELDUH — MerkDaddy36 wins overall (278.56 to 254.2)
6. avobttam 1-1 vs Bustersx8 — avobttam wins overall (304.35 to 287.8)

**2026 Rivalry Week Results:**
1. jblack511 2-0 vs MJBlack (324.44 to 224.44)
2. cbova1222 2-0 vs NickBova (329.86 to 256.7)
3. TurtleNeckTie 2-0 vs eejacobs (280.37 to 220.08)
4. CHRISMERKELDUH 2-0 vs MerkDaddy36 (273.8 to 252.72)
5. djbogardus72 1-1 vs jhayes3134 — djbogardus72 wins overall (298.88 to 277.46)
6. Bustersx8 1-1 vs avobttam — Bustersx8 wins overall (294.87 to 290.78)

---

## ANNUAL SCHEDULE GENERATION (12 teams · 14 weeks)

Each year Matt asks for a manually-built 14-week regular-season schedule with the same constraints. Use the structured method below — do **not** try greedy/random week-by-week construction, it explodes in output tokens and rarely converges.

### Standing requirements
1. Rivals (the 6 pairs above) play **only** in Weeks 4 and 13.
2. Every team plays every other team at least once.
3. 6 matchups per week (all 12 teams play).
4. **Restricted pairs** (one game total per season, never repeated): Chris Bova ↔ Bogardus, Nick Bova ↔ Duane, Mitch Blackwell ↔ Chris Merkel, Erin ↔ Matt.
5. No team plays the same opponent in back-to-back weeks.
6. No team plays the same opponent 3+ times.
7. Each team's 14 games = 2 vs rival (W4, W13) + 10 unique non-rival opponents + 2 extra "repeat" games against non-rival, non-restricted opponents.

### Math sanity check (always do this first)
- Total matchups: 14 × 6 = 84
- Rival matchups: 12 (6 in W4, 6 in W13)
- Unique non-rival pairs: C(12,2) − 6 = 60
- Remaining slots = repeats: 84 − 12 − 60 = **12 repeats**
- Each team gets exactly 2 repeats (24 team-slots / 2 = 12) ✓

### Step-by-step algorithm

**Step 1 — Group teams into 6 "rival pairs" (treat each as one unit P1–P6).** Default mapping:
- P1 = {Erin, Andrew}, P2 = {Matt, Duane}, P3 = {Jared, Bogardus}
- P4 = {MBlackwell, JBlackwell}, P5 = {CBova, NBova}, P6 = {CMerkel, NMerkel}

**Step 2 — Pick the 12 repeats as a 12-cycle on the teams.** A 2-regular graph (every vertex degree 2) guarantees each team has exactly 2 repeats. Use a cycle that walks through rival groups in order so the repeats land on adjacent groups:

`Erin → Duane → Jared → MBlackwell → CBova → CMerkel → Andrew → Matt → Bogardus → JBlackwell → NBova → NMerkel → Erin`

This makes 6 of the 15 pair-meetings (P1-P2, P2-P3, P3-P4, P4-P5, P5-P6, P6-P1 — the "ring") occur 3 times; the other 9 occur exactly 2 times.

**Step 3 — Verify restricted pairs land on "straight" or "cross" sub-matchings exactly once.** For each meeting between rival pairs P_i = {a,b} and P_j = {c,d}, the two orientations are:
- Straight: a-c & b-d
- Cross: a-d & b-c

A pair-meeting that occurs 2 times must use one straight + one cross (covers all 4 unique team-vs-team matchups). A pair-meeting that occurs 3 times uses one of {1 straight + 2 crosses} or {1 cross + 2 straights} — the doubled orientation determines which 2 matchups become the repeats. Match this against the cycle from Step 2.

**Step 4 — Build the week skeleton using two 1-factorizations of K_6 + two "ring" weeks.**

K_6 (the complete graph on the 6 rival groups) has a clean 1-factorization into 5 factors. Each factor = 3 pair-meetings = a full week of 6 matchups. Two 1-factorizations give 10 weeks where every pair-meeting appears exactly twice. Then add 2 extra weeks covering the 6-cycle ring (the pair-meetings that need a 3rd occurrence):
- Extra week A: P1-P2, P3-P4, P5-P6
- Extra week B: P2-P3, P4-P5, P6-P1

That's 12 non-rival weeks. Drop them into calendar weeks 1, 2, 3, 5, 6, 7, 8, 9, 10, 11, 12, 14 (W4 and W13 are rivalry).

**Step 5 — Assign orientations to avoid back-to-back conflicts.** When two adjacent calendar weeks both contain the same pair-meeting (this will happen once or twice with the 1-factorization layout), use *different* orientations in those two weeks. That guarantees no team sees the same opponent in consecutive weeks.

**Step 6 — Final verification pass** — walk each team's 14-week opponent list and confirm:
- Every opponent appears
- No opponent appears in adjacent weeks
- Max 2 appearances per opponent
- Restricted pairs appear exactly once
- Rivals appear only in W4 and W13

### 2026 reference schedule (already generated — May 2026)
The 2026 schedule built with this method is saved in conversation history. If asked to "use the same schedule as 2026" or "regenerate similar to last year," start from the cycle in Step 2 and the K_6 factorization in Step 4 rather than randomizing.

### Output format
Deliver the schedule in **3 chunked replies** (W1–7, W8–14, verification). Each reply must be well under the 32k output token limit — the full schedule + verification in one response will overflow.

---

## ROSTER CONSTRUCTION

- **Total starters:** 11
- **Bench slots:** 15
- **Taxi squad:** 3 players (veterans allowed, 2-year max on taxi)
- **IR/Reserve slots:** 2
- **Total roster size:** ~29 players

**Starting lineup:**
- QB: 1
- RB: 2
- WR: 2
- TE: 1
- FLEX (WR/RB): 1
- WRRB FLEX: 3
- SUPER FLEX: 1

**2027 Rule Change (already voted in):**
One WRRB_FLEX converts to WR/RB/TE FLEX. This meaningfully increases TE value on top of the existing TE premium scoring. Elite TEs are currently undervalued in this league relative to what they will be worth in 2027.

---

## SCORING SETTINGS

**Format:** Non-PPR with TE premium and yardage distance bonuses

**Passing:**
- Pass TD: +4
- Pass Yd: +0.04 (25 yds = 1 pt)
- Pass INT: −2
- Pass 2PT: +2
- Pass TD 40+ yds: +2 bonus
- Bonus 400+ pass yds: +2

**Rushing:**
- Rush TD: +6
- Rush Yd: +0.1 (10 yds = 1 pt)
- Rush 2PT: +2
- Rush 40+ yd play: +1 bonus
- Bonus 200+ rush yds: +2

**Receiving:**
- Reception: 0 (non-PPR)
- Rec TD: +6
- Rec Yd: +0.1 (10 yds = 1 pt)
- Rec 2PT: +2
- TE Premium: +0.5 per reception
- Rec 0–4 yds: +0.5
- Rec 5–9 yds: +0.75
- Rec 10–19 yds: +1.0
- Rec 20–29 yds: +1.0
- Rec 30–39 yds: +1.0
- Rec 40+ yds: +2.0
- Bonus 200+ rec yds: +2

**Penalties:**
- Fumble lost: −2
- INT thrown: −2

**Key strategic implications:**
1. Non-PPR kills volume slot WRs — targets and YAC matter more than catch volume
2. TE premium (+0.5/rec) already makes elite TEs valuable; the 2027 flex upgrade makes them even more so — buy TEs now
3. Super Flex strongly rewards teams with a legitimate QB2
4. Distance bonuses heavily favor downfield threats and big-play backs over checkdown/dump-off players
5. 40+ yard TD bonuses and reception distance tiers reward explosive, deep-threat players

---

## WAIVER & TRANSACTION RULES

- **System:** Daily FAAB bidding
- **Budget:** $200 per season
- **Awards:** Next day after bidding closes
- **Sunday exception:** Open free agent pickups — no bid required, anyone can be added freely
- **Trade deadline:** Week 14
- **Pick trading:** Allowed up to 2 years out (2026 and 2027 picks can be traded)

---

## PLAYOFF STRUCTURE

- **Playoff teams:** 6
- **Starts:** Week 15
- **Regular season wins:** 2 per week — 1 for H2H result, 1 for beating league median score
- **Rivalry weeks:** H2H result only — no median win available, point totals are tiebreaker

---

## DRAFT FORMAT

**2026 Rookie Draft:**
- Linear format (same pick order every round — no reversal)
- 4 rounds + 1 consolation pick (1.13)
- 13 total picks in Round 1

**Draft order logic:**
| Pick | How Determined |
|------|---------------|
| 1.01–1.06 | Regular season finish: 12th → 7th place |
| 1.07 | Winner of 5th vs 6th place matchup |
| 1.08 | Loser of 5th vs 6th place matchup |
| 1.09 | Winner of 3rd vs 4th place matchup |
| 1.10 | Loser of 3rd vs 4th place matchup |
| 1.11 | Runner-up (championship game loser) |
| 1.12 | Champion — last pick as penalty |
| 1.13 | Consolation bracket winner — manually inserted |

**2026 Draft is complete.** Results are pulled live from the Sleeper API on the Draft tab of the dashboard.

**2026 Draft Order (fully confirmed):**
| Pick | Owner | How Earned |
|------|-------|-----------|
| 1.01 | eejacobs | 12th reg season (7-21) |
| 1.02 | MJBlack (Mblack2889) | 11th reg season (9-19) |
| 1.03 | avobttam (Matt) | 10th reg season (11-17) |
| 1.04 | MerkDaddy36 | 9th reg season (11-17) |
| 1.05 | CCJ | 8th reg season (11-17) |
| 1.06 | Bustersx8 | 7th reg season (12-16) |
| 1.07 | jhayes3134 | 5th/6th winner |
| 1.08 | CHRISMERKELDUH | 5th/6th loser |
| 1.09 | cbova1222 | 3rd/4th winner |
| 1.10 | djbogardus72 | 3rd/4th loser |
| 1.11 | NickBova | Runner-up |
| 1.12 | jblack511 | Champion — last pick |
| 1.13 | MerkDaddy36 (Nick Merkel) | Consolation winner — manual insert |

**Linear format note:** All 4 rounds follow the same pick order (1.01 → 1.13). No reversal between rounds.

---

## PRIZE POOL

- **Buy-in:** $100 per team ($50 in inaugural 2023 season)
- **Total pot:** $1,200 ($600 in 2023)
- **Rules set by:** Prior year's champion
- **Minimum payouts:** 1st place ≥ $450 · 2nd place ≥ $150
- **Payout rule:** Must be based on performance/results — cannot be arbitrary
- **Trophy:** Physical trophy awarded to champion
- **2025 Champion (sets 2026 payout rules):** Jake Blackwell

---

## HISTORICAL SEASON RESULTS & PAYOUTS

### 2023 Season — Inaugural Dynasty Year ($50 buy-in · $600 pot)

**Regular Season Final Standings:**
| Rank | Owner | Record | PF | PA |
|------|-------|--------|----|----|
| 1 | Bustersx8 | 24-4 | 2362.84 | 2088.23 |
| 2 | CHRISMERKELDUH | 19-9 | 2106.04 | 1743.14 |
| 3 | CCJ | 19-9 | 2029.16 | 1940.57 |
| 4 | NickBova | 17-11 | 2089.02 | 1874.40 |
| 5 | Mblack2889 | 17-11 | 1956.48 | 1895.69 |
| 6 | eejacobs | 17-11 | 1883.22 | 1824.13 |
| 7 | djbogardus72 | 15-13 | 1815.87 | 1815.26 |
| 8 | MerkDaddy36 | 12-16 | 1934.18 | 1904.44 |
| 9 | jblack511 | 12-16 | 1903.82 | 1887.54 |
| 10 | cbova1222 | 11-17 | 1746.10 | 1935.93 |
| 11 | avobttam | 4-24 | 1679.80 | 1955.72 |
| 12 | jhayes3134 | 1-27 | 1359.79 | 2001.27 |

**Final Playoff Standings:**
| Place | Owner |
|-------|-------|
| 🏆 1st | Mblack2889 (Mitch Blackwell) |
| 2nd | Bustersx8 |
| 3rd | eejacobs |
| 4th | CHRISMERKELDUH |
| 5th | CCJ |
| 6th | NickBova |
| 7th | cbova1222 |
| 8th | MerkDaddy36 |
| 9th | djbogardus72 |
| 10th | jblack511 |
| 11th | avobttam |
| 12th | jhayes3134 |

**2023 Payouts (simple — inaugural year):**
- 1st — Mblack2889: $400
- 2nd — Bustersx8: $200

---

### 2024 Season ($100 buy-in · $1,200 pot)

**Regular Season Final Standings:**
| Rank | Owner | Record | PF | PA |
|------|-------|--------|----|----|
| 1 | MerkDaddy36 | 24-4 | 2282.68 | 2016.33 |
| 2 | cbova1222 | 22-6 | 2263.77 | 1999.55 |
| 3 | CCJ | 19-9 | 2099.80 | 1946.66 |
| 4 | djbogardus72 | 17-11 | 2146.34 | 2038.38 |
| 5 | jblack511 | 17-11 | 2125.24 | 1980.74 |
| 6 | Bustersx8 | 14-14 | 1859.46 | 1890.51 |
| 7 | NickBova | 12-16 | 1960.59 | 1918.62 |
| 8 | CHRISMERKELDUH | 12-16 | 1849.16 | 2030.24 |
| 9 | avobttam | 10-18 | 1757.47 | 1889.36 |
| 10 | Mblack2889 | 9-19 | 1775.91 | 1837.73 |
| 11 | eejacobs | 6-22 | 1713.01 | 1944.09 |
| 12 | jhayes3134 | 6-22 | 1702.78 | 2043.99 |

**Final Playoff Standings:**
| Place | Owner |
|-------|-------|
| 🏆 1st | cbova1222 (Chris Bova) |
| 2nd | MerkDaddy36 |
| 3rd | djbogardus72 |
| 4th | CCJ |
| 5th | jblack511 |
| 6th | Bustersx8 |
| 7th | NickBova |
| 8th | CHRISMERKELDUH |
| 9th | avobttam |
| 10th | Mblack2889 |
| 11th | eejacobs |
| 12th | jhayes3134 |

**2024 Payouts (set by Mblack2889 as 2023 champion):**
- 1st — cbova1222: $400
- 2nd — MerkDaddy36: $200
- 3rd — djbogardus72: $100
- Regular Season Winner — MerkDaddy36: $100
- Weekly High Score ($20/wk, 14 wks): NickBova $20, jblack511 $20, cbova1222 $40, CCJ $60, djbogardus72 $60, MerkDaddy36 $80
- Highest Single Week Score ($25) — jblack511 (232.40, Week 11)
- Most Points Total PF ($20) — MerkDaddy36
- Most Points Against PA ($15) — jhayes3134
- Best Ranked Player by Position ($15 each): QB Lamar Jackson (Bustersx8), RB Saquon Barkley (MerkDaddy36), WR Jamar Chase (MerkDaddy36), TE Brock Bowers (jblack511)

**2024 Total Payouts:**
| Owner | Total |
|-------|-------|
| cbova1222 | $440 |
| MerkDaddy36 | $430 |
| djbogardus72 | $160 |
| CCJ | $60 |
| jblack511 | $60 |
| NickBova | $20 |
| jhayes3134 | $15 |
| Bustersx8 | $15 |

---

### 2025 Season ($100 buy-in · $1,200 pot)

**Regular Season Final Standings:**
| Rank | Owner | Record | PF | PA |
|------|-------|--------|----|----|
| 1 | djbogardus72 | 22-6 | 2152.61 | 1785.11 |
| 2 | cbova1222 | 22-6 | 2132.15 | 1866.59 |
| 3 | NickBova | 20-8 | 2290.61 | 1989.53 |
| 4 | jhayes3134 | 16-12 | 1996.98 | 1970.63 |
| 5 | jblack511 | 14-14 | 1950.87 | 1792.61 |
| 6 | CHRISMERKELDUH | 13-15 | 1927.11 | 2134.26 |
| 7 | Bustersx8 | 12-16 | 1839.78 | 1890.99 |
| 8 | CCJ | 11-17 | 1942.69 | 1990.01 |
| 9 | MerkDaddy36 | 11-17 | 1798.04 | 2008.90 |
| 10 | avobttam | 11-17 | 1772.63 | 2010.11 |
| 11 | MJBlack | 9-19 | 1814.44 | 1859.33 |
| 12 | eejacobs | 7-21 | 1652.58 | 1972.41 |

**Final Playoff Standings:**
| Place | Owner |
|-------|-------|
| 🏆 1st | jblack511 (Jake Blackwell) |
| 2nd | NickBova |
| 3rd | cbova1222 |
| 4th | djbogardus72 |
| 5th | jhayes3134 |
| 6th | CHRISMERKELDUH |
| 7th | MerkDaddy36 |
| 8th | MJBlack |
| 9th | avobttam |
| 10th | Bustersx8 |
| 11th | CCJ |
| 12th | eejacobs |

**Championship:** jblack511 165.72 def. NickBova 126.01

**2025 Payouts (set by cbova1222 as 2024 champion):**
- League Champion 1st — jblack511: $480 (incl. $25 held back from the pot for the trophy)
- Runner-Up 2nd — NickBova: $205
- Regular Season Points Leader — NickBova: $115
- Best Regular Season Record — djbogardus72: $55
- Top Scoring Rookie — CHRISMERKELDUH: $25 (Jaxson Dart)
- Top Scoring RB — NickBova: $25 (Christian McCaffrey)
- Top Scoring WR — jblack511: $25 (Puka Nacua)
- Top Scoring QB — CCJ: $25 (Josh Allen)
- "Worst Beat" Award — CCJ: $25 (Week 11 — lost 183 to NickBova's 194)
- Manager of the Year — cbova1222: $55
- Most Improved Team Record — jhayes3134: $35 (6-22 → 16-12)
- Most Improved Team Points — NickBova: $35 (1,961 → 2,291)
- Most Improved Final Standing — jhayes3134: $35 (12th → 5th)
- Rivalry Week Winners ($10 each): avobttam, djbogardus72, jblack511, CCJ, NickBova, MerkDaddy36

**2025 Total Payouts:**
| Owner | Total |
|-------|-------|
| jblack511 | $515 |
| NickBova | $390 |
| jhayes3134 | $70 |
| djbogardus72 | $65 |
| CCJ | $60 |
| cbova1222 | $55 |
| CHRISMERKELDUH | $25 |
| avobttam | $10 |
| MerkDaddy36 | $10 |

---

## SLEEPER API REFERENCE

All data is publicly available via the Sleeper API (no authentication required):

- League info: `https://api.sleeper.app/v1/league/1316225642072662016`
- Rosters: `https://api.sleeper.app/v1/league/1316225642072662016/rosters`
- Users: `https://api.sleeper.app/v1/league/1316225642072662016/users`
- Traded picks: `https://api.sleeper.app/v1/league/1316225642072662016/traded_picks`
- Drafts: `https://api.sleeper.app/v1/league/1316225642072662016/drafts`
- Matchups (per week): `https://api.sleeper.app/v1/league/1316225642072662016/matchups/{week}`
- Player DB: `https://api.sleeper.app/v1/players/nfl`
- Draft picks: `https://api.sleeper.app/v1/draft/{draft_id}/picks`
- Prior seasons: chain back via `previous_league_id` field in league info

CORS note: Direct browser calls may be blocked. Fallback proxies: corsproxy.io and api.allorigins.win.

**stats-history.json:** 2023–2025 season + weekly stats are served from a committed JSON file at the repo root (generated by `generate_stats.py`). This avoids CORS entirely for historical data. Re-run the script if rosters change significantly. Historical league IDs: 2025=`1196516179326291968`, 2024=`1048702761132478464`, 2023=`959292811319287808`.

---

## DASHBOARD BUILD STATUS

The dashboard is a **single unified HTML file** (`index.html`) at the **repo root** — not inside the `Sleeper FF/` subdirectory. All CSS, JS, and HTML are embedded in one file. Hosted on GitHub Pages (static, no backend). Live at `https://bova4389.github.io/the-other-league/`

### Home ✅ Complete
Hero logo with neon glow, NFL season countdown to Sep 10, 2026, 2025 champion card (Jake Blackwell), league meta pills (Commissioner · Matt Bova, Est. · 2023, Dynasty · 12 Teams).

### Careers ✅ Complete
- Perpetual stat pills (7 league leaders): Past Champs, Highest Career Earnings, Most Career Wins, Most Consistent Finisher, Most Draft Picks, Most Trades Completed, Worst Avg Finish — all fully dynamic from cached API data
- Career table: earnings, placements (2023/2024/2025), avg finish, total W-L, H2H W-L, median W-L (sortable columns)
- "2026 CURRENT SEASON" standings section at top: auto-ranks by total wins / PF tiebreaker as matchup data loads; shows "season hasn't started" until data is available

### League ✅ Complete
Static hardcoded HTML. Scoring rules, roster rules, playoff structure, payout history. Comment block at top of the panel lists 5 items to update at each season end.

### Rivalries ✅ Complete
6 rivalry cards with all-time H2H record (columnar, both owners' wins + points). Per-year matchup history rows (2025, 2026). Rivalry weeks W4 and W13 are linked — clicking navigates to that week on the Scores tab. 2026 shows "TBD · W4 W13" placeholder until games are played.

### Scores ✅ Complete
Year tabs: 2026 (default), 2025, 2024, 2023. Week pill filter W1–W17; W15–W17 show "PLAYOFFS" divider. W4 and W13 pills turn pink for 2025/2026 (rivalry weeks) with a pink "⚔ Rivalry Week" banner above cards. Bracket chips on playoff week cards (gold=championship, bronze=3rd/5th, silver=consolation). All-time H2H record strip at bottom of each card (2025 and 2026 only). 2026 shows "Projected scores" banner and PROJ chip on cards.

### Rosters ✅ Complete
12 roster cards from Sleeper API. Position-colored player chips (QB=purple, RB=green, WR=blue, TE=orange, K=gray, DEF=red). Position badge uses DM Sans 600 10px with colored background. Sections: Starters / Bench / Taxi / IR. Average age badges (overall + by position). Color legend at top of panel. Number in parentheses after player name = age. **Multi-select team filter chips** above the roster grid — click one or more team names to isolate their cards; "All Teams" chip clears the filter.

### Stats ✅ Complete
- Year tabs: 2026 (default), 2025, 2024, 2023
- Position filter: All / QB / RB / WR / TE / Rookies
- Week filter: Season total or W1–W17
- Stat group toggles above week filter: Passing / Rushing / Receiving (show/hide columns)
- Columns vary by position; TE Premium column appears for TE view when Receiving enabled
- Rookie tag `[RK]` next to rookie players; legend note appears below scoring note when rookies are in view
- 2026: fetches actuals + projections in parallel; dual Act. Pts / Proj. Pts columns in season view; PROJ chip on week cards
- **2023–2025 data: served from `stats-history.json`** (committed to repo root, ~1.2MB gzipped on delivery). `fetchPlayerStats()` and `fetchWeekStats()` check the JSON first; after first load the result is saved to permanent localStorage. Falls back to Sleeper API if JSON is unavailable. Includes all historically-rostered players — not limited to current roster.

### Draft ✅ Complete
2026 rookie draft results pulled live from Sleeper API (complete as of May 2026). Linear draft format (same order all 4 rounds). Historical 2023/2024/2025 results also available. List + board views for all years. **Multi-select team filter chips** above year buttons — filter list and board views to one or more teams. Filter persists when switching between years. Note: all years (including 2026) render into `draft-view-past` via `buildDraftHistory()`; `draft-view-2026` is hidden by default and reserved for future use.

### Transactions ✅ Complete
All league transactions across seasons with filters: year, type (Waiver / Free Agent / Trade), player search. **Multi-select team filter chips** (replaced the old single-select dropdown) — select one or more teams to show only transactions involving those teams. Two-sided trade cards.

### Trade Evaluator ✅ Complete
Two-panel roster selector. KTC dynasty values (live fetch with snapshot fallback). Value delta calculation. AI-powered trade summary via Claude API (underlying JS functions kept even though Ask Claude UI tab was removed).

### Ask Claude tab — REMOVED FROM UI
The "Ask Claude" icon tab and panel were removed. The underlying JS functions (`sendAI`, `addMsg`, `clearChat`, etc.) remain in the code because `getTradeAI()` in the Trade Evaluator calls them. Do not delete these functions.

---

### Pending / Backlog
- Item 17: Validate all-time H2H records on site agree with h2h-records.md (code review complete; runtime spot-check pending)
- Item 18: Weekly Tuesday bot / automation checklist framework
- 2026 playoff bracket labels: add to `PLAYOFF_BRACKET_INFO[2026]` once W15–W17 matchup pairings are known

---

## KNOWN DATA GAPS TO FILL

1. **2025 consolation bracket final order (9th–12th)** — avobttam, Bustersx8, CCJ, eejacobs exact placement not confirmed
2. **Trade history beyond picks** — player-for-player trade history not captured in current build (Sleeper API has transaction logs)
3. **2023/2024 rivalry week results** — only 2025 rivalry results confirmed

---

## STRATEGIC NOTES FOR MATT'S TEAM

- League is non-PPR with TE premium + 2027 TE flex upgrade = elite TEs are the most undervalued asset right now
- Super Flex rewards QB depth — having a legitimate QB2 is a competitive advantage
- Distance bonuses punish checkdown-heavy players; target explosive playmakers
- Chris Merkel and Nick Merkel are the most trade-active — best trade partners
- Chris Bova and Jake Bogardus are the strongest win-now threats
- Rivalry matchups vs Duane Gillenwater are H2H only — median win not available those weeks
- Matt self-identifies as mid-tier, between contender and rebuild — strategy should balance present competitiveness with future asset accumulation
