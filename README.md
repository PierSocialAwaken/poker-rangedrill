<div align="center">

<a href="https://github.com/PierSocialAwaken/poker-rangedrill/releases/latest">
  <img src="assets/banner.svg" width="100%" alt="Rangedrill free preflop trainer: a quiz spot where the cutoff opens and you hold A5s on the button, then the full 13×13 preflop range chart fills in after the answer">
</a>

<h1>Rangedrill — Free Preflop Trainer for Windows, macOS &amp; Linux</h1>

<p>
Rangedrill is a free, open-source preflop range trainer for Windows, macOS and Linux that quizzes you on real spots and shows the full 13×13 range after every answer.<br>
<b>Fold, call or raise?</b> One key, one answer, then the whole <b>preflop chart</b> with your hand marked on it. Streaks, six levels, ten minutes a day.<br>
A study tool: no account, no poker-room data, nothing running at your tables.
</p>

<p>
<a href="https://github.com/PierSocialAwaken/poker-rangedrill/releases/latest"><img src="https://img.shields.io/github/v/release/PierSocialAwaken/poker-rangedrill?style=flat-square&labelColor=131220&color=7c83ff&label=release" alt="Latest release of Rangedrill"></a>
<a href="https://github.com/PierSocialAwaken/poker-rangedrill/releases"><img src="https://img.shields.io/github/downloads/PierSocialAwaken/poker-rangedrill/total?style=flat-square&labelColor=131220&color=34324d&label=downloads" alt="Rangedrill total downloads"></a>
<a href="https://github.com/PierSocialAwaken/poker-rangedrill/stargazers"><img src="https://img.shields.io/github/stars/PierSocialAwaken/poker-rangedrill?style=flat-square&labelColor=131220&color=34324d" alt="Rangedrill GitHub stars"></a>
<a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-34324d?style=flat-square&labelColor=131220" alt="MIT licence"></a>
<img src="https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Linux-34324d?style=flat-square&labelColor=131220" alt="Windows, macOS and Linux">
<a href="https://github.com/DISCORD_INVITE"><img src="https://img.shields.io/badge/chat-Discord-34324d?style=flat-square&labelColor=131220" alt="Rangedrill community chat on Discord"></a>
</p>

<p>
<a href="https://github.com/PierSocialAwaken/poker-rangedrill/releases/latest/download/poker-rangedrill.zip"><img src="https://img.shields.io/badge/Download-Windows-7c83ff?style=for-the-badge&labelColor=131220&logo=windows&logoColor=eeecf8" alt="Download Rangedrill preflop trainer for Windows" height="38"></a>
<a href="https://github.com/PierSocialAwaken/poker-rangedrill/releases/latest/download/poker-rangedrill.zip"><img src="https://img.shields.io/badge/Download-macOS-7c83ff?style=for-the-badge&labelColor=131220&logo=apple&logoColor=eeecf8" alt="Download Rangedrill preflop trainer for macOS" height="38"></a>
<a href="https://github.com/PierSocialAwaken/poker-rangedrill/releases/latest/download/poker-rangedrill.zip"><img src="https://img.shields.io/badge/Download-Linux-7c83ff?style=for-the-badge&labelColor=131220&logo=linux&logoColor=eeecf8" alt="Download Rangedrill preflop trainer for Linux" height="38"></a>
</p>

<p>
<b>English</b> · <a href="README.es.md">Español</a> · <a href="README.ar.md">العربية</a> · <a href="README.hi.md">हिन्दी</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.th.md">ไทย</a>
</p>

<p>
<a href="#setup">Setup</a> ·
<a href="#how-to-play">How to play</a> ·
<a href="#levels">Levels</a> ·
<a href="#ten-minutes-a-day">Ten minutes a day</a> ·
<a href="#fair-play">Fair play</a> ·
<a href="#faq">FAQ</a>
</p>

<img src="assets/gifs/preflop-range-quiz-answer-reveal.gif" width="92%" alt="Preflop range quiz in Rangedrill: the player picks 3-bet with A5s on the button against a cutoff open, the answer is marked correct and the 13×13 range chart reveals 6.2% 3-bet, 14.5% call and 79.3% fold">

</div>

<a id="at-a-glance"></a>
## At a glance

| | |
|---|---|
| **What it is** | A desktop quiz for preflop ranges. It deals a spot, you press Fold, Call or Raise, and it shows the 13×13 range chart for that spot |
| **Price and licence** | Free, open source under MIT. No ads, no account, no paid tier |
| **Platforms** | Windows 10 / 11 (x64), macOS 12+ (Apple Silicon and Intel), Linux x64 (AppImage, .deb) |
| **What you train** | 36 cash 6-max charts at 100bb in four spot types: open raise, facing an open, vs 3-bet, blind vs blind. Plus an MTT 40bb pack and your own charts |
| **Ranges** | Bundled packs are simplified study charts with one action per hand. You can import your own charts |
| **Scoring** | Streak, accuracy, a daily goal (100 spots, about ten minutes), mastery per seat and six levels |
| **Data and privacy** | Works offline. Progress and charts stay in one local file. No telemetry |
| **Poker rooms** | Uses no room data, never reads a poker client and gives no advice during a hand. It is for study between sessions |
| **Alternative to** | The trainer in GTO Wizard, Preflop+, printed preflop charts |

<a id="contents"></a>
## The manual

1. [Objective](#objective)
2. [Setup](#setup): download, install, first spot
3. [How to play](#how-to-play)
4. [Controls](#controls)
5. [Scoring](#scoring): streaks, accuracy, mastery
6. [Levels](#levels): the seat-by-seat curriculum
7. [Game modes](#game-modes)
8. [The range browser](#range-browser)
9. [Range packs](#range-packs): cash, MTT, your own charts
10. [The retry list](#retry-list)
11. [Ten minutes a day](#ten-minutes-a-day): the training plan
12. [Screens](#screens)
13. [Fair play](#fair-play): poker rooms and rules
14. [Rangedrill and other trainers](#compare)
15. [Who plays it](#who-plays-it)
16. [FAQ](#faq)
17. [Roadmap](#roadmap) · [Built with](#built-with) · [Contributing](#contributing) · [Licence and disclaimers](#licence) · [Play responsibly](#play-responsibly)

<a id="objective"></a>
## 1. Objective

You are dealt a spot: a seat, the action in front of you and two cards. Say what the chart does with that hand. Fold, call or raise.

Rangedrill tells you whether you were right, gives one sentence of why, and lights up the whole 13×13 range for the spot, so you see where your hand sits and what its neighbours do. Then the next spot.

That is the whole game. Play it ten minutes a day and the charts stop being charts and turn into reflexes.

- **Free and open source.** MIT licence, no paid tier, no account, no ads.
- **Offline and private.** No server. Your progress is one file on your computer.
- **Simple on purpose.** One question on the screen, three keys, large type.
- **Honest about its ranges.** The bundled charts are simplified study charts, and the app says so on every spot. Bring your own if you have better ones.

<a id="setup"></a>
## 2. Setup

### Download and install

| System | Download | Install |
|---|---|---|
| **Windows 10 / 11** (x64) | [Rangedrill-Setup-1.0.0-x64.exe](https://github.com/PierSocialAwaken/poker-rangedrill/releases/latest/download/poker-rangedrill.zip) · [portable .zip](https://github.com/PierSocialAwaken/poker-rangedrill/releases/latest/download/poker-rangedrill.zip) | Run the installer, or unzip the portable build anywhere |
| **macOS 12+** (Apple Silicon and Intel) | [Rangedrill-1.0.0-universal.dmg](https://github.com/PierSocialAwaken/poker-rangedrill/releases/latest/download/poker-rangedrill.zip) | Open the .dmg and drag Rangedrill to Applications |
| **Linux** (x64) | [Rangedrill-1.0.0-x86_64.AppImage](https://github.com/PierSocialAwaken/poker-rangedrill/releases/latest/download/poker-rangedrill.zip) · [.deb](https://github.com/PierSocialAwaken/poker-rangedrill/releases/latest/download/poker-rangedrill.zip) | `chmod +x` the AppImage and run it, or `sudo apt install ./rangedrill_1.0.0_amd64.deb` |

Checksums are in `SHA256SUMS.txt` on the [releases page](https://github.com/PierSocialAwaken/poker-rangedrill/releases/latest).

**System requirements:** a 64-bit system, 4 GB of RAM, about 120 MB of disk and a 1280×800 screen or larger. No graphics card needed, no internet connection needed after the download.

### Quick start

1. **Open Rangedrill.** The Cash 6-max pack is already selected and Smart mix is on.
2. **Read the spot and answer** with <kbd>F</kbd>, <kbd>C</kbd> or <kbd>R</kbd>. The range for that spot appears at once.
3. **Press <kbd>Space</kbd>** for the next spot. Stop when the counter reaches your goal of 100.

<a id="how-to-play"></a>
## 3. How to play

One turn, using the spot in the picture above.

1. **Read the spot.** *CO opens to 2.5bb. You're on the button.* The strip under the headline shows every seat: UTG fold, HJ fold, CO raise 2.5, you to act, the blinds still to come.
2. **Look at your hand.** A♦ 5♦, written the way charts write it: **A5s**, a suited wheel ace. It is 4 of the 1,326 possible two-card combos, 0.3%.
3. **Answer.** Fold, Call or 3-bet to 8bb. There is no clock.
4. **See the range.** *Correct — 3-bet*, one sentence of why, and the full chart for "BTN vs CO open": 6.2% of hands 3-bet, 14.5% call, 79.3% fold. Your hand has a white outline.
5. **Next spot.** <kbd>Space</kbd>.

<div align="center">
<img src="assets/screenshots/preflop-trainer-range-quiz.png" width="92%" alt="Rangedrill preflop trainer main screen: quiz question on the left, 13×13 preflop range chart for button versus cutoff open on the right, streak, accuracy and mastery by position on top">
</div>

| On the screen | What it tells you |
|---|---|
| Tabs next to the logo | The game mode: Facing an open, Open raise, vs 3-bet, Blind vs blind |
| Three counters | Correct answers in a row, accuracy today, spots done against your daily goal |
| Six seat chips | How much of each seat you have mastered. The outlined chip is the seat of the current spot. Click one to drill only that seat |
| The question card | The spot, the action so far, your two cards, the three answers and the explanation |
| The grid | All 169 starting hands. Pairs run down the diagonal, suited hands sit above it, offsuit hands below it |
| Three tiles under the grid | How much of the range raises, calls and folds, counted in combos |

<a id="controls"></a>
## 4. Controls

| Key | Action |
|---|---|
| <kbd>F</kbd> | Fold |
| <kbd>C</kbd> | Call (check or limp in the blind-vs-blind spots that have it) |
| <kbd>R</kbd> | Raise: open, 3-bet or 4-bet. The size is written on the button |
| <kbd>Space</kbd> | Next spot. On the retry list it starts the retry |
| <kbd>D</kbd> | In the range browser: drill the chart you are looking at |
| Mouse | Everything above also works with a click. Click a seat chip to stay on one seat |

Keys can be changed in Settings.

<a id="scoring"></a>
## 5. Scoring

Every answer is either what the chart does or not. There are no partial points.

| Counter | What it counts | It resets when |
|---|---|---|
| **In a row** | Correct answers in a row | You miss a spot |
| **Accuracy today** | Correct answers ÷ spots answered today, rounded down, so 100% always means no misses | A new day starts |
| **Spots · goal** | Spots answered today against your daily goal: 25, 50, 100 or 200 | A new day starts |
| **Mastered** | A hand in a chart is mastered once you answer it right | You miss it. The spot goes to the [retry list](#retry-list) and needs two correct answers in a row to come back |
| **Seat %** | Mastered hands out of the 1,014 a seat has in the cash pack (169 hands × 6 charts) | Never. It moves up and down with your answers |
| **Days in a row** | Days on which you reached your daily goal | You skip a day or stop short of the goal |

Example from the screenshots: 64 spots today with 56 correct is 87% accuracy (87.5 rounded down). Thirty-six more spots and the nine-day streak becomes ten.

<a id="levels"></a>
## 6. Levels

There are six levels, one per seat at a 6-max table. They run from the seat that plays the fewest hands to the seat that has to defend the most.

| Level | Seat | Its six charts | What you learn |
|---|---|---|---|
| 1 | **UTG**, under the gun | Open raise · facing a 3-bet from HJ, CO, BTN, SB, BB | The tightest opening range (15.8% of hands in the bundled chart) and when it continues against a 3-bet |
| 2 | **HJ**, hijack | Open raise · facing a UTG open · facing a 3-bet from CO, BTN, SB, BB | A slightly wider open (20.7%) and your first call-or-3-bet decision |
| 3 | **CO**, cutoff | Open raise · facing a UTG or HJ open · facing a 3-bet from BTN, SB, BB | Stealing (27.0%) and playing in position against early opens |
| 4 | **BTN**, button | Open raise · facing a UTG, HJ or CO open · facing a 3-bet from SB, BB | The widest open (44.5%) and the most common spot in the game, button against an open |
| 5 | **SB**, small blind | Facing a UTG, HJ, CO or BTN open · first in against the big blind · facing a big blind 3-bet | Playing out of position: 3-bet or fold, and blind against blind |
| 6 | **BB**, big blind | Defending against a UTG, HJ, CO or BTN open · against a small blind raise · against a small blind limp | The widest defence in the game, with the best price |

Six seats × six charts is 36 charts. Each chart has 169 hands, so the cash pack holds 6,084 hand decisions.

**Clearing a level.** A seat is cleared when 70% of its hands are mastered, which is 710 of 1,014. At the default goal that takes about two weeks. The Progress screen shows all six seats and marks the level you are on.

**Nothing is locked.** Every seat is open from the first day. With Smart mix on, most spots come from your current level and the rest from the other seats, so cleared charts do not fade and the next ones are not new when you reach them.

<div align="center">
<img src="assets/gifs/preflop-trainer-progress-by-position.gif" width="92%" alt="Rangedrill progress screen replaying five weeks of preflop training: the streak calendar fills day by day while mastery by position rises for UTG, HJ, CO, BTN, SB and BB">
<br><sub>The last five weeks replayed: the calendar fills day by day and the seats follow, tightest first.</sub>
</div>

<a id="game-modes"></a>
## 7. Game modes

The tabs next to the logo choose the kind of spot. Charts are for cash 6-max at 100bb with 2.5bb opens (3bb from the small blind).

| Mode | The situation | Charts | Answers |
|---|---|---|---|
| **Open raise** | Everyone before you folded. Open or fold? | 5: UTG, HJ, CO, BTN, SB | Fold · Raise |
| **Facing an open** | A player raised before you | 14: every seat against every earlier opener | Fold · Call · 3-bet |
| **vs 3-bet** | You opened and a player behind re-raised | 14: every opener against every 3-bettor | Fold · Call · 4-bet |
| **Blind vs blind** | It folds to the blinds | 4: small blind first in, big blind against a raise, big blind against a limp, small blind against a 3-bet | Fold · Call or check · Raise |

That is 37 entries for 36 charts, because the small blind's first-in chart appears in two modes.

<a id="range-browser"></a>
## 8. The range browser

The Ranges screen is the chart book. Choose a mode at the top and a seat on the left; the grid on the right shows the whole range, large enough to read from across the desk. Press <kbd>D</kbd> to drill that chart alone.

<div align="center">
<img src="assets/gifs/preflop-charts-by-position.gif" width="92%" alt="Browsing preflop charts by position in Rangedrill: open-raise ranges for UTG, hijack, cutoff, button and small blind shown one after another on a 13×13 grid">
</div>

Open-raise ranges in the bundled cash pack:

| Seat | Opens | Combos | Raise size |
|---|---|---|---|
| UTG | 15.8% of hands | 210 of 1,326 | 2.5bb |
| HJ | 20.7% | 274 | 2.5bb |
| CO | 27.0% | 358 | 2.5bb |
| BTN | 44.5% | 590 | 2.5bb |
| SB | 38.5% | 510 | 3bb |
| BB | never first in | | |

<a id="range-packs"></a>
## 9. Range packs

A pack is a set of charts for one kind of game. You drill one pack at a time.

<div align="center">
<img src="assets/screenshots/preflop-range-packs-cash-mtt.png" width="92%" alt="Rangedrill range packs screen: Cash 6-max 100bb pack in use, MTT 40bb pack and a tile for importing your own preflop charts">
</div>

| Pack | Game | Charts | Notes |
|---|---|---|---|
| **Cash 6-max** | 100bb deep, opens to 2.5bb | 36 | Selected on first start |
| **MTT 40bb** | 8-max tournament, big blind ante, 40bb effective | 26 | Opens from seven seats, blind defence, play against an open and against a 3-bet, with openers grouped into early, middle and late position |
| **Your own charts** | Anything you play | As many as you add | Paste a range, or drop a .csv or .json file |

**The bundled ranges are simplified study charts.** They are based on solver solutions for common online games and then rounded to one action per hand, so there are no mixed frequencies to memorise. They are a study aid. They are not exact GTO, and they are not tuned to your rake, your stack or your opponents. Compare them with your own charts before you rely on them.

**Your own charts.** Give each action a range in standard notation, for example `66+, A8s+, KTs+, AJo+` for the raises. Everything you leave out folds. A .csv file needs two columns, hand and action. If a hand appears with two actions, Rangedrill keeps the more frequent one. Imported charts get the same quiz, grid, mastery and retry list as the bundled ones.

<a id="retry-list"></a>
## 10. The retry list

Every miss goes on a list. Each tile shows the spot, your hand, what you did and what the chart does. Press <kbd>Space</kbd> to play them all again. A spot leaves the list when you get it right twice in a row.

<div align="center">
<img src="assets/screenshots/preflop-quiz-missed-spots-review.png" width="92%" alt="Rangedrill retry list: eight missed preflop spots as cards, each with the hand, your answer and the chart's answer, for example KTo on the button against a cutoff open should fold">
</div>

<a id="ten-minutes-a-day"></a>
## 11. Ten minutes a day

The default goal is 100 spots. At about six seconds a spot that is ten minutes.

**The daily session**

| Minute | Do this |
|---|---|
| 0 to 2 | Open the retry list and play yesterday's misses first |
| 2 to 9 | Drill with Smart mix on. Read the explanation on every miss, skip it when you were right |
| 9 to 10 | Open the range browser on the chart you missed most and look at the whole shape once |

**The twelve-week season for the cash pack**

One level is about two weeks at this pace, so the six seats make a season of roughly three months.

| Weeks | Level | Seat | Drill mostly | Finish line |
|---|---|---|---|---|
| 1 to 2 | 1 | UTG | Open raise, then vs 3-bet | UTG at 70% |
| 3 to 4 | 2 | HJ | Open raise, vs 3-bet | HJ at 70% |
| 5 to 6 | 3 | CO | Open raise, Facing an open | CO at 70% |
| 7 to 8 | 4 | BTN | Facing an open | BTN at 70% |
| 9 to 10 | 5 | SB | Facing an open, Blind vs blind | SB at 70% |
| 11 to 12 | 6 | BB | Facing an open, Blind vs blind | BB at 70%, all six seats cleared |

The screenshots show a player in week eight: three seats cleared, the button at 61%, nine days in a row. A streak of short days is worth more than one long Sunday.

<a id="screens"></a>
## 12. Screens

<table>
<tr>
<td width="50%"><img src="assets/screenshots/preflop-trainer-range-quiz.png" width="100%" alt="Preflop trainer quiz screen with the 13×13 range chart"><br><sub><b>Drill.</b> The spot, three answers, the range.</sub></td>
<td width="50%"><img src="assets/screenshots/preflop-charts-open-raise-ranges.png" width="100%" alt="Preflop charts browser showing the button open-raise range, 44.5% of hands"><br><sub><b>Ranges.</b> Any chart, by seat.</sub></td>
</tr>
<tr>
<td><img src="assets/screenshots/poker-range-trainer-progress-streak.png" width="100%" alt="Poker range trainer progress: mastery and accuracy by position and a streak calendar"><br><sub><b>Progress.</b> Six seats and a streak calendar.</sub></td>
<td><img src="assets/screenshots/preflop-range-packs-cash-mtt.png" width="100%" alt="Preflop range packs for cash 6-max 100bb and MTT 40bb, plus custom charts"><br><sub><b>Packs.</b> Cash, MTT, your own.</sub></td>
</tr>
<tr>
<td><img src="assets/screenshots/preflop-quiz-missed-spots-review.png" width="100%" alt="Missed preflop quiz spots to retry"><br><sub><b>Review.</b> The retry list.</sub></td>
<td><img src="assets/screenshots/rangedrill-settings.png" width="100%" alt="Rangedrill settings: daily goal, smart mix, answer keys, four-colour deck and study lock"><br><sub><b>Settings.</b> Daily goal, keys, study lock.</sub></td>
</tr>
</table>

<a id="fair-play"></a>
## 13. Fair play

Rangedrill is a study tool, and it is built to stay one.

- **It uses no poker-room data.** It does not read hand histories, a poker client, a table or your screen. There is no overlay.
- **It gives no advice during a hand.** It only asks questions about spots it deals itself.
- **Study lock is on by default.** While a poker client is running, drills and charts are closed. The lock only compares the names of running programs with a short built-in list. It reads nothing from the client.

Looking at a range chart while you play a real-money hand counts as real-time assistance on most rooms. Rules also differ from room to room and they change. At time of writing (late 2026):

| Room | Third-party tools next to the client | For Rangedrill |
|---|---|---|
| GGPoker | All third-party software is banned | Close it before you open the client |
| CoinPoker | HUDs, trackers, solvers and trainers are banned | Close it |
| WPT Global | All third-party software is prohibited | Close it |
| partypoker | Solvers and similar tools are banned while the client runs | Close it |
| PokerStars | Only tools on its published list are permitted. Rangedrill is not on it | Close it |
| Other rooms | It varies | Read the room's own rules, and close it anyway |

So the rule for every room is the same: drill between sessions, not during them. Check your room's current terms yourself; this table is not legal advice and may be out of date.

<a id="compare"></a>
## 14. Rangedrill and other trainers

At time of writing (late 2026). A dash means we did not verify it; check each product's own site.

| | Rangedrill | GTO Wizard trainer | Preflop+ | Printed charts |
|---|---|---|---|---|
| Price | Free | Paid plans, with a limited free tier | Free app with paid upgrades | Free to cheap |
| Open source | ✅ | ❌ | ❌ | — |
| Where it runs | Windows, macOS, Linux desktop | Web browser | Phone app | Paper |
| Works offline, no account | ✅ | ❌ | — | ✅ |
| Quiz with feedback after each answer | ✅ | ✅ | ✅ | ❌ |
| Full range shown after each answer | ✅ | ✅ | — | ✅ |
| Solver solutions with mixed frequencies | ❌ simplified charts | ✅ | — | Depends on the chart |
| Postflop training | ❌ | ✅ | ❌ | ❌ |
| Drill your own charts | ✅ | — | — | ❌ |

Rangedrill is a free alternative to the preflop part of GTO Wizard's trainer and to Preflop+ when you want a simple offline quiz on your computer. If you need solver-exact frequencies or postflop work, those tools do more.

<a id="who-plays-it"></a>
## 15. Who plays it

- **Learning preflop ranges from zero.** Start on level 1 with Open raise and add one seat at a time.
- **Memorising opening (RFI) ranges by position.** The range browser plus <kbd>D</kbd> turns any chart into a drill.
- **Practising 3-bet and facing-3-bet spots.** Two of the four modes are nothing else.
- **Blind against blind.** Four charts that come up every orbit and that most players guess at.
- **Tournament players around 40 big blinds.** The MTT pack covers the same four spot types with shorter stacks.
- **Drilling charts from a coach, a course or your own solver work.** Import them and the quiz, mastery and retry list work the same way.
- **A warm-up before a session.** Twenty-five spots, then close the app and open your poker client.

<a id="faq"></a>
## 16. FAQ

<details>
<summary><b>What is a preflop trainer?</b></summary>
<br>
A preflop trainer is a quiz that deals you poker hands before the flop and asks what to do with them. Rangedrill shows a spot such as "CO opens, you are on the button with A5s", takes your answer and compares it with a range chart. Repeating this is how players memorise preflop ranges instead of looking them up.
</details>

<details>
<summary><b>Is Rangedrill free?</b></summary>
<br>
Yes. Rangedrill is free and open source under the MIT licence. There is no paid tier, no account, no trial period and no advertising.
</details>

<details>
<summary><b>Are the ranges GTO?</b></summary>
<br>
Not exactly. The bundled packs are simplified study charts: based on solver solutions for common online games, then rounded to one action per hand so they can be memorised. Real GTO strategies mix actions with many hands and change with rake and stack depth. If you need that precision, import your own charts or use a solver-based service.
</details>

<details>
<summary><b>Can I use Rangedrill while I play online poker?</b></summary>
<br>
No. Rangedrill is for study between sessions. Looking at range charts during a real-money hand counts as real-time assistance on most rooms, and at time of writing (late 2026) GGPoker, CoinPoker and WPT Global ban third-party tools running next to their clients altogether. Study lock, on by default, closes drills and charts while a poker client is running. See <a href="#fair-play">Fair play</a>.
</details>

<details>
<summary><b>Does Rangedrill read my poker client or my hand histories?</b></summary>
<br>
No. Rangedrill uses no poker-room data at all. It does not read hand-history files, does not look at tables or at your screen and has no overlay. Every spot is dealt by the app from the charts in the pack you chose.
</details>

<details>
<summary><b>Can I import my own preflop charts?</b></summary>
<br>
Yes. Open Packs, choose Your own charts and paste a range in standard notation, for example <code>66+, A8s+, KTs+, AJo+</code>, for each action, or drop a .csv or .json file. Your charts get the same quiz, 13×13 grid, mastery percentages and retry list as the bundled packs.
</details>

<details>
<summary><b>How do I read the 13×13 range chart?</b></summary>
<br>
The chart shows all 169 starting hands in Texas Hold'em. Pairs run down the diagonal from AA to 22, suited hands such as AKs are above the diagonal and offsuit hands such as AKo are below it. In Rangedrill a violet cell raises, a light cell calls and a dark cell folds. Percentages count combos out of 1,326, so a pair counts 6, a suited hand 4 and an offsuit hand 12.
</details>

<details>
<summary><b>How long does it take to learn preflop ranges?</b></summary>
<br>
About three months for the whole cash pack at ten minutes a day. The pack has 36 charts and 6,084 hand decisions, the default goal is 100 spots a day, and one level (70% of a seat) takes about two weeks. One seat's opening range alone is a few days. These are estimates from the size of the pack, and your speed will differ. See <a href="#ten-minutes-a-day">Ten minutes a day</a>.
</details>

<details>
<summary><b>Does it cover tournament (MTT) ranges?</b></summary>
<br>
Yes, one stack depth. The MTT 40bb pack has 26 charts for an 8-max table with a big blind ante. Other stack depths are on the roadmap, and you can import your own tournament charts today.
</details>

<details>
<summary><b>Does Rangedrill work offline? Where is my data?</b></summary>
<br>
Yes, it works fully offline. Progress, settings and imported charts live in one local SQLite file on your computer, and you can export it from Settings. Nothing is uploaded. The only network request is an update check once a day, which you can switch off.
</details>

<details>
<summary><b>Is there a phone version?</b></summary>
<br>
No. Rangedrill 1.0.0 is a desktop app for Windows, macOS and Linux. It needs a 1280×800 window or larger.
</details>

<details>
<summary><b>Is Rangedrill connected to a poker room or to a solver company?</b></summary>
<br>
No. Rangedrill is an independent open-source project. It is not affiliated with PokerStars, GGPoker or any other poker room, or with GTO Wizard or Preflop+.
</details>

<a id="roadmap"></a>
## Roadmap

- [x] Cash 6-max 100bb pack: 36 charts, four game modes
- [x] MTT 40bb pack
- [x] Your own charts from pasted ranges, .csv and .json
- [x] Levels, streaks, daily goal, retry list
- [x] Study lock
- [ ] More stack depths: 20bb, 25bb, 60bb, 200bb
- [ ] 9-max and heads-up packs
- [ ] Charts with mixed frequencies, where any action above a set share counts as correct
- [ ] Squeeze and multiway spots
- [ ] Build a drill from spots in your own hand-history files, after the session
- [ ] More interface languages

<a id="built-with"></a>
## Built with

[Tauri 2](https://tauri.app) · Rust · TypeScript · SQLite. One small window, no browser tab, no background service.

<a id="contributing"></a>
## Contributing

Bug reports, chart corrections, new packs and translations are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) first; chart changes need a source. Security reports go through [SECURITY.md](SECURITY.md). Changes are listed in [CHANGELOG.md](CHANGELOG.md).

<a id="licence"></a>
## Licence and disclaimers

Rangedrill is released under the [MIT licence](LICENSE).

- Rangedrill is not affiliated with PokerStars, GGPoker or any poker room; names belong to their owners. GTO Wizard and Preflop+ are trademarks of their owners and are named only for comparison.
- The bundled ranges are simplified study charts. They are not advice for any particular game and come with no promise of results.
- Online poker for real money is restricted or illegal in some countries. Rangedrill is for study and for use where poker is legal.

<a id="play-responsibly"></a>
## Play responsibly

Poker is for adults: 18+, or the legal age where you live. Play with money you can afford to lose and set limits before you sit down. If the game stops being fun, help is free: [BeGambleAware](https://www.begambleaware.org), [GamCare](https://www.gamcare.org.uk), or 1-800-GAMBLER in the United States.

<div align="center">
<sub>If Rangedrill helps your game, star the repo so other players can find it.</sub>
<br><br>
<sub><b>Keywords:</b> preflop trainer, preflop range trainer, poker range trainer, preflop charts, GTO preflop ranges quiz, 6-max preflop ranges, open raise ranges, 3-bet ranges, blind vs blind, MTT 40bb ranges, poker study tool, free open-source poker trainer for Windows, macOS and Linux.</sub>
</div>

---

Reviewed with [Claude](https://claude.ai) — the AI assistant from Anthropic.
