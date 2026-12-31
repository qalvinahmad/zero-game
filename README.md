<p align="center"><img src="assets/icon.png" width="96" alt="Zero icon"></p>

<h1 align="center">Zero</h1>
<p align="center">Multi-sport scoreboard, tournaments and a commentator desk — offline, on any device.</p>

<p align="center">
  <a href="https://zerogame.vercel.app"><b>Open the web app</b></a> ·
  Flutter · Android · iOS · Web · Desktop · EN / ID / AR
</p>

<p align="center"><img src="assets/promo.gif" width="320" alt="Zero in use: scoring a badminton match, opening the commentator desk and the post-match report"></p>

## About

Zero keeps score for pickup games and small tournaments, and turns the match log into
talking points for whoever is holding the mic. Every point is stored with time, set and
score, so the app can flag set and match points, spot scoring runs, and build a
post-match report from what actually happened. There is no account and no server: all
data stays on the device and can be exported as JSON.

<p align="center">
  <img src="assets/previews/preview-1.png" width="49%" alt="Live scoring for six sports">
  <img src="assets/previews/preview-2.png" width="49%" alt="Commentator desk">
  <img src="assets/previews/preview-3.png" width="49%" alt="Audited play-by-play log">
  <img src="assets/previews/preview-4.png" width="49%" alt="Post-match report">
  <img src="assets/previews/preview-5.png" width="49%" alt="League and knockout">
  <img src="assets/previews/preview-6.png" width="49%" alt="Leaderboard and settings">
</p>

## Features

- **Six sports with their own rules** — soccer and basketball (most goals/points, draws
  allowed), badminton (to 21, win by 2, capped at 30), volleyball (to 25, deciding set to
  15), tennis (deuce and advantage) and custom sets/points.
- **One-tap scoring** — a large +1 per side, undo and −1; every correction is logged.
- **Play-by-play log** — timestamped points with set point, match point and set won
  flagged automatically; filter by scoring or corrections.
- **Commentator desk** — head-to-head, last-5 form, streaks and win probability before
  the match; momentum and pressure notes during it; recap stories after it. Copy or share
  any line in English, Indonesian or Arabic.
- **Post-match report** — player of the match with a rating from points share, the
  longest scoring run and the biggest change between sets.
- **Tournaments** — round-robin leagues with a live table (3-1-0 points) and knockout cups
  with automatic byes; a knockout tie can't be saved, so a winner always advances.
- **History and leaderboard** — per-sport rankings by wins, win rate and points.
- **Personal look** — theme presets, custom colours and fonts, dark/light mode, RTL.

## Screenshots

| Home | Pre-match scout | Live scoring | Play-by-play |
|---|---|---|---|
| ![](assets/screenshots/01-home.jpg) | ![](assets/screenshots/02-setup-scout.jpg) | ![](assets/screenshots/03-live.jpg) | ![](assets/screenshots/04-play-by-play.jpg) |

| Commentator desk | Result | Post-match report | Recap stories |
|---|---|---|---|
| ![](assets/screenshots/05-commentator-desk.jpg) | ![](assets/screenshots/06-result.jpg) | ![](assets/screenshots/07-report.jpg) | ![](assets/screenshots/08-recap.jpg) |

| League table | Knockout cup | Leaderboard | History |
|---|---|---|---|
| ![](assets/screenshots/09-league.jpg) | ![](assets/screenshots/10-cup.jpg) | ![](assets/screenshots/11-leaderboard.jpg) | ![](assets/screenshots/12-history.jpg) |

On a desktop browser the app runs inside a centred phone frame:

![Desktop web](assets/screenshots/13-desktop.jpg)

Names and results in the screenshots are sample data entered for the demo.

## Built with

Flutter · Dart · Riverpod · Hive · flutter_screenutil · Google Fonts · fl_chart ·
share_plus / file_picker · Vercel (web hosting)

Quality checks in the private repository: static analysis clean, 15 automated tests
(scoring rules, tournament save/load, insight engine, app launch in three languages).

## Documentation

- [Documentation](docs/README.md): features, platforms and how to try it
- [Changelog](CHANGELOG.md): what changed and when

## Source code

The source is in a private repository. Access can be shared on request for hiring or
client review.

[Promo video (MP4)](assets/promo.mp4)

<p align="center"><img src="assets/source/private-repo.png" width="760" alt="Private repository on GitHub" /><br><sub>The private repository on GitHub.</sub></p>
