<p align="center"><img src="assets/icon-512.png" alt="CapyHelp pixel capybara mascot" width="112"></p>

<h1 align="center">CapyHelp</h1>

<p align="center">A free Windows companion app for League of Legends.</p>
<p align="center">Builds · Runes · Summoner spells · Matchup tips</p>

CapyHelp brings matchup-aware recommendations into one desktop app, so you can
spend less of champion select switching between tabs. Explore options for your
champion, lane opponent and enemy composition, then import a rune page and item
set into your own League client.

**Current build: 0.1.1 · Windows x64 · No CapyHelp account required**

**[Website](https://capyhelp.online/) · [Releases](https://github.com/CapyHelp/capyhelp/releases) · [Report a bug](https://github.com/CapyHelp/capyhelp/issues/new/choose)**

The first installer release is being prepared. Once published, the Windows
installer will be available in the **Releases** section. This repository
contains product documentation and release downloads; application source code
is not published here.

## What it does

- **Build suggestions:** boots, core items and alternatives with observed results
  and sample sizes.
- **Runes and spells:** matchup-based options, with champion-wide fallbacks when
  the matchup sample is limited.
- **Local imports:** import a rune page and item set, with optional imports when
  you lock in your champion. Importing an item set does not buy items in-game.
- **Lane matchup information:** early lane patterns, recall timings and historical
  gank tendencies from aggregated match timelines.
- **Live context:** item suggestions can adapt to visible scoreboard information,
  such as owned items and enemy scores.

Recommendations offer options and context. You make the gameplay decisions.

## Dataset snapshot

The bundled patch **16.23** snapshot contains **118,607 ranked matches**, primarily
from **EUW, Korea, North America and Vietnam**. Not every champion, role or
matchup has the same sample size.

Statistics are precomputed separately and distributed as aggregate tables.
Historical win rates are not promises of performance: an item's observed win
rate may reflect game length, player skill or whether its buyer was already ahead.

## Quick start

1. Download `CapyHelp_0.1.1_x64-setup.exe` from Releases.
2. Run the installer and open CapyHelp from the Start menu.
3. Open the League client and enter champion select.
4. Review the suggestions and import your preferred loadout.

Python does not need to be installed separately. See [Installation](docs/INSTALLATION.md)
for requirements and troubleshooting.

## Privacy and fair play

Your client and live-session information is processed locally. The player app
does not call the Riot Developer API or contain the statistics crawler's API key.
Public artwork may be requested from CommunityDragon, which receives ordinary
network metadata for those requests.

CapyHelp does not automate movement, aiming, ability casts, last-hitting or item
purchases, and does not expose fog-of-war information or track enemy cooldowns.

Read [Privacy](PRIVACY.md) and [Fair play](FAIR_PLAY.md) for details.

## Project status

CapyHelp is an early desktop release. Version 0.1.1 fixes an installed-app startup
issue involving Windows resource paths. A post-game summary is planned and is
not currently available. Updates are installed manually from Releases.

Riot product review and production API access remain subject to Riot's approval.
No approval or endorsement is claimed.

## Feedback

Use this repository's Issues section to report a bug or suggest an improvement.
Include the app version, Windows version, steps to reproduce and a cropped
screenshot if helpful. Never include API keys, `.env` files or League client
authentication tokens. See [Support](SUPPORT.md).

## Riot Games notice

CapyHelp isn't endorsed by Riot Games and doesn't reflect the views or opinions
of Riot Games or anyone officially involved in producing or managing Riot Games
properties. Riot Games, and all associated properties are trademarks or
registered trademarks of Riot Games, Inc.
