# Release notes

## 0.7.2

- Tell you when a new version is out, with an Update button that downloads it,
  checks it, installs it and opens CapyHelp again. If you choose Not now, it asks
  again after six more openings. It never asks during champ select or a game.
- Fix the Ban button, which could stay greyed out on your ban turn.
- Show your starting items first in the in-game bar.
- Update the overlay almost instantly when you buy an item or level an ability.
- Keep the overlay off the loading screen.
- Remove the small hover boxes.

## 0.7.0

- Use far less memory during a game: about 38 MB instead of about 442 MB when the
  window is behind League or minimized (measured on one PC with a simulated game).
  The page closes while nobody can see it and comes back where you left it.
- Draw the in-game overlay and ability highlight directly with Windows, without a
  browser. They look and behave the same.
- Replace the statistics database with a compact one. Builds are identical and
  lookups are about 17 times faster.
- Cut the CPU use of the open window from about 60% to 3-9% of one core.
- Run the coach engine at a lower priority than the game.
- Make the setup window smaller and simpler, and the download 26 MB.

## 0.6.1

- Add CapyHelp's own setup window, for installing and updating.

## 0.6.0

- Add a Home page with rank, LP history, recent games, champions and a focus area.

## 0.4 and 0.5

- Add the in-game item overlay, which can be moved and locked.
- Add a highlight around the ability to level next.
- Improve the lane coach.
- Fix upgraded boots being treated as if you had no boots.

## 0.3.4

- Add champion and ban suggestions from your role, lane and both teams.
- Add complete six-item builds, starting items and a clearer item-set layout.
- Say when a recommendation uses another role's data or pooled late-item statistics.
- Improve item-set import checks, off-role picks and champions that do not buy boots.

## 0.1.1

- Fix installed-app startup when Windows returns an extended resource path that
  DuckDB previously treated as a wildcard pattern.
- Bundle the player engine, Python runtime, aggregate statistics and dimensions
  so the app runs without the developer's project folder.
- Replace the developer-only offline Python command with desktop recovery guidance.
- Include the patch 16.23 snapshot of 118,607 ranked matches and 173 champions.
- Include whole-team damage and estimated crowd-control context in boot scoring,
  with more cautious evidence requirements for later-item recommendations.

Validation included 66 passing Python tests, the frontend production build, and
isolated bundled-engine checks using the Windows path format that caused the
startup failure. The updated installed app was confirmed to connect to League
and display the expected dataset.

## Known limitations

- The overlay needs League in Borderless or Windowed mode.
- The installer is not code-signed, so Windows may show a warning.
- Application updates and dataset updates are not automatic.
- Results can be less representative for bot games, off-role picks and sparse matchups.
- Item win rates are observational and may reflect players already being ahead.
