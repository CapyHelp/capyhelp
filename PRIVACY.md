# Desktop app privacy

This document describes CapyHelp 0.7.2's data flow. Other websites and services
linked from this repository have their own policies.

## No CapyHelp account

The desktop app does not require registration, a Riot password or a player-supplied
Riot Developer API key. No gameplay telemetry or advertising tracker is built
into the player app.

## Local client information

CapyHelp reads your own running League client through the local League Client
API. For live suggestions it may read information available on the in-game
scoreboard through Riot's local Live Client Data API.

This information is processed on your PC. It is not uploaded to the statistics
crawler. Optional rune-page and item-set imports write the chosen configuration
to your own client; they do not automate in-game inputs.

## Saved on your PC

For the Home page, CapyHelp keeps your recent games and LP history in a file in
your Windows user folder (`%APPDATA%\com.capyhelp.desktop`). The client only
returns recent games, so older ones are remembered there. The saved games can
include the names of the other players in them. The file is not uploaded.

## Statistics

A separate crawler collects public ranked-match and timeline data using the
Riot Developer API. It prepares aggregate statistics for the desktop app.
The distributed player app does not contain that crawler, its API key, raw
match records or crawl progress databases.

The current crawler uses Match-V5 match lists, match details and timelines,
alongside League-V4 ranked ladder sampling. Player identifiers are not included
in the aggregate tables distributed with the app.

## Artwork and downloads

The app may load public champion and item artwork from CommunityDragon. That
provider receives ordinary request metadata, including your IP address, when
your PC requests those assets. This means the app should not be described as
making no external network requests.

When CapyHelp opens, it asks GitHub whether a newer version has been released,
and it downloads the new setup if you choose Update. GitHub receives ordinary
request metadata, including your IP address. No game data or account details are
sent.

GitHub hosts this repository and release downloads. Visiting GitHub, downloading
an installer or opening an issue is subject to GitHub's own privacy practices.

## Diagnostics and support

The engine can write a local diagnostic log. Review and redact a log before
sharing any part of it. Never post `.env` files, API keys, League lockfiles or
client authentication tokens in an issue or screenshot.
