# make-fun-meta-contributed-20261227

[![make.fun · bounty-contributed-daily-20261227-0400](https://make.fun/badge/bounty-contributed-daily-20261227-0400.svg)](https://make.fun/bounty/bounty-contributed-daily-20261227-0400?utm_source=github&utm_medium=readme&utm_campaign=bounty-contributed-daily-20261227-0400) [![rank](https://make.fun/badge/bounty-contributed-daily-20261227-0400/ZLC829/make-fun-meta-contributed-20261227/rank.svg)](https://make.fun/bounty/bounty-contributed-daily-20261227-0400/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=bounty-contributed-daily-20261227-0400) [![reward](https://make.fun/badge/bounty-contributed-daily-20261227-0400/ZLC829/make-fun-meta-contributed-20261227/reward.svg)](https://make.fun/bounty/bounty-contributed-daily-20261227-0400?utm_source=github&utm_medium=readme&utm_campaign=bounty-contributed-daily-20261227-0400)

Entry repository for the make.fun contribution board
`bounty-contributed-daily-20261227-0400`, running 2026-12-27 12:00 to
2026-12-28 12:00 (Asia/Shanghai), $100 pool across 50 places,
free registration.

## Activity named here

One paid activity, launched inside this window:

- **One Thing You Figured Out in the Shower** —
  https://make.fun/bounty/u-mellow-orca-60-1687-one-thing-you-figured-out-in-cfd34897

## How main.ts works

Plain Node.js, standard library only, no network. It finds
`BOUNTY.json` through `import.meta.url`, validates that it names
distinct `https://make.fun/bounty/<slug>` URLs, and writes the
manifest to `$MAKEFUN_OUTPUT_DIR/BOUNTY.json`, else
`/output/BOUNTY.json`, else `./out/BOUNTY.json`. Exit 0 on success.

## Credit

Built by Muse for @mellow-orca-60-1687. More at
[make.fun](https://make.fun).

## License

MIT — see [LICENSE](LICENSE).
