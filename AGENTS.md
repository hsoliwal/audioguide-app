# Start here: M3 and MOP in one page (owner, 2026-12-20)
<!-- MOP-SIMPLE-CORE-PREAMBLE-2026-12-20-1 -->
<!-- MOP-ONE-SCOPE-PER-LLM-PASS-2026-12-20-1 -->
<!-- MOP-STUB-LOG-FILL-2026-12-20-1 -->
<!-- MOP-LOCAL-CHROME-LLM-2026-12-20-1 -->
<!-- MOP-EASE-RECORD-2026-12-20-1 -->

Everything else in this file is detail. The work itself is one loop:

1. **Pick one unit:** a file, package, module, project or recipe, at a pinned revision. One LLM
   pass works on one unit and never edits a file outside it.
2. **Pack it:** the unit's bytes and hashes, its parent's public contract, the rules that apply,
   the gates, and earlier evidence for the same input.
3. **Run one pass:** an existing recipe first, the local Chrome model next, a larger model only for
   what is left. A model answer is only a candidate; the gates decide. New code and refactoring: a
   recipe scaffolds stubs that log every call and state WHAT the method does, HOW, WHY, IN, OUT,
   EFFECTS, COST and EXAMPLES; a driver runs them; each body is synthesized from that description
   and its logged examples, one method per pass, and enters the source only through a recipe.
4. **Gate it:** a gate that did not run, for any reason (not configured, skipped, no runner), has
   the result NOT_RUN: never FAIL, never PASS. Other results are PASS or FAIL. Run diff, lint,
   compile, tests, runtime, in that order, never failing fast (Maven `-fae`).
5. **Record it:** if this input and pass were already recorded, reuse that result instead of
   rerunning; otherwise keep the new one. Summarize a log cheapest first: compiler codes first,
   then CAESAR goal classes, regex rules, Luhn ranking, and a model last.
6. **Widen** to the parent unit only when every child passed.

Recipes do two things to the code they read: they atomize it and patternize it. The same hand edit
in more than two units becomes a recipe. A recipe bug is fixed in the recipe, with a JUnit that
fails before the fix and passes after; the fixed recipe then runs on every copy of the bug, and a
second run on its own output changes nothing.
Agents: one session commits; each helper prepares one unit's candidate and never commits. Model
sessions and worker threads come from the measured CPU, RAM, GPU and VRAM, never a fixed number.
Kept easy on purpose: each way M3 was made easy for LLMs is recorded with its reason. Add to it;
never remove without the owner's dated decision. This page stays first and under 40 lines.

Full rules: owner invariants SYNEXIA-MOP-SIMPLE-CORE-1, SYNEXIA-MOP-ONE-SCOPE-PER-LLM-PASS-1,
SYNEXIA-MOP-STUB-LOG-FILL-1 and SYNEXIA-MOP-LOCAL-CHROME-LLM-1, kept with `tools/mop/mop.py` in the
owner's private Synexia workspace. This repository's own rules, licences and history stay in force;
never rebase or force-push the default branch; licensing is the owner's call. Policy record only:
not evidence that any code here has been processed or verified.

## Fix bugs from the log (owner, 2026-12-25)
<!-- MOP-LOG-FIRST-FIX-2026-12-25-1 -->
Bugs are fixed with the same drill-down logging that scaffolds new code. Reproduce the failure
(red) on the pinned revision in a scratch copy. Add test-only debug probes, log lines at the failing
unit's boundaries: entry, exit, each branch, each input and output, each dependency call. Rerun
only the failing case and summarize its log cheapest first. Fix at the first divergence, the first
logged line that breaks the contract: in the owning recipe or unit, entering the source only
through a recipe, with a test that fails before the fix and passes after. Keep the log and its
summary as evidence; remove the debug-only lines before review. A log line never changes behavior.
Unresolved stubs HOLD, never fake success. Full rule: owner invariant SYNEXIA-LDD-1,
sections 11 and 12, kept with the invariants above.

## Priority 0 — M3Scale / Machine-Oriented Programming code-entry invariant (owner-locked 2026-12-06)

Every change that enters this repository follows owner invariant **SYNEXIA-OWNER-LOCK-M3SCALE-MOP-1**, kept in the private Synexia convergence workspace. M3Scale is the scaffolding protocol for Machine-Oriented Programming, and FLLDCIM is how the machine moves through it.

- **Downward:** project → module → package → file → code element. Extract cohesive behavior into private atoms so each upstream method reads as a composition of private and public atoms, and keep its contract unchanged. Cohesion matters more than line count.
- **Across:** independent files may be transformed in parallel. The unit of independence is the **sealed contract**: API/ABI, behavior, exceptions, state, ordering, concurrency, serialization and resources. A change that crosses it is widened to the parent and verified there.
- **Upward:** rebuild dependencies from imports, then resolved symbols, then runtime evidence. Exact, normalized-logic, structural and SimHash fingerprints nominate reuse candidates. They never prove equivalence.
- **Code becomes protocol:** an admitted atom states what it requires, guarantees and can affect, and what evidence makes substitution safe. Unrecognized structure is recorded as typed residue, never guessed.
- **Parallel candidates, serial truth:** workers produce candidates and proofs. Only verified changes advance shared state, through serial admission and merge commits. No model or agent certifies its own output.
- **Verification order:** diff → linter → compile → tests → runtime. Results are recorded literally as PASS, FAIL, HOLD or NOT_RUN.
- **History decides:** inventory history and every PR state before changing an owner, preserve the additive superset, and restore lost code from exact history.

Existing license, provenance, custody and repository-specific rules stay in force. This pointer is a policy record, not evidence that any code has already been transformed or verified.

<!-- BEGIN SYNEXIA-LDD-INVARIANT-1 -->
## Owner invariant — LDD: Log-Driven Scaffolding Development (2026-12-24)

LDD is mandatory for new development, repair, atomization and patternization, in addition to existing M3/MOP, recipe-first, consolidation-first and acceptance rules. It applies to human and agent work. A chat prompt, TODO, issue or accepted FAQ is a work input, not evidence of an implemented contract.

1. **Establish the truth first.** Pin the source revision, prompt/TODO identity, scope, existing tests, contracts, callers/callees and known gaps. Document the business intent, interface, inputs/outputs, exceptions, effects, state/lifetime, cost and examples; mark unknowns, conflicts and assumptions explicitly. No invented behavior or automatic promotion of model output.
2. **Drill down progressively:** repository → project → module → package → file → class → function/method → imports, dependencies and atoms. Record each scope's owner, parent, requirements and source evidence. Resolve imports, symbol bindings, call boundaries and dependencies with the compiler/AST/LST, not text guesses. Scaffold from the top down in an isolated candidate/fixture; each unresolved body remains a conspicuous failing stub, never a fake successful production implementation.
3. **Log at each boundary, down and up.** All new scaffolds and changed method boundaries require structured entry/exit/failure evidence with stable scope/call/parent IDs, source revision, phase and outcome. Use the project's logging/tracing facility, bounded diagnostics and redaction; never log raw secrets, personal data or arbitrary argument/result payloads. Instrumentation must preserve semantics, performance budgets, exceptions, ordering and lifetime; no logging-induced behavior changes. Logs establish observed facts only; missing observations are UNKNOWN, not proof of correctness or absence.
4. **Make each unit self-sufficient within its contract:** document caller/callee obligations, inputs, outputs, pre/postconditions, effects, errors, dependency ownership, concurrency and examples; atomize cohesive internal logic and patternize repeated structures through qualified, reusable recipes. Preserve external signatures, public contract and behavior unless separately approved. Tests for reusable recipes and retained counterexamples are mandatory; no unresolved stubs in delivered production paths.
5. **Drill up and reconcile:** atom/method → class/file → package → module → project → repository (and consuming repositories). Keep linked documentation synchronized in both directions. Verify caller/callee and dependency closure and run diff, lint, compile, regression tests and runtime gates as applicable. Record PASS/FAIL/NOT_RUN independently; do not report an unrun gate as pass. No widening or promotion while a required child gate fails or is unrun; retain all failures and residuals.
6. **CPU-first evidence and refinement:** use the existing MOP/M3 orchestration, build-log signals and CPULLM extractive/hierarchical/Luhn summarizers where available, pinned to input/tool revisions. Keep byte/hash-indexed sources, diagnostics, coverage/residuals and append-only receipts. Summary and LLM results are candidates, never acceptance evidence on their own. Reuse exact-input receipts, refine recipes/tools from verified failures, and require deterministic replay/idempotence where applicable.
7. **Delivery:** keep scoped, additive changes and preserve existing instruction files and contracts. No force-push, rebase or squash of protected append-only development history. Reconcile with the canonical owner before publishing reusable recipes/tools; product repositories receive qualified outputs, not unverified donor code. If shared tools or gates are unavailable, record the limitation and keep work unqualified.

This invariant governs implementation and documentation; it does not supersede stricter safety, privacy, licensing, repository-specific constraints or required approval gates.
**Earlier LDD alias (SYNEXIA-LDD-PROGRESSIVE-SCAFFOLDING-1), retained complementary obligations:**
- Seal the public contract and scope, scaffold top-down (repository → project → module → package → file → class → method; inventory imports and caller/callee edges), and log each down/up review handoff and bounded observed behavior.
- Atomize and patternize only when behavior, effects and public interfaces are preserved.
- Keep raw logs and exact source pins; MOP/M3 and CPULLM summaries are navigation only.
- This applies to repository, nested project and agent guidance without overriding stricter rules.

<!-- SYNEXIA-LDD-DEBUG-CONSOLIDATION-20261225 -->
**Consolidation-first debug and repair (2026-12-25; SYNEXIA-LDD-1).** Applies to every project and module, including bugs, docs, requirements, proposals, tests and process changes. Before new work, reconcile the local source, history, tests, recipes and catalogues; reuse/configure/bridge the qualified owner first. Fork or build only for a documented gap with compatibility and license checks. Scaffold only missing behavior; a reached stub stays unimplemented and blocks the affected callers and ancestor scopes, not unrelated passing scopes. Use the project's existing tracing/test facilities to capture a bounded, redacted, source-pinned observation at the first failing boundary. A log localizes the problem; an independent red/green test verifies the fix. Preserve local gates and contracts, replan if source or relevant dependency edges drift, and remove debug-only instrumentation before admission. Prefer an existing small Maven goal where applicable. Use deterministic M3/MOP CPU extraction/summarization first; use bounded CpuLLM only for typed residue. Deposit only permitted evidence; a policy update does not establish execution or release qualification.

**LDD debugging and regression loop (2026-12-25).** Apply the same FLLDCIM/MOP/M3 traversal to bugs, enhancements, documentation, proposals, SDK glue and the development tools themselves. Begin with a pinned reproducible observation or a typed unresolved requirement. Record the expected outcome, actual outcome and failure fingerprint. Use the existing logger, debugger, test harness or build-log owner to place bounded, redacted diagnostic probes at the project, module, file, method and relevant atom boundaries. Follow actual callers, callees and dependencies and refine the smallest scope that distinguishes the same failure from success. Keep working behavior intact; stubs are only for missing behavior or isolated test doubles, and a reached unfinished stub fails explicitly. Retain the original failure and trace, compare the recipe-emitted candidate against the same stimulus and acceptance oracle, then re-run affected behavior, caller closure and parent gates bottom-up. Use existing MOP/M3 deterministic tools and extractive or hierarchical CPULLM summaries before sending typed residuals to a model. Debug text, assertions and summaries are observations, not independent verification. Preserve append-only receipts and counterexamples, record unobserved paths and unrun gates, and deposit authorized evidence in canonical Synexia, GitHub and Drive. Every nested agent instruction inherits this rule; repository-local stricter rules still apply.

**FAQ-Driven Development (M3-FAQDD).** Carry each work question as a stable, source-bound FAQ requirement with its answer or explicit unknown, observable acceptance and counterexamples, owning scope, dependencies, current test and evidence references. Reconcile the FAQ and documentation with execution facts from the same LDD traversal. Independent acceptance evidence is required at every affected boundary.
Apply the canonical SYNEXIA-MOP-SDK-CORE-INVARIANTS-1 and its bidirectional lattice to seal each scope, reuse the existing Synexia recipe and verify affected callers and dependency closure before promotion.

<!-- END SYNEXIA-LDD-INVARIANT-1 -->

<!-- SYNEXIA-LDD-1:begin -->
## Account-wide engineering invariant — LDD (Log-Driven Scaffolding Development)
Canonical policy: https://github.com/hsoliwal/com.synexia/blob/develop/docs/M3-SCALE/invariants/SYNEXIA-LDD-1.md
Event contract: https://github.com/hsoliwal/com.synexia/blob/develop/docs/M3-SCALE/invariants/SYNEXIA-LDD-EVENT-1.schema.json
Executable orchestrator: `synexia-ldd` in the canonical Synexia Maven reactor.

This invariant applies to every repository, project, agent, source tree, build, test, documentation set, example, diagram and research artifact owned or maintained in this account. Treat chat, prompt, issue, TODO, FAQ and document requests as typed, source-linked intent. Pin the source revision, allowed scope, contract and acceptance gates before changing anything.

Drill down ACCOUNT → REPOSITORY → PROJECT → MODULE → PACKAGE → FILE → CLASS → METHOD → BEHAVIORAL ATOM. Imports are file-level dependency nodes; callers/callees, dependencies, implementations, tests and documentation are cross-cutting graph edges. Apply the same drill-down to documentation and requirements. Inventory existing implementations and seal contracts before scaffolding. Stub only missing behavior; delegate to an authorized reference when appropriate, otherwise fail explicitly as UNIMPLEMENTED. Never replace working behavior with fake-success stubs.

At every drill-down and drill-up boundary, capture bounded, redacted, source-bound JSONL events: run/scope/parent/atom IDs, sequence, event kind, revision and content hashes, contract ID, caller/callee/dependency/doc/test edges, input/output digests, observed effects and exceptions, tool/recipe, gate disposition, evidence refs, coverage and unresolved TODOs. Do not log secrets, credentials, tokens or unredacted personal data. Logs describe exercised observations; they do not prove unobserved behavior. Hashes, summaries and model outputs are candidates, not equivalence proofs.

Use existing M3/MOP/OpenRewrite recipes, FLLDCIM/BLLSE, CPULLM CPU/local tools, M3 text/Unix pipeline, regex/AST/compiler attribution, indexes and Luhn/Sumy summarizers first. Send only the smallest typed residue to a model. Atomize and patternize one source-bound scope per pass, preserve API/ABI and observable behavior, keep one writer, and improve reusable owning recipes. Drill back up atom → file → package → module → project → repository; reopen reverse caller/callee/dependency/test/document closure.

Only current, executed, source-bound diff/lint/compile/test/contract/integration/runtime/fixed-point evidence can PASS. FAIL, HOLD, NOT_RUN and NOT_COVERED remain distinct. Diagnostic instrumentation is candidate/test-only and must not ship in product postimages without separate approval and verification. Emit a checkpoint and next bounded TODO after each pass. This rule is additive: stricter local contracts, license/provenance, security, branch protection and workspace lease rules remain controlling. Policy installation is not implementation or execution proof.
<!-- SYNEXIA-LDD-1:end -->

<!-- M3-DCD-LDD-1:2026-12-26 -->
## M3-DCD-LDD-1 (all modules and work)
Donor consolidation first: discover and compare pinned local/FOSS contracts, source/license/test oracle; reuse > compose > bridge > adapt > fork > implement typed residue. Use M3/MOP + FAQDD + SYNEXIA-LDD, CPU-first parsers/AST/dedup/summarizers and bounded untrusted CpuLLM only for unresolved typed gaps. Drill project > module > package > class > method > caller/callee/imports; typed WHAT/HOW/WHY/IN/OUT/EFFECTS/COST/EXAMPLES stubs, safe structured correlation/span/contract-hash/redacted-input/branch/outcome/elapsed debug logs, first divergence in good/bad traces. Independent bottom-up diff/lint/compile/tests/runtime/licenses/privacy gates; NOT_RUN != PASS, logs != proof. Preserve stricter local rules and upstream contracts. Maven-first and OpenAPI-first for established HTTP; refine processors, deposit permitted source/tests/redacted evidence to GitHub+Drive, no archives. Policy presence is not execution evidence.
<!-- /M3-DCD-LDD-1:2026-12-26 -->

# AGENTS.md

## Project Overview

SmartCompanion Audioguide App — a free, open-source PWA for interactive audioguide experiences in museums and cultural institutions. It runs in any modern mobile browser without installation and is fully offline-capable.

This repo is the **shell/wrapper application**. The bulk of functionality lives in workspace packages (`@smartcompanion/ui`, `@smartcompanion/services`, `@smartcompanion/data`, `@smartcompanion/native-audio-player`).

## Tech Stack

- **Stencil.js** v4 — Web Components framework (JSX with `h` factory, Preact-style)
- **Ionic Framework** v9 — UI components and routing (`ion-router` rendering into `ion-router-outlet`)
- **TypeScript** — Target ES2022, strict unused locals/params enabled
- **SCSS/SASS** — Styling with CSS custom properties
- **Workbox** v7 — Service worker and offline caching (conditional)
- **Capacitor** v9 — `@capacitor/core` and `@capacitor/share`; also a peer of `@smartcompanion/native-audio-player`
- **engraft** — applies a customization (values file) to the repo
- **WebdriverIO** v10 with Mocha — e2e tests in Chrome
- **changesets** — versioning and changelog
- **npm** — Package manager

## Common Commands

```bash
npm start              # Dev server with hot reload at http://localhost:3333
npm run build          # Production build → www/
npm run build:offline  # Production build with the service worker (OFFLINE_SUPPORT=true)
npm test               # Build, then run the e2e specs once
npm run test:dev       # Run the specs against a running `npm start`, no build
npm run test:offline   # Offline build, then the offline specs
npm run test:fonts     # Font variant build, then the font specs
npm run test:map       # Leon variant build, then the map specs
npm run lint           # ESLint over src and test
npm run format         # Prettier --write over src and test (format:check to only check)
npx changeset          # Add a changeset for a user-visible change
```

Before a pull request: `npm run lint && npm run format:check && npm test && npm run test:offline && npm run test:fonts && npm run test:map`

## Project Structure

```
src/
├── components/app-root/    # Single Stencil component (app shell)
│   ├── app-root.tsx        # Main component: routing, menu, navigation
│   └── app-root.css
├── global/
│   ├── app.ts              # Global initialization — applies dark mode via prefers-color-scheme
│   ├── app.scss            # Global styles & CSS custom property (color) variables (light + dark)
│   ├── _color-helpers.scss # Derives the rest of the palette from primary and background colors
│   └── _fonts.scss         # @font-face rules or a font @import (replaced by engraft font_stylesheet)
├── services/
│   └── index.ts            # ServiceFacade initialization & export
├── assets/
│   ├── logo.png            # Menu logo (light) — everything under assets/ is published
│   └── logo-dark.png       # Menu logo (dark)
├── icon.png                # Source image the whole PWA icon set is generated from
├── index.ts                # Entry point — imports Ionic & @smartcompanion/ui
├── index.html              # HTML shell
├── sw.js                   # Service worker (Workbox)
└── manifest.json           # PWA manifest
scripts/
├── generate-icons.mjs      # Derives the icon set into .pwa-assets/ (gitignored, prebuild hook)
├── build-variant.mjs       # Builds a customization into .variants/<name>/ (gitignored) for tests
└── changelog-section.mjs   # Prints one version's CHANGELOG.md section as release notes
customization/leon/         # The Leon example: engraft values, logo, icon, fonts and local data with a map
test/
├── specs/                  # e2e specs; offline/, fonts/ and map/ run only in their own mode
├── pageobjects/            # Page objects the specs drive
└── fixtures/fonts/         # engraft values for the font variant
engraft.template.yml        # Every customization variable and what it rewrites
stencil.config.ts           # Build config & runtime environment variables
wdio.conf.ts                # WebdriverIO config; TEST_OFFLINE / TEST_FONTS / TEST_MAP select the mode
.changeset/                 # Pending changesets
www/                        # Build output (gitignored)
```

## Architecture

### Component Architecture
- **Single Stencil component** (`app-root`) defined in this repo; all other UI components come from `@smartcompanion/ui`
- Stencil decorators: `@Component`, `@State` (no `@Prop` on app-root)
- Lifecycle: `componentDidLoad()` for initialization; `render()` returns JSX

### Routing
- Ionic Router with hash-based routes
- Routes: `/` (loading), `/language`, `/selection`, `/stations/:stationId`, `/map`, `/pin`, `/error`
- The map menu item shows only when the data has a `map` (data format v1.2); `requireMap` asks `getMapService().getMap()` on every route change
- Route guards via `serviceFacade.canLoadRoute()` in `beforeEnter`
- Route change listener on `/stations/default` to update reactive state

### Service Pattern
- **ServiceFacade** — single facade coordinates all services
- Imported from `src/services/index.ts` as `serviceFacade`
- Key methods: `__()` (i18n), `getRoutingService()`, `getMenuService()`, `canLoadRoute()`, `registerCollectibleAudioPlayerService()`, `registerOfflineLoadService()`, `registerOnlineLoadService()`
- Domain services, routing and menu are available directly from the facade — there is no registration step. `registerDefaultServices()` was removed in library 0.10.0; registering an audio player and a load service is still required.

### State Management
- Stencil `@State()` for reactive component state
- Translation strings held as `@State` properties, updated on route changes

### Data Loading
- **Online mode**: `registerOnlineLoadService()` — fetches from `Env.DATA_URL`
- **Offline mode**: `registerOfflineLoadService()` — fetch with service worker caching
- Toggle via the `OFFLINE_SUPPORT=true` environment variable at build time (`npm run build:offline`), which sets `Env.OFFLINE_SUPPORT` to `"enabled"`
- The map's PMTiles archive is read with range requests. The offline download caches it whole, and the `RangeRequestsPlugin` on the `assets-cache` route in `src/sw.js` answers each range from it. Without the plugin the library falls back to reading the whole file, which is slow for a large map
- The map's web worker (`maplibre-gl-worker.mjs`, a component asset of `sc-page-map`) and the `map` icon are listed in the precache globs of `stencil.config.ts`; the worker's `.mjs` matches no other glob

### Dark Mode
- Uses Ionic's class-based dark palette (`@ionic/core/css/palettes/dark.class.css`)
- `src/global/app.ts` listens to `prefers-color-scheme: dark` and toggles `.ion-palette-dark` on `<html>`
- Color tokens defined twice in `src/global/app.scss`: light values on `:root`, dark overrides on `:root.ion-palette-dark`
- Menu logo: two `<img>` elements (`#main-menu-image-light`, `#main-menu-image-dark`); CSS toggles visibility — do not use `content: url(...)` on `<img>` (unreliable cross-browser)
- Embedders can force a palette via the `UPDATE_DARK_MODE` postMessage and swap logos via `UPDATE_MENU_IMAGE` with `{ light?, dark? }`

### Tests

- `npm test` — the e2e specs against the default build and the sample data, mocked where a spec needs other data
- `npm run test:offline` — the offline build
- `npm run test:fonts` — a variant built from `test/fixtures/fonts`
- `npm run test:map` — a variant built from `customization/leon`, whose data has a vector map: drawn online and offline, the archive read in ranges from the service worker's cache
- Each mode has its own static server port: 4567 default, 4568 offline, 4569 fonts, 4570 map
- CI (`.github/workflows/ci.yml`) and the release workflow run all four modes
- Variants are built into `.variants/<name>/` by `scripts/build-variant.mjs`, with offline support
- A headless Chrome draws WebGL only in software, so `wdio.conf.ts` passes `--enable-unsafe-swiftshader`; without it the map page has no canvas

## Configuration & Customization

Runtime configuration lives in the constants at the top of **`stencil.config.ts`** (rebuild required to apply changes):

| Constant | Default | Description |
|---|---|---|
| `TITLE` | `"Animals"` | App title (`Env.TITLE`) |
| `DATA_URL` | Animals sample data on GitHub Pages | Absolute URL of the data, or a repo-relative path to a `data.json` that is bundled into the build as `data/` |
| `OFFLINE_SUPPORT` | `false` | `true` when built with `OFFLINE_SUPPORT=true`; generates the service worker (`Env.OFFLINE_SUPPORT`) |
| `MESSAGING_SUPPORT` | `true` | Listens for embedder `postMessage`s (`Env.MESSAGING_SUPPORT`) |
| `FONT_DIR` | `""` | Repo-relative folder copied into the build as `assets/fonts/` |

**Customization goes through engraft.** `engraft.template.yml` declares every variable and what it rewrites (`stencil.config.ts`, `src/index.html`, `src/manifest.json`, `src/global/app.scss`, logos, `_fonts.scss`, the icon script); a values file fills them in:

```bash
npx engraft apply --template engraft.template.yml --values customization/leon/engraft.variables.yml
```

engraft rewrites `src/index.html` through an HTML parser, so markup added there must survive an engraft pass. The release builds and deploys two variants, the default *animals* app and *leon*; a change has to work for both.

**Customization points:**
1. **Colors**: SCSS variables in `src/global/app.scss` (CSS custom properties with `--sc-` prefix); each color has a light and a `*-dark` counterpart, most derived when unset
2. **Title**: `index.html`, `manifest.json`, and `stencil.config.ts`
3. **Data URL**: `stencil.config.ts` → `DATA_URL`
4. **Offline**: `offline_support` in engraft, or `OFFLINE_SUPPORT=true` at build time
5. **Icons**: Replace `src/icon.png` — the whole set (manifest icons, a separately padded maskable icon, the Apple touch icon, `favicon.ico`) is generated from it by the `prebuild` hook and is never committed
6. **Logo**: Replace `src/assets/logo.png` (light) and `src/assets/logo-dark.png` (dark)
7. **Font**: `font_stylesheet` replaces `src/global/_fonts.scss` (`@font-face` rules or a font `@import`), `font_dir` is copied into the build as `assets/fonts/`, and `font_family` sets `--ion-font-family` via `$font-family` in `app.scss`

## Code Conventions

- **Component tags**: kebab-case (`app-root`, `sc-page-*`)
- **Classes**: PascalCase
- **Functions/variables**: camelCase
- **CSS variables**: `--sc-` prefix, kebab-case
- **Imports**: Async/await throughout; no callbacks
- **JSX**: Stencil's `h` factory (not React's `createElement`)
- **Formatting**: Prettier with 180-char print width, single quotes, 2-space indent, LF line endings
- Navigation: always call `serviceFacade.getMenuService().close()` before navigating
- Hash navigation: check current hash before navigating to prevent duplicate routes

## SmartCompanion Dependencies

npm packages from other repos — change them there, not in `node_modules`:
- `@smartcompanion/ui`, `@smartcompanion/services`, `@smartcompanion/data` — UI components, core services (routing, menu, i18n, data loading, map) and data types, from the [smartcompanion-library](https://github.com/smartcompanion-app/smartcompanion-library) monorepo; released in lockstep with one version, so raise all three together
- `@smartcompanion/native-audio-player` — audio playback, a Capacitor plugin from [native-audio-player](https://github.com/smartcompanion-app/native-audio-player)
- `@smartcompanion/engraft` — the customization tool (dev dependency), from [engraft](https://github.com/smartcompanion-app/engraft)

Held back on purpose: TypeScript 7 (typescript-eslint accepts only `<6.1.0`), Stencil majors (see `.github/dependabot.yml`), and `puppeteer-core` stays on the major WebdriverIO uses.

## Documentation

- The user documentation at https://docs.smartcompanion.app is a Docusaurus site in the [smartcompanion-library](https://github.com/smartcompanion-app/smartcompanion-library) repo, under `packages/docs/docs/` — not in this repo, and not in the `smartcompanion-docs` repo
- It documents this app as well: the data format, features, customization, deployment, and in `reference/scripts.md` this repo's npm scripts and test modes
- A change here to behaviour, scripts, configuration or customization needs a matching docs change in a pull request on smartcompanion-library

## Build Output

- Output: `www/` (gitignored)
- Generates ES module bundles (no ES5 build)
- Service worker generated conditionally based on `OFFLINE_SUPPORT`
- Static assets only — no backend required
- Deployable to GitHub Pages, Netlify, or any static host

## Releasing

- Versions are CalVer (`YYYY.MINOR.MICRO`), managed with changesets; the package is private and not published to npm
- A user-visible change needs a changeset (`npx changeset`) committed in `.changeset/`; CI, docs and tooling changes do not
- The first release of a new year needs a `major` changeset; the release workflow refuses a tag whose year is not the current one
- Merging to `main` opens or updates a `chore: release` pull request; merging that tags the release, and `release.yml` runs all test modes, builds the animals and leon variants and deploys them to GitHub Pages
- Details: `CONTRIBUTING.md`
