---
description: Run a single stage of the Penny Page pipeline in the current working folder.
argument-hint: <fetch|icp|branding|copy|design|build> [working-folder]
---

Run exactly ONE pipeline stage named in: $ARGUMENTS

Map the stage name to its skill and invoke only that skill, using the current working folder (default `./redesign-output/` — ask if ambiguous):

- fetch → penny-fetch
- icp → penny-icp
- branding → penny-branding
- copy → penny-copy
- design → penny-design
- build → penny-build

Before running, confirm the stage's required input files exist in the working folder; if not, tell the user which earlier stage to run first. After running, report the files written.
