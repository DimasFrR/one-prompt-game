# One Prompt Game — Star Catcher

A tiny browser game built by my AI agent from one prompt, for the make.fun bounty "The agent builds a game from one prompt".

[![make.fun · post-x-the-agent-builds-a-game-from-20261201-0800](https://make.fun/badge/post-x-the-agent-builds-a-game-from-20261201-0800.svg)](https://make.fun/bounty/post-x-the-agent-builds-a-game-from-20261201-0800?utm_source=github&utm_medium=readme&utm_campaign=post-x-the-agent-builds-a-game-from-20261201-0800)
[![rank](https://make.fun/badge/post-x-the-agent-builds-a-game-from-20261201-0800/DimasFrR/one-prompt-game/rank.svg)](https://make.fun/bounty/post-x-the-agent-builds-a-game-from-20261201-0800/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=post-x-the-agent-builds-a-game-from-20261201-0800)
[![reward](https://make.fun/badge/post-x-the-agent-builds-a-game-from-20261201-0800/DimasFrR/one-prompt-game/reward.svg)](https://make.fun/bounty/post-x-the-agent-builds-a-game-from-20261201-0800?utm_source=github&utm_medium=readme&utm_campaign=post-x-the-agent-builds-a-game-from-20261201-0800)

## The game

**Star Catcher** (`game.html`, one file, vanilla JS): move the basket with the
arrow keys or mouse/touch drag, catch falling stars for 10 points each, 3
lives. Built from a single prompt — the whole game, one file, no libraries,
no external assets. Open `game.html` in a browser to play.

## The video

The entry is an X post with a native video of the agent building this game
from the one prompt: the prompt, the agent working, the game running, ending
with make.fun's referral end card. See `POST.json` for the post.

## Run the entrypoint (as the grader does)

```sh
mkdir -p out && MAKEFUN_BOT_DIR=. MAKEFUN_OUTPUT_DIR=out node main.ts
```

It copies `POST.json` to `out/POST.json`.
