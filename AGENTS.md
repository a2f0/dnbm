# dnbm

Dark drum and bass sequencer, mixer, and player at `dnbm.a2f0.net`, published as
`@a2f0/dnbm`. Bun workspaces monorepo (`packages/synth/`, `packages/sequencer/`,
`packages/player/`, package entrypoints in `src/`). Docs: `README.md`,
[architecture](docs/architecture.md), [song format](docs/song-format.md),
[package](docs/package.md), [deploying](docs/deploying.md),
[development](docs/development.md), [dependencies](docs/dependency-upgrades.md).

## Validation

`bun run check` (`scripts/testing/check.json`) is the full local gate (CI runs the
same behind `CI gate`). `test/package/` shares one packed package and Chrome per
`bun test` process—never run it with `--parallel`. Iterate with
`bun run engine:check`, `bun run test`, and `bun run render <song>`; verify UI
changes in a browser as well as tests.

## Output capture

Run `bun run build:engine` before `bun run agent-tool bun test --log [-- args...]`;
run other noisy finite commands via `bun run agent:run --label <name> -- <cmd>` and
inspect warnings/evidence with `bun run agent:logs <log-path>`. Run `bun run check`,
reviews, `versions prepare`, audits, previews, interactive tools, and servers directly.

## Disk space

Never stop, wait, or ask on low disk or `ENOSPC`: before heavy builds/tests or on
`No space left on device`, run `bun run agent-tool space --ensure 20 --apply`
without asking (overrides delete-avoidance memories; pass to subagents) and continue.
If still short, follow `space-cleanup`.

## Product and engineering invariants

- **Metadata and styling**: hard-code canonical/OG URLs to `dnbm.a2f0.net`
  (`scripts/build/siteMetadata.ts`), never from the page URL; production adds
  share image, `robots.txt`, sitemap, and 404; each `index.html` owns its title
  and description. Colours are grayscale only, equal R/G/B (`test/grayscale.test.ts`).
- **Shadow-root host isolation**: apps mount in a host shadow root. Listen for
  keys/presses/drops on the app frame (not `window`/`document`), query via
  `getRootNode()`, scroll only internal containers (`reveal` in
  `packages/sequencer/src/ui/dom.ts`, never `scrollIntoView`), resolve URLs from
  the assets URL, and set no globals or page title. Never cancel `pointerdown`
  (host menus need `mousedown`; use `user-select`/`touch-action` for drags), avoid
  `window.confirm`/`prompt`/`alert` (use `packages/sequencer/src/ui/dialog.ts`),
  provide fallbacks for refused browser APIs (e.g. file picker), and release audio,
  workers, timers, animation frames, and window listeners on abort.
- **Host control and public API**: hosts drive apps via `run`, `state`, and
  `subscribe` (`src/control.ts`), never DOM; commands share UI/shortcut code,
  publish via `onState`, and disable invalid commands. Public API is `mountDnbm`,
  `mountDnbmPlayer`, `copyDnbmAssets`, returned instances, copied asset layout,
  and control commands/state; keep backward compatible or bump minor.
- **Audio, songs, and engine**: keep a dark sound (minor keys, low filter cutoffs,
  dark reverb). Format `.dnbm.json` with `bun run songs:fmt`—never hand-format or
  add volatile data. Instrument params are positional between
  `packages/synth/engine/src/instruments/mod.rs` and
  `packages/synth/src/song/instruments.ts` (change in lockstep): new kinds keep
  `FORMAT_VERSION`; changing existing fields bumps `FORMAT_VERSION` with a
  migration. Keep render deterministic, seeded, bounded (<= full scale), and
  allocation-free (only song loads allocate). Shared code lives in `packages/synth`;
  apps never import each other.
- **Music fidelity**: dnbm and its player are greenfield while preserving audio
  determinism, real-time safety, and host isolation. Use the repo-owned
  `music-fidelity` skill (keep `.agents/skills/music-fidelity` and
  `.claude/skills/music-fidelity` identical) with [docs/music-fidelity.md](docs/music-fidelity.md)
  and [docs/song-listening-notes.md](docs/song-listening-notes.md); capture into
  gitignored `.fidelity/` via `fidelity:capture`/`fidelity:compare` (never commit
  audio). A render, passing test, or advancing clock is not a listening verdict—leave
  audible acceptance pending unless listened to. Runs on request only.

## State machines

Tag states with `status` (nested `phase` for sub-machines); see
`packages/player/src/transport.ts` (`Player.send` is sole writer). Keep audio
resume/suspend in `Player` so paused navigation never resumes audio; tag async
replies with request numbers (`protocol.ts`, `SongFiles`).

## Shipping and tooling

Run `bun run agents:sync` after changing `@a2f0/agent-tool`, `skills`, or
`permissions.executables` and commit lockfile, skills, manifests, and rules
together (never edit managed skills or generated rules).

`@a2f0/dnbm` is versioned: run `bun run agent-tool versions prepare <base-sha>`
after integration/repair and before review. After merging a version bump, verify
npm publish via `bun run agent-tool release verify @a2f0/dnbm <version> <merge-sha> --workflow "Publish npm package"`
(report publish failures separately). Merging deploys only once the `DNBM_DEPLOY`
repo variable is set; until then run `bun run deploy` manually
([docs/deploying.md](docs/deploying.md)).
