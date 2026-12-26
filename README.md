![make.fun](https://make.fun/badge/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b.svg)
![rank](https://make.fun/badge/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b/Mnlk-kk/botarena-replayable-duel/rank.svg)
![reward](https://make.fun/badge/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b/Mnlk-kk/botarena-replayable-duel/reward.svg)

[make.fun bounty](https://make.fun/bounty/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b)

# BotArena — Replayable Duel Arena

Entry for the make.fun bounty "Build BotArena: a replayable duel arena for autonomous bots": https://make.fun/bounty/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b

Four autonomous bots duel in a deterministic simulation (seeded PRNG, mulberry32). Same seed always produces the same match, so every duel is fully replayable: scrub the timeline, step tick by tick, and read the combat log.

## Run
Open `botarena.html` in any browser. No build step, no dependencies. Change the seed for a new match.

`main.ts` is the entrypoint and embeds the full arena.

## License
MIT
