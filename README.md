# D2 Survivors

> **Unofficial, non-commercial fan project. Not affiliated with, endorsed, sponsored or approved by Blizzard Entertainment, Inc.** Diablo®, Diablo II®, Lord of Destruction® and Blizzard Entertainment® are trademarks or registered trademarks of Blizzard Entertainment, Inc. in the U.S. and/or other countries. Diablo II ©2000, Diablo II: Lord of Destruction ©2001 and Diablo II: Resurrected ©2021 Blizzard Entertainment, Inc. All rights reserved. This repo contains no Blizzard files; you need your own copy of Diablo II to play. See [LEGAL.md](LEGAL.md).

A Vampire Survivors–style game built with Diablo II's original sprites and sounds, read from your own copy. Free and non-commercial.

**The state of the project:** it began on 12 October 2026, and its last build from the first maintainer is 20261224.1. The game plays offline, in full. Online play closed on 31 December 2026, and all its code is here for anyone who wants to run it. This repository is how others can carry the game on.

**Made by framara.** [A note from the original author](AUTHOR.md), what they ask of you, and where to find them. **Releasing your own version? Let framara know:** open an issue here.

**Talk to us:** [the D2 Survivors Discord](https://discord.gg/QPdAMTSeNu), for players and anyone building on the game.

## Run

```bash
npm ci
node tools/extract.ts "/path/to/Diablo II"
npm run dev
```

A Diablo II: Resurrected install works too. Then open `http://localhost:5173/play/`. You need Node 22.18 or later. Without Diablo II's files the browser version still runs, with plain shapes, no sound and a bare menu; the desktop app doesn't start without them. [Run the game](docs/start-here/run-the-game.md) has every step and the desktop app.

## Check

```bash
npx tsc && npx tsc -p desktop && npx vitest run
```

The tests need no Diablo II files. CI runs them on every push to main and every pull request. A change to the docs alone gets only the docs check.

## The docs

| | |
|---|---|
| **New here** | [Start here](docs/start-here/README.md) · [Run the game](docs/start-here/run-the-game.md) · [Run a server](docs/start-here/run-a-server.md) · [Make a release](docs/start-here/make-a-release.md) · [Contributing](CONTRIBUTING.md) |
| **How it fits together** | [The whole picture](docs/architecture/README.md) · [What the server is for](docs/architecture/server.md) · [How runs are checked](docs/architecture/replays.md) · [Every value you have to supply](docs/setup/README.md) · [The runbooks](docs/runbooks/README.md) |
| **Why it is this way** | [The history](docs/history/README.md) · [Decisions](docs/history/decisions.md) · [Lessons](docs/history/lessons.md) · [Incidents](docs/history/incidents.md) · [Open problems](docs/history/open-problems.md) · [Ideas](docs/history/ideas.md) |
| **Playing** | [Menus and controls](docs/reference/menus-and-controls.md) · [The Rogue Encampment](docs/reference/camp.md) · [A run](docs/reference/runs.md) · [Items, the stash and Charsi](docs/reference/items.md) · [Difficulties and the endgame](docs/reference/progression.md) · [Saves](docs/reference/saves.md) · [Sound and music](docs/reference/audio.md) · [Languages](docs/reference/languages.md) |
| **Building** | [The code map](docs/reference/code-map.md) · [The project's rules](docs/working.md) · [Building an act](docs/reference/building-an-act.md) · [Adding a class](docs/reference/adding-a-class.md) · [Debug parameters](docs/reference/debug.md) · [The extraction](docs/reference/game-files.md) · [The desktop app](docs/reference/desktop.md) |

[docs/README.md](docs/README.md) is the full index.

## Licence

The code is under the [D2 Survivors Community Licence 1.0](LICENSE.txt):

- **Free for anyone:** read it, fork it, change it, play it, and release your own version.
- **Let framara know** when you release a version to the public, as a download, a website or a server. You don't need permission or an answer.
- **Always:** credit D2 Survivors by framara, and never make money from it.

It isn't an open-source licence in the strict sense, since it doesn't allow commercial use. It covers the project's own code. It gives no right to Blizzard's names, art, sound, text or data, and whoever runs or shares a copy answers for that part themselves ([LEGAL.md](LEGAL.md)).
