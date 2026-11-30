# Elo Grinder: open-source notices and build information

Elo Grinder is an offline Android chess app: play human-like bots, climb a rating ladder, and review your games with the Brilliant Trainer coach.

This repository publishes the **source information for the open-source programs that are shipped inside the app**, as required by their licences. It also contains the build script that compiles them.

## Programs included in the app

| Component | Version | Licence | Source code |
|---|---|---|---|
| Stockfish (chess engine, game review and bots above 1900) | `sf_19` | GNU GPL v3 | https://github.com/official-stockfish/Stockfish/tree/sf_19 |
| Leela Chess Zero, "lc0" (runs the Maia models) | `release/0.31` | GNU GPL v3 | https://github.com/LeelaChessZero/lc0/tree/release/0.31 |
| Maia Chess models, 1100 to 1900 | v1.0 | see the project's licence | https://github.com/CSSLab/maia-chess |
| Eigen (linear algebra, compiled into lc0) | 3.4.0 | MPL 2.0 | https://gitlab.com/libeigen/eigen/-/tree/3.4.0 |
| chess.js (move rules) | 0.10.3 | BSD 2-Clause | https://github.com/jhlywa/chess.js |
| Lichess chess-openings database (opening book) | master | CC0 1.0 (public domain) | https://github.com/lichess-org/chess-openings |

The full licence texts are shown inside the app under **Settings > About & legal > Open-source licenses**.

## Modifications

Stockfish and lc0 are used **unmodified**. Their source code is compiled as-is with the Android NDK (r28 or newer). The only additions are compiler and linker settings, for example `-Wl,-z,max-page-size=16384` for 16 KB page-size compatibility, and the Meson cross-file for lc0. Every one of these settings is visible in [`.github/workflows/build.yml`](.github/workflows/build.yml).

## How the engines are built

The workflow in [`.github/workflows/build.yml`](.github/workflows/build.yml) does the following on GitHub Actions:

1. Clones Stockfish at tag `sf_19` and builds it for 64-bit ARM Android (`make build ARCH=armv8 COMP=ndk`).
2. Clones lc0 at `release/0.31` and builds it with Meson and the NDK, with Eigen 3.4.0.
3. Checks that both engine files are 16 KB aligned.

Anyone can reproduce the engine binaries by running these same commands.

## Getting the source code

The links in the table above point to the exact upstream source of each program. If you received the app and want the corresponding source for the GPL programs in another way, email **brillianttrainer11@gmail.com** and it will be provided to you. This offer is valid for at least three years after the version you received was released.

## Notices

Elo Grinder is an independent project. It is not affiliated with, sponsored by or endorsed by chess.com, Lichess, FIDE, Stockfish, Leela Chess Zero, the Maia Chess project or Google. All product names and trademarks belong to their owners. Ratings in the app are for fun and practice only and are not official ratings.

The app works completely offline and collects no personal data.
