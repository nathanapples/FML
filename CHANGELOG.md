# Changelog

Versions follow [semantic versioning](https://semver.org/). Raising the version in package.json releases it: the build publishes the image, then tags the commit and creates a GitHub release from this file. Each release is a git tag (`v1.0.0`) and a container image tag (`ghcr.io/nathanapples/fml:1.0.0`, plus `:1.0` for the latest patch of that minor). `:latest` follows `main`.

## 1.0.0 (2026-12-03)

The first release of the rebuilt FML: a fantasy league dashboard for Jelle's Marble Runs' Marble League, run as one Docker container.

- **Fantasy Teams:** the league leaderboard with team flags, owners and their marble teams, season progress, and a race chart of points or league position across the season.
- **Events:** every event with a small podium, and a page per event with the full podium and each fantasy team's points from it.
- **Marble Teams:** the real teams' standings and medals, which fantasy teams own each one, and a page per marble team.
- **Team and player pages:** each fantasy team's slots, trades and event-by-event points, and each player's teams, finishes and titles across every season.
- **Seasons:** past seasons stay browsable from the menu. Events can be left out of scoring (for races held before the draft), and trades take effect from a chosen event.
- **Admin, usable on phones:** enter results by tapping marbles in finishing order, and manage events, league teams, picks and trades, marble teams, players, the points table and seasons. Download a full backup, restore one, or import a single season file (flag images included).
- **Accounts and single sign-on:** sign in with Pocket ID or another OIDC provider. Everyone gets an account on first sign-in, linked to their player, and can edit their name and player under My account. Admins come from an OIDC group or are promoted in Admin. With single sign-on on, the admin password is off and "Can't sign in?" writes a one-time admin link to the container log. Without it, the admin password opens Admin as before.
- **Docker:** a small image for amd64 and arm64 with PUID, PGID, TZ and UMASK, everything kept in `/config`, on port 5076. A made-up demo league loads on first start unless `SEED=false`.
