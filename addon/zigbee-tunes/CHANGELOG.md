# Changelog

All notable changes to Zigbee Tunes are documented here. The format is
based on [Keep a Changelog](https://keepachangelog.com/), and the project
follows [Semantic Versioning](https://semver.org/).

## 1.4.6 — Pre-built image: updates no longer build on your machine

### Changed
- **Home Assistant now downloads a ready-made image instead of building one.**
  Until now every install and every update compiled the whole add-on on your
  machine: two complete dependency installs, the TypeScript build and the UI
  build, partly in parallel. On a Raspberry Pi with 4 GB of RAM, the 1.4.5
  update took Docker to 1.5 GB, filled the swap and froze Home Assistant for
  about fifteen minutes. The image is now built by GitHub Actions for amd64
  and aarch64 and published at `ghcr.io/noodlex/zigbee-tunes`; an update is a
  download.

  **Your rules are kept.** The data folder, with the SQLite database, belongs
  to the add-on, not to its image: this update swaps the image and leaves it
  untouched. The old locally built image and its build cache are cleaned up
  by the Supervisor, which also gives that disk space back.

- The standalone Docker image (`docker compose`) no longer type-checks the UI
  while building it — CI already does, on the same commit — which takes the
  heaviest step out of its memory peak.

Nothing about how the add-on behaves changes.

## 1.4.5 — Dependency refresh

### Changed
- **Direct dependencies moved to their latest minor and patch releases**,
  within the majors already declared. Part of it came through the monthly
  Dependabot groups (#39, #40); the rest was taken by hand up to the newest
  releases.

  Shipped in the image: `fastify` 5.12.8 → 5.12.9, `@fastify/cors`
  11.4.1 → 11.4.3, `@fastify/static` 10.1.10 → 10.1.12, `mqtt`
  5.16.1 → 5.18.0, and in the bundled UI `vue`
  3.5.45 → 3.5.47, `vue-i18n` 11.4.18 → 11.5.1, `vue-router` 5.4.0 → 5.7.1.

  Build and test tooling only: `vite` 8.4.3, `vitest` 5.1.2, `tsx` 4.23.16,
  `vue-tsc` 3.4.1, `@vitejs/plugin-vue` 6.1.1, `@types/node` 24.19.5.

  Releases younger than 24 hours were skipped in favour of the previous one,
  per Yarn's default age gate. Three majors are deliberately not taken:
  `@fastify/static` 11, `@types/node` 26 (the images run Node 24) and
  TypeScript 7 in the UI, which `@volar/typescript` still caps below 7.

  Nothing about how the add-on behaves is meant to change. The version is
  bumped because the Supervisor only offers an update when `config.yaml` says
  so, and the runtime packages above do ship in the image.

## 1.4.4 — Patched versions for 44 advisories

### Changed
- **Six transitive packages moved to patched versions.** GitHub was reporting 73
  open Dependabot alerts, 2 of them critical. Every one of the 44 distinct
  advisories is patched within the same major, so this is a lockfile change
  only: no declared range moves, and neither `package.json` is touched.

  - `fast-uri` 3.1.2 → 3.1.9 and 4.1.2 → 4.2.3, from fastify by way of `ajv`
    and `fast-json-stringify`
  - `ip-address` 10.2.0 → 10.7.6 and `ws` 8.20.1 → 8.22.1, both from `mqtt`
  - `esbuild` 0.28.0 → 0.28.2, from `tsx`, the dev runner
  - `tar` 7.5.15 → 7.5.22 and `undici` 6.25.0 → 6.29.1, from `fsevents` by way
    of `node-gyp`

  **None of it was a live exploit path here**, and that is worth recording so
  the next reader does not have to re-derive it. `tar` and `undici` carry both
  criticals and 42 of the 73 alerts, and they hang off `fsevents`, which the
  lockfiles declare `conditions: os=darwin` — so they are never installed on
  Linux or Windows at all; verified by their absence from `node_modules`. The
  `esbuild` advisory needs a development server running on Windows, and `tsx`
  does not run one. What remains parses our own JSON schemas and our own broker
  URL, not anything a stranger supplies.

  They are moved anyway, because Dependabot reads the lockfile rather than the
  install, and 73 standing alerts are how a real one gets missed.

  Nothing about how the add-on behaves changes. The version is bumped because
  the Supervisor only offers an update when `config.yaml` says so, and
  `fast-uri`, `ip-address` and `ws` do ship in the image.

## 1.4.3 — Survive a broker that restarts, or is not listening yet

### Fixed
- **Entities no longer vanish after the broker restarts.** The anti-loop cache
  answers "did I already publish this?", and after a reconnection the honest
  answer is "no idea" — it kept answering "yes". A broker that dies brutally
  rolls its retained messages back to its last autosave (up to half an hour with
  Mosquitto's default). Z2M then republishes its discovery configs, the pipeline
  produces the same bytes, the cache recognises them, and nothing is sent: the
  target topics stay empty.

  Nobody notices, which is the worst part. Home Assistant holds its entities in
  memory, so everything looks fine until its next restart — at which point they
  disappear with no visible cause, long after the event that caused it. The
  payloads were in `payload_cache` the whole time. The cache is now cleared on
  reconnection, at the cost of one idempotent republication.

- **The add-on no longer stays down when the broker is not listening yet.** A
  host reboot starts the broker and this add-on together, and the broker is not
  always ready first; `services: mqtt:need` guarantees one is configured, not
  that it answers. The first connection attempt rejected, the process exited,
  and nothing restarted it — the add-on stayed down until someone noticed. Every
  *later* disconnection was already handled by retrying every 5s. The first
  attempt was the lone exception, and it now follows the same loop.

- **Shutdown no longer hangs when the broker is gone.** Closing gracefully waits
  for queued packets to reach the broker; with no broker they never do, and the
  stop hung until the Supervisor killed it. It now falls back to a forced close
  after 2s. What that drops is a discovery republication, rebuilt from
  `payload_cache` on the next start.

### Added
- A **watchdog** on `/api/health`, so the Supervisor restarts the add-on if the
  process is gone or wedged. The endpoint answers 200 whether MQTT is up or
  down, reporting `degraded` in the body — deliberately: a broker being away is
  not a reason to restart, the client is already retrying, and restarting would
  only throw that retry away.

### Under the hood
- Dependabot now watches npm as well as the GitHub Actions, grouped and
  monthly. A `^` bound permits a newer release; it does not pull one, and CI
  installs with `--immutable` so nothing ever re-resolves. Majors stay out:
  they are decisions rather than updates.

## 1.4.2 — Dependency refresh

### Changed
- Lockfiles deduplicated in both packages. Every direct dependency was already
  at the top of its declared range, so **no version range moved**; what changed
  is the transitive graph, where 4 backend and 25 UI packages were pinned to
  older copies of versions already allowed. Both lockfiles shrink accordingly.
  Nothing about how the app behaves changes.

  Two majors were deliberately left out:

  - `typescript` stays on the 5.x line **in the UI package**. The backend is
    already on 7, and `vue-tsc` declares `typescript >=5.0.0`, so 7 looks
    allowed — but `vue-tsc` 3.3.14 resolves the `tsc` binary through an internal
    path that TypeScript 7 no longer exports, and `yarn build` dies with
    `ERR_PACKAGE_PATH_NOT_EXPORTED`. To be revisited when `vue-tsc` ships
    TypeScript 7 support.
  - `@types/node` stays on the 24 line, for the same reason as in 1.4.1: the
    images and CI run Node 24.

### Under the hood
- A packaging test holds `engines.node` to what every **direct** dependency
  actually allows. The declared range had drifted twice in three months, both
  times caught by someone reading a diff. Neither drift broke anything here —
  CI and both images run one fixed Node — they break for whoever trusts the
  range and installs on a version nobody tested, which is why nothing surfaced
  them. Verified by mutation: put either drift back and the test fails, naming
  the dependencies responsible.
- CI moves to `actions/checkout@v7` and `actions/setup-node@v7`. Both were three
  majors behind, and the reason to move is the runner rather than novelty: v4
  declares `runs.using: node20`, the action runtime GitHub is retiring. Left
  alone, CI would have broken the day it goes, all at once.
- Yarn 4.18.0 -> 4.18.1 in both packages, which must stay in lockstep.
- Dependabot watches the GitHub Actions monthly, so that drift cannot repeat
  unseen. npm is deliberately left out: both `package.json` files are kept at
  the top of their ranges by hand, and the `^` bounds already absorb patch and
  minor releases.
- CONTRIBUTING records why the UI cannot move to TypeScript 7. `vue-tsc`
  advertises `typescript >=5.0.0`, which numerically admits 7; the real bound
  lives one level down in `@volar/typescript` and is explicit: `<7`. Yarn prints
  it at install time, before anything runs.

## 1.4.1 — Dependency refresh

### Changed
- Dependencies brought up to date **within their current major versions**, so
  nothing about how the app behaves changes. Backend: `fastify` 5.12.8,
  `@fastify/cors` 11.4.1, `@fastify/static` 10.1.10, `mqtt` 5.16.1, `winston`
  3.19.0, `yaml` 2.9.1, plus `tsx` and `@types/node` on the dev side.
  UI: `vite` 8.3.6, `vue` 3.5.45, `vue-router` 5.4.0, `vue-i18n` 11.4.18,
  `naive-ui` 2.45.3, `@vitejs/plugin-vue` 6.0.10, `vue-tsc` 3.3.14.

- The test runner moves to **vitest 5**. It no longer bundles Vite, so the
  backend now carries `vite` as a dev dependency even though it bundles
  nothing — without it vitest 5 cannot start at all. Tests only; nothing in the
  shipped image changes.

  It also narrows the supported Node range to `^22.12.0 || ^24.0.0 || >=26.0.0`:
  vitest 5 skips 23 **and** 25, where the previous range quietly allowed 25.
  Only affects building from source.

  One major was deliberately left out: `@types/node` stays on the 24 line
  because the images and CI run Node 24, and typing against Node 26 would let
  code compile against APIs the runtime does not have.

## 1.4.0 — Take a device off a configuration, and see the rules that do nothing

### Added
- The rule editor's device list now controls **membership**, not just
  additions. Devices already on a configuration arrive ticked; unticking one
  takes it off, with what will happen spelled out on the row and counted
  separately in the footer. Removing and adding are not the same operation, and
  one number cannot carry both.

  Offered when the whole configuration is the subject. Editing a single device
  out of a group leaves the others untouched by definition, so unticking them
  there would promise something the save does not do.

- **Rules affecting no device** are surfaced in their own block, with a
  "0 device" badge and a way to delete them. A rule lands there when its targets
  match nothing — a device removed from Zigbee2MQTT, say — or when a
  higher-priority rule wins everywhere.

  Nothing showed these before, and not by oversight: the configurations list is
  built from devices, so a rule nobody carries is structurally absent from it.

### Fixed
- The page now declares the language it is actually rendering. Only switching
  the language by hand ever set it, so a visitor who never touched the toggle
  got a page announcing itself in the wrong language to screen readers and
  translation tools. Nothing showed this on screen, which is why it lasted.
- Editing a bound no longer scrambles the device list underneath it. Members
  used to drop out of "on this configuration" the moment a value changed and
  reappear as if they were leaving it — while still ticked to be kept.
- A device on a configuration is now always listed, even when it advertises no
  capabilities (a Zigbee2MQTT group, or one whose capabilities were never
  published). It could previously be held on the configuration with no way to
  take it off.
- A failed save no longer leaves the dialog holding rules that may already be
  gone, where retrying would fail forever. It closes when part of the work
  landed, and stays open — edits intact — when nothing did.

## 1.3.0 — Put a device on a configuration without leaving the dialog

### Added
- The rule editor now **lists the fleet**, so another device can join a
  configuration from the dialog that defines it. Before, that meant going to
  the Devices page, finding the device, and re-typing the same values — and
  they had to match exactly, or you silently created a second configuration
  instead of joining the first.

  Devices are grouped by what ticking one would actually do: those already on
  the configuration (folded away, nothing to decide), those on a **different**
  configuration of the same type, and those with none. The middle group spells
  out what a device would leave — applying a rule drops it from its previous
  one of the same type, so an addition costs it its old configuration, and that
  should be a decision rather than a discovery afterwards.

  Devices a rule cannot act on are left out: a colour-temperature range means
  nothing to a contact sensor. So are devices already governed by a broader
  rule that outranks what an assignment would create — those are listed with
  the reason but cannot be ticked, because the tick would save without
  changing anything.

### Changed
- The repository now announces itself as **Zigbee Tunes** in the Home Assistant
  store, and the app calls itself an app throughout — including the message you
  see when no MQTT broker is configured. Home Assistant retired "add-on"; the
  wording here had not caught up.

### Fixed
- The backend no longer logs a Fastify deprecation warning on every start. The
  option it complained about was gating log calls that were already no-ops, and
  Fastify 6 removes it outright.
- `engines.node` said 22.5+, which stopped being true: Vite 8 needs 22.12, and
  vitest 4 supports 22 or 24 but **not 23**. It now says `^22.12.0 || >=24.0.0`,
  matching what CI and both Docker images already run. Only affects building
  from source.

### Under the hood
- A devcontainer runs a real Supervisor and a real Home Assistant against a
  working copy, for the questions reading the source cannot settle — ingress,
  bashio, `/data`, how the store reacts to `config.yaml`. CONTRIBUTING says what
  it does and does not cover.
- A test replays the Supervisor's own app-config scan over the repository, so
  the warnings fixed in 1.2.1 cannot come back unnoticed.

## 1.2.1 — Quieter Supervisor logs

### Fixed
- The Supervisor no longer warns about `config.example.yaml` and
  `config.template.yaml` at every startup. It scans a repository added as an
  app store for files that look like an app config, tried to parse those two,
  and logged `Invalid app config!` for each — one is the standalone Docker
  example, the other the entrypoint's template, and neither describes an app.
  They are now `example-config.yaml` and `options.template.yaml`, outside what
  the Supervisor picks up. Harmless noise, but noise on every boot. A
  regression test now replays the Supervisor's own scan over the repository,
  so a stray file cannot bring the warnings back. Reported in #5.

### Changed
- Dependencies were brought up to date, including several major versions.
  Backend: `@fastify/cors` 10 → 11, `@fastify/static` 9 → 10, TypeScript 7
  (the native compiler), vitest 3 → 4. UI: Vite 6 → 8, vue-router 4 → 5,
  `@vitejs/plugin-vue` 5 → 6, vue-tsc 3. Toolchain: Yarn 4.18. No behaviour
  change is intended — the full suite and both builds pass on the new
  versions — but this is a large toolchain move for a patch release, so it is
  worth knowing about if you build the image yourself.

## 1.2.0 — Set a range on a slider, in mireds or in percent

### Added
- Ranges are set with a **slider** bounded by what the targeted devices can
  actually do: dragging shows how much of their capability is being cut
  instead of typing mireds blind. The axis carries its own scale — its ends
  are its bounds — and the span every targeted device can honour is drawn as
  a band on the track. The bounds follow the chosen scope: one device shows
  its own range, a whole group shows the envelope of all of them.
- Each bound can be entered **in mireds or as a percentage** of that range
  (0% = the low end of the axis, 100% = the high end), whichever is easier to
  reason about. Brightness gets the same switch, its percentage relative to
  254 — the native maximum. Percentages resolve to the stored unit
  immediately, so rules keep holding absolute values and a configuration is
  still shared by the devices that use it.
- A device card's rule list can now **edit** as well as remove, opening the
  same dialog with the same scope question — correcting a value no longer
  means switching pages.
- **Creating** a rule from the Devices page uses that same editor, so
  creating and changing a rule look and behave alike.

### Fixed
- A rule that cannot overlap a device's advertised range no longer produces
  an inverted window. Asking for "no cooler than 500 mireds" from a bulb that
  stops at 454 published `min_mireds 500 / max_mireds 454`, which Home
  Assistant shows as a broken colour-temperature slider. Such a device is now
  left with the range it actually advertises. **This affected 1.0.0 and
  1.1.0.**
- The editors refuse to save a range whose min is above its max, and dragging
  a slider handle past the other swaps them instead of producing an empty
  range.
- Devices that share no common colour-temperature range at all are called out
  explicitly, instead of showing a safe zone that doesn't exist.

## 1.1.0 — Edit rules without leaving Customizations

### Added
- Edit a rule in place from the **Customizations** page: the values are
  prefilled and, for `color-temp-range`, the device's native mireds range is
  shown while editing. Previously a change meant going back to Devices,
  re-selecting the device and re-applying.
- Rule tags are coloured by **configuration** (type + values) instead of type,
  so devices normalized identically share a colour and an edited device
  visually leaves its group. `entity-rename` stays neutral — its value is
  unique per device.
- A **Configurations** list above the devices, one line per distinct
  configuration with its colour, values and how many devices use it. Each
  line can be edited for all its devices at once, or removed from all of
  them.
- Editing happens in a dialog, which asks **what to apply the change to**
  before showing the values: that device alone — it becomes a separate
  configuration — or every device using it. The question only appears when
  the configuration is actually shared, and the default never touches other
  devices.

Saving an edit reuses the existing smart-apply path: one atomic refresh.

## 1.0.0 — First public release

Zigbee Tunes normalizes the MQTT Discovery payloads Zigbee2MQTT publishes
before Home Assistant sees them — so a mixed-brand fleet looks consistent
in HA without touching the physical devices.

### Transformers
- `color-temp-range` — clamp `min_mireds` / `max_mireds`
- `brightness-range` — cap `brightness_scale`
- `suggested-area` — auto-assign HA areas on first import
- `entity-rename` — safe display-name override (keeps entity_ids intact)

### Targeting
- Six patterns: `*`, `<ieee>`, `@vendor:`, `@group:`, `@model:`,
  `@friendlyname:` (with `*` prefix match)
- Priority-based resolution — the most specific matching rule wins per type

### Web UI (through HA Ingress)
- Devices grid: multi-select (Shift+Click range), capability filters,
  native color-temp range hints and a "safe intersection" when bulk-editing;
  capability-less devices hidden by default
- Customizations ledger with one-click undo, per rule or per device
- Dashboard: MQTT / Z2M / HA status, uptime, recent activity, and a fleet
  breakdown whose bars jump to a pre-filtered Devices view
- English / French, dark / light / auto, responsive, keyboard-accessible

### Under the hood
- Atomic smart-apply (no duplicate-rule accretion)
- Per-topic discovery cache so a rule change reaches the right entity
  without waiting for a Z2M restart
- Z2M group lifecycle tracking; transformation log pruned daily
- Node.js + TypeScript backend (Fastify, built-in `node:sqlite`), 81 tests

### Packaging
- Home Assistant app (amd64, aarch64) with Ingress
- Standalone Docker image
