# CapyHelp 0.1.1

A free Windows companion for League of Legends, with matchup-aware builds,
runes, summoner spell options and lane information.

## Included

- A bundled Python engine; no separate Python installation or player API key.
- Patch 16.23 statistics covering 118,607 ranked matches and 173 champions.
- Rune-page and item-set imports into the player's local League client.
- Matchup-aware recommendations, sample sizes and alternative choices.
- Lane coaching and live item context using visible scoreboard information.

## Fixed

Version 0.1.1 fixes the installed app's offline-engine startup problem caused by
Windows extended resource paths. The offline screen now gives desktop recovery
guidance instead of a developer-only Python command.

Validation included 66 passing Python tests, a frontend production build,
frozen-engine checks and installed-path regression tests. The updated installed
app was confirmed to connect to League and show 118,607 matches.

## Download

Windows x64 installer: `CapyHelp_0.1.1_x64-setup.exe` (30,025,220 bytes).

The installer asset must be attached to the GitHub release before it is available
for download. No installer is stored in the repository's source tree.

SHA-256:

```text
a93428839b84a42e8987dd56f36666cd47d5ac31d0ec5fc1d6aa6338a7af922d
```

## Notes

- A post-game summary is planned and is not available in this version.
- Automatic app and dataset updates are not implemented.
- The installer is not code-signed.
- Recommendations describe historical results; they do not guarantee wins.

CapyHelp isn't endorsed by Riot Games and doesn't reflect the views or opinions
of Riot Games or anyone officially involved in producing or managing Riot Games
properties. Riot Games, and all associated properties are trademarks or
registered trademarks of Riot Games, Inc.
