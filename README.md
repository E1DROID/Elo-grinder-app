# Elo Grinder: open-source notices and build information

Elo Grinder is an offline Android chess app: play human-like bots, climb a rating ladder, and review your games with the Brilliant Trainer coach.

This repository publishes the **source information for the open-source programs that are shipped inside the app**, as required by their licences. It also contains the build script that compiles them.

## Programs included in the app

| Component | Version | Licence | Source code |
|---|---|---|---|
| Stockfish (chess engine: game review and bots above 2600) | `sf_19` | GNU GPL v3 | https://github.com/official-stockfish/Stockfish/tree/sf_19 |
| Maia-3 (human-like bot model, runs for bots 600 to 2600) | commit `391ba4f` of the Maia authors' `maia-platform-frontend` repo (`public/maia3/maia3_simplified.onnx`) | GNU AGPL v3 (Maia-3 project) | https://github.com/CSSLab/maia3 |
| ONNX Runtime for Android (runs the Maia-3 model) | 1.27.0 | MIT | https://github.com/microsoft/onnxruntime |
| chess.js (move rules) | 0.10.3 | BSD 2-Clause | https://github.com/jhlywa/chess.js |
| Lichess chess-openings database (opening book) | master | CC0 1.0 (public domain) | https://github.com/lichess-org/chess-openings |

The full licence texts are shown inside the app under **Settings > About & legal > Open-source licenses**.

## How the bots use Maia-3

Maia-3 is a neural network that predicts the move a human of a given rating would play. Elo Grinder gives it two numbers for every single move: the **bot's current Elo** and the **player's current Elo**. Both ratings change after every game, so the bots always adapt to the latest ratings. The network's move probabilities are sampled (slightly sharpened, with freak moves cut off) to pick the bot's move. Bots above 2600 are played by Stockfish with an Elo limit. If Maia-3 is too slow for a fast time control, a quick Stockfish move is played instead.

## Modifications

Stockfish and the Maia-3 model are used **unmodified**. Stockfish is compiled as-is with the Android NDK (r28 or newer); the only additions are linker settings, for example `-Wl,-z,max-page-size=16384` for 16 KB page-size compatibility. The Maia-3 file is downloaded unchanged at build time from a fixed commit and checked against a SHA-256 checksum. Every one of these steps is visible in [`.github/workflows/build.yml`](.github/workflows/build.yml).

## How the app is built

The workflow in [`.github/workflows/build.yml`](.github/workflows/build.yml) does the following on GitHub Actions:

1. Clones Stockfish at tag `sf_19` and builds it for 64-bit ARM Android (`make build ARCH=armv8 COMP=ndk`).
2. Downloads the Maia-3 model (about 45 MB) from the fixed commit and verifies its checksum.
3. Bundles the licence texts, builds the APK and the signed AAB, and checks that every native library is 16 KB aligned.

Anyone can reproduce the result by running these same commands.

## Getting the source code

The links in the table above point to the exact upstream source of each program. If you received the app and want the corresponding source for the GPL and AGPL programs in another way, email **brillianttrainer11@gmail.com** and it will be provided to you. This offer is valid for at least three years after the version you received was released.

## Notices

Elo Grinder is an independent project. It is not affiliated with, sponsored by or endorsed by chess.com, Lichess, FIDE, Stockfish, the Maia Chess project or Google. All product names and trademarks belong to their owners. Ratings in the app are for fun and practice only and are not official ratings.

The app works completely offline and collects no personal data.
