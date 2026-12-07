# Agent notes for `dsh-tinyfish`

## Project identity

- Local source: `~/dev/dsh-tinyfish` · npm package: **`dsh-tinyfish`** (unscoped) · GitHub: `viztor/dsh-tinyfish` · `scripts/check.ts` enforces both (a bundle resolves by bare name, so a rename is a runtime break, not a label).
- **Registering a provider is not selecting it.** This plugin only _offers_ `tinyfish`; `dsh-web`'s `searchProvider` / `fetchProvider` decide. Reverting is two words in the profile — change them back to `deepseek-official` / `http` and the plugin stays mounted and idle. Do not "fix" selection by editing the plugin.

## Stack

| concern | tool | why this one |
| --- | --- | --- |
| toolchain | **Vite+** (`vp`) | one entry point over Vite, Rolldown, Vitest, tsdown, Oxlint and Oxfmt |
| language | TypeScript 7, `strict` + `noUncheckedIndexedAccess` | the seam's types are the contract; JS gave them up |
| build | `vp pack` (tsdown) → `lib/` | a **library** build, not an app build; the harness resolves `main` |
| tests | `vp test` (Vitest 5) | the same suite, with watch and V8 coverage built in |
| lint | `vp lint` — Oxlint, **type-aware**, Ultracite | the `typescript/*` gates are real defect classes |
| format | `vp fmt` — Oxfmt | same preset family as the linter, same tiered rules |

Lint and format both follow the three tiers in `~/.grok/rules/lint-format-oxc-ultracite.md`. The `lint` block in **`vite.config.ts`** keeps **gates at `error`**, accepted debt at `warn`, and style at `off` — no gate has been demoted to greenwash a build. Every `warn` is a candidate to promote, not a permanent exemption.

**The rules live in `vite.config.ts`, not in `oxlint.config.ts`.** Vite+ disables nested Oxlint and Oxfmt configs, and its own guide says so: _"Put lint configuration directly in the `lint` block in the root `vite.config.ts`… We do not recommend using `oxlint.config.ts` or `.oxlintrc.json` with Vite+."_

This mattered. Standalone `oxlint.config.ts` and `oxfmt.config.ts` sat beside the Vite+ config for the whole migration and were **inert** — `vp lint --print-config` reported Oxlint's defaults (111 rules, `options: null`, `typescript/no-floating-promises` at `warn`) instead of the tiers, and `vp fmt` ran on defaults too. Lint was green because it was running nothing, which is indistinguishable from passing. Moving both blocks into `vite.config.ts` took the effective config to 536 rules with `typeAware` and `typeCheck` on, surfaced **12 real gate errors** the defaults had never checked, and reformatted 16 files the preset had never seen.

`vp lint --print-config` is how to check this is still true. If the rule count collapses to ~111 and `options` is `null`, the config has gone inert again.

### The `.ts` import extension is deliberate

Source imports carry the real `.ts` extension and `tsconfig` sets `allowImportingTsExtensions` + `rewriteRelativeImportExtensions`. That combination is what lets the tests import `src/` directly and run under Node's type stripping — **the tests exercise the source, with no build in the loop.** Importing `lib/` instead would test a build the gate has to remember to produce first.

The tests still import `src/` directly rather than `lib/`, so the build is out of the edit-test loop. `vp pack` is a bundler, which adds a property worth knowing: a source change that is **not reachable from the entry** is tree-shaken out and therefore does not make `lib/` stale. That is correct — such a change genuinely does not alter the artifact DSH loads — but it means the freshness check is a timestamp comparison rather than a rebuild, and it is proved against a change that reaches the bundle, not a comment.

## What this is

TinyFish backs the harness's native `web_search` and `web_fetch`. Both endpoints are **$0**, which is the point: the default web path on this host costs nothing.

| channel | search | fetch | auth | credential store |
| --- | --- | --- | --- | --- |
| `direct` (default) | `GET api.search.tinyfish.ai` | `POST api.fetch.tinyfish.ai` | `X-API-Key` | `~/.tinyfish/config.json` |
| `monid` | `POST api.monid.ai/v1/run` | same | `Authorization: Bearer` | `~/.config/monid/credentials.yaml` |

**The two channels return the same payload.** Monid is a thin envelope whose `output` is TinyFish's response verbatim, and it forwards parameter names unchanged. That is why one transport serves both and nothing above it branches — a test asserts the top hit matches across channels. If that stops being true, `test/integration/live.test.ts` fails first.

## What the harness taught us

The reference implementation for this seam is the shipped `@deepseek-ai/dsh-web-search-deepseek`. It is worth reading before changing anything here, and four of its decisions were initially wrong on this side:

| adopted | why |
| --- | --- |
| `WebError`, not a private error class | a package that invents its own codes is invisible to `dsh-tool-web`, which puts the code in structured error metadata |
| `@deepseek-ai/schemastery`, not the public one | the public 3.18.x line has no `.role()`/`.volatile()`/`.get()`; the fork is what makes the settings row a real section |
| `role("credential-ref")` + the credentials service | a key is then rotatable from Settings, not only from a patch file |
| `redirect: "error"` on every request | a provider configured for one endpoint should not silently follow it elsewhere |

Two conventions from the same package that are now house style here: exports carry `"./src/*"`, and JSDoc uses `@param x -` with a hyphen.

**On Effect: not used, and not installed.** The `effect` package is absent from the harness — 0 of 289 `@deepseek-ai` packages declare it — and from this package. Cordis's own `Effect` type is unrelated: it is the disposer contract, and the registry already applies it to these registrations on our behalf.

## Releasing

Publishing is a tag, not a local command. The publish job only runs on a `v*` tag, and it re-checks that the tag matches `package.json` first — a tag and a manifest that disagree means a consumer cannot tell which version they installed.

```sh
pnpm install            # prepare runs vp pack, so lib/ exists for the harness
pnpm run build          # vp pack -> lib/ (index.mjs + index.d.mts + client.js)
pnpm run check          # vp check: format + lint + types in one pass
pnpm test               # vp test — hermetic, no network, no credential
pnpm run test:live      # real TinyFish + Monid, $0, needs credentials
pnpm run lint           # vp lint  — Oxlint, type-aware
pnpm run format         # vp fmt --check
pnpm run ci             # typecheck + check + test + the package checks below
pnpm run release:gate   # build, then ci
```

### Getting the publish to authenticate

A plain `npm publish` from a web-login session stops at **EOTP** — a one-time-password prompt, with the URL only ever printed to stdout. That is why publishing is done from CI instead. Two routes, both already supported by the workflow:

| route | setup | note |
| --- | --- | --- |
| **Automation token** | npmjs.com → Access Tokens → Generate → type **Automation**, then `gh secret set NPM_TOKEN` | one command, works immediately. An automation token does not trigger EOTP — that prompt is specific to web-login sessions |
| **Trusted publishing** | npmjs.com → package → Trusted Publisher → GitHub Actions → allow this workflow and the `npm publish` action | no secret at all; npm detects the OIDC environment and uses it in preference to a token |

Trusted publishing is the better end state — nothing to store, nothing to rotate, nothing to leak. The token route is the one that works today without any npmjs.com configuration. The workflow supports both, because the CLI prefers OIDC and only falls back to `NODE_AUTH_TOKEN` when it is set.

### Version discipline

`version` in `package.json` is the source of truth; the tag is derived from it. Follow semver for this package:

- **patch** — a fix with no contract change
- **minor** — a new config key, provider behaviour, or harness surface
- **major** — a change to what a config row means, or to the error codes the seam routes on

Every version bump goes with the gate passing, because the harness-surface check inside `scripts/check.ts` is what will tell you a harness upgrade landed underneath the code.

## Runtime compatibility

The loader reads `engines.dsh` when the manifest declares one — that range then decides alone and `peerDependencies` are ignored — and falls back to every `@deepseek-ai/dsh` / `@deepseek-ai/dsh-*` peer when it does not. Both are matched with `semver.satisfies(runtime, range, { includePrerelease: true })`, so prereleases participate. npm reads the same peers with the stricter default semantics when someone installs, so a peer must be a **range npm can parse** — `^0.2.0-rc.1`, never an exact version and never a workspace protocol — and must carry a clause with a prerelease on every patch line it means to admit. Both wrong answers have shipped here: an exact pin orphaned the plugin the moment DSH shipped 0.2.0, and `workspace:^` satisfies the loader while making `npm install` answer EUNSUPPORTEDPROTOCOL. The mechanics are in [`docs/dsh-contracts.md`](docs/dsh-contracts.md#runtime-compatibility).

That choice gives up _automatic_ detection of a genuine break, so detection is bought back explicitly by `scripts/check.ts`: the harness-surface check asserts every surface `src/` uses still exists, the peer-range check rejects both wrong shapes, and the install check packs the tarball and loads it under plain npm. Each is proved by planting the regression it guards.

There is a fourth, because the surface check reads **those devDependencies' types** and a devDep one release behind makes it assert last release's surfaces — and pass. It happened: `dsh-web`, `dsh-credentials` and `dsh-launch-environment` sat at `0.2.0-rc.1` while the host resolved `0.2.0-rc.2`, and every gate stayed green. The check now requires all five `@deepseek-ai/dsh-*` devDependencies to carry one identical **exact** pin, and asserts the version each surface actually resolved to, so neither a partial bump, a stray caret, nor a `NODE_PATH` fallback to the running installation can make the check quietly answer a stale question.

When DSH moves: `pnpm add -D` the new `@deepseek-ai/dsh-*` versions **all together** — the same-version check names whichever one you left behind — move `@deepseek-ai/cordis` to the version that release's `dsh` depends on (the harness packages peer on it, so a stale devDep would install a second cordis), run `release:gate`, and read what the surface check says. The range is `^0.2.0-rc.1 || >=0.2.1-0 <0.3.0 || >=0.2.2-0 <0.3.0 || >=0.2.3-0 <0.2.4-0`, and the same string is `engines.dsh` and `dsh.compatibility.dsh`: it targets BOTH channels of every supported line — the latest `rc` and the latest `alpha` alike, because a host may be running either — with one clause per patch line, because npm's default prerelease rule is what a consumer install follows and each clause is what lets that line's prereleases through. If it passes, nothing in `src/` needs to change. The supported version is therefore whatever that pin names — currently **`0.2.3-alpha.4`**, the DSH build on the registry's `alpha` tag, while `latest` and `next` point at `0.2.2-rc.5` — and the range is what admits later ones without a release here. Both published channels are verified: pinning all five to `0.2.2-rc.5` (rc channel) and then to `0.2.3-alpha.4` (alpha channel) and running the gate passes on each, and the map records both as `compatible`. The host this repository is developed on runs `0.2.3-alpha.4`. `0.2.0-rc.1` is admitted _and_ verified the same way. The prerelease rule is the part worth remembering: npm's default semantics let a prerelease through **only** when the range carries a prerelease on the same major.minor.patch — DSH's own check passes `includePrerelease`, so the loader is the more permissive reader and the range is shaped for npm, the stricter one. `^0.2.0-rc.1` carries `rc.1` on 0.2.0, so it admitted 0.2.0's prereleases and the stable `0.2.1` but silently excluded 0.2.1's alphas — a range that looks forward-looking and quietly refuses the build a developer is actually running. `>=0.2.1-0` is the clause that fixes it for 0.2.1, `>=0.2.2-0` does the same for 0.2.2, and `>=0.2.3-0` admits 0.2.3's alphas and rcs while stopping before 0.2.4. `0.2.1-alpha.2` is verified (gate green, live 6/6 against both real APIs); `0.2.1-alpha.1` and `0.2.3-alpha.3` are `unknown`, admitted but never exercised; `0.1.7-rc.2` stays `incompatible` for sitting below the floor. Check a widening with `semver.satisfies` against the version you care about rather than reasoning about the rule — the rule is subtler than it looks, and it differs between the two readers.

## The settings UI, and why there isn't one yet

**A plugin's `Config` does not render anywhere by itself.** The Plugins page is a shell that renders tabs contributed by feature-owned client bundles; it never reads a schema. A package with no client bundle has no form, however well its schema is declared — and the harness degrades quietly rather than reporting it. This package ships both halves, so the row is editable in the GUI; the two `vp pack` targets produce `lib/index.mjs` (the provider) and `lib/client.cjs`, which `scripts/name-client-bundle.ts` renames to `lib/client.js` (the page), and the manifest declares `dsh.bundle` and `dsh.client` side by side.

The rule that produced a false instruction in the README: **do not name a UI path unless a client bundle exists to render it.** Two user-facing places had it, and both were corrected before the page shipped.

The page is `src/settings-page.tsx`, and its source of truth is the contract doc, not the shipped copy — every signature was read out of `dsh-client-ui-primitives`. `test/client-bundle.test.ts` executes the built file under a `node:vm` stub of the loader, which is what catches a wrong wrapper or a wrong service name. One limit is left, and it is recorded where it is _written_ rather than in that test: the primitives ship a text and a number spec but no boolean one, so the switches use a hand-written `SettingsFieldSpec` (`docs/dsh-contracts.md`, and `settingsBooleanField`'s own doc comment). The credential control does **not** report the reference: it asks the credentials service asynchronously via `credentials.describe` whether a key is actually saved, so a key pasted into Settings reads as configured.

## Safety

- **Never read, log, echo, or commit a credential.** The package holds no secret of its own by design: each channel reads the store its CLI already writes. `scripts/check.ts` scans the tree for key-shaped strings and self-tests its own patterns, so a scanner that silently stopped working cannot pass.
- **`apiKey` belongs in the environment, never in a patch file.** The plugin's config accepts one for a test or a staging host, but a `cordis.patch.yml` is read on every boot.
- **Retries spend money only on the metered surfaces.** Search and fetch are $0, so a blind retry is safe here and would not be on `agent` ($0.016/step) or `browser` ($0.002/min). Do not add an `agent_config` without checking entitlement — `max_steps` is beta-gated and answers 403.
- **A `BLOCKED` run is terminal.** It means a workspace control stopped it (budget or run cap). Surface the reason and the top-up link; never retry it.
- Do not tidy unrelated infrastructure from this repo. It ships one thing.

## TDD

- `pnpm test` is hermetic and free: no network, no credential, well under a second. The count is deliberately not written down here — it drifts, and `pnpm test` reports it. `fetch` is stubbed per test through `test/helpers.ts`; add a case there rather than reaching the real API.
- `pnpm run test:live` talks to both real APIs and is a **separate Vitest config** (`vite.live.config.ts`), not a flag on the default run. An inline `projects` entry looked like the tidier answer and was not: it inherited the parent's `include` and re-ran the whole suite under a second name. It costs $0, so run it before a release.
- **It runs in both workflows and blocks neither.** Both steps are `continue-on-error`, deliberately in both places. A red here is at least as often TinyFish or Monid being unavailable or rate-limiting as it is this package being wrong, and a release that cannot be cut because someone else's API had a bad afternoon gets its gate worked around — which is strictly worse than never having had one. The information is not lost: the step reports on every run, and cutting a release while it was red becomes a decision somebody makes on purpose rather than one the pipeline made for them.
  - It was briefly blocking in `release.yml`, on the reasoning that shipping a provider that cannot reach the API it wraps is the worst outcome. The reasoning was right about the failure and wrong about who should pay for it.
  - Advisory about the pipeline, **strict** about the assertions: a live failure is never converted into a skip inside the suite. That would hide precisely the defect class this suite exists for — the `null`-field bug that made `web_fetch` throw `WEB_PROVIDER_ERROR` on ordinary pages arrived as a _failed request_, and a suite that skipped on failed requests would have reported it green.
  - Set both repository secrets to switch it on: `TINYFISH_API_KEY` and `MONID_API_KEY`. Without them the flag resolves to `0`, the suite skips, and the step still reports. Deliberately not an `if:` on the secrets: a step that silently skips when its credentials are missing is a check that looks green while proving nothing, which is the same defect class as the four gate checks that used to pass vacuously.
  - Neither workflow calls `pnpm run test:live`, and both invoke the runner directly. The script hard-codes `DSH_TINYFISH_LIVE=1` for a human at a terminal, which would override the flag CI resolved; `scripts/check.ts` compares the two so the command cannot drift.
  - Keep it in the loop. It has twice found what the hermetic suite structurally cannot: a redirect-wrapper URL reaching the model as a citeable source, and a "fix" that emptied a whole channel while every stub test stayed green. Both were invisible to 186 passing tests, because a stub cannot know what upstream actually sends.
- Unit tests pin behaviour a stub cannot prove: retry boundaries, `BLOCKED` being terminal, blank-credential fallthrough, `publishedAt` coercion.
- Prefer a failing test that names the defect over editing an assertion to match new behaviour. The suite has already caught `requireKey` swallowing the credential, `active_key` never being honoured, and unzoned dates parsing as local midnight.
- The tests are TypeScript and sit in the **same `tsconfig.json` program** as `src/` — `test/` and `scripts/` in one `include`, no second config with its own options. This is not about the type errors it catches. Oxlint's type-aware mode discovers the tsconfig _per file_ and does not apply it to a file the config does not `include`, so a config covering only `src/` had `tsc` and `vp lint` reading the same test sources and answering differently: `.toSorted()` fine in one and `TS2550` in the other, `array[i]` possibly undefined in one and not the other. Two checkers that disagree cannot say which of them is right, and `include` is what makes them one program. Assertions stayed on `node:assert` through the Vitest migration on purpose: changing the runner and the assertion library in one commit means a red suite could be either, and neither would be knowable.

## Invariants worth defending

Load-bearing and cheap to break. Each has a test.

1. **The seam owns truncation and error codes.** Providers return `truncated: false` and never pre-truncate to `maxResults`.
2. **A per-URL fetch failure is a result, not a throw.** A 404 is resource state the model needs; only a genuine transport failure is a `TinyfishError`.
3. **Fetch returns `kind: "text"`.** TinyFish already extracts Markdown, so `dsh-tool-web` passes it through. Returning `html` would reintroduce a turndown conversion for nothing.
4. **Credential stores are re-read per call, never cached at module load.** Caching pins a rotated key inside a long-lived host process.
5. **Blank means unconfigured.** A whitespace `apiKey` must fall through to the environment, not travel as a credential-shaped nothing.
6. **`erasableSyntaxOnly` stays on.** It is what keeps the source runnable under Node's type stripping, which is what removes the build from the test loop. A parameter property or an enum in `src/` breaks the tests immediately — that is the guard, not an accident.

## Commands

```sh
pnpm install            # prepare runs vp pack, so lib/ exists for the harness
pnpm run build          # vp pack -> lib/ (index.mjs + index.d.mts + client.js)
pnpm run check          # vp check: format + lint + types in one pass
pnpm test               # vp test — hermetic, no network, no credential
pnpm run test:live      # real TinyFish + Monid, $0, needs credentials
pnpm run lint           # vp lint  — Oxlint, type-aware
pnpm run format         # vp fmt --check
pnpm run ci             # typecheck + vp check + vp test --coverage + the package checks
```

Run `release:gate` before every commit that touches `src/`, `cordis.patch.yml`, or `package.json`. `ci` is what CI runs and what a pre-push hook should run.

Write commit messages with a heredoc — `git commit -F - <<'EOF' … EOF` — not through a scratch file in the tree. A temp file has to be excluded from `git add` and deleted afterwards, and safety that depends on remembering two steps is not safety; this repository ships one package and a stray file in it is exactly the kind of thing the Safety section rules out. The quoted delimiter keeps `"quotes"`, `` `backticks` `` and `$variables` intact.

The subject line is a **Conventional Commit** — `feat:`, `fix:`, `docs:`, `chore:`, `refactor:`, `test:`, `ci:`, `perf:` — because `release-please` parses it to decide the next version and to write the changelog. A prose subject contributes nothing to either, so the release it would have described is simply never made. `BREAKING CHANGE:` in the footer, or a `!` after the type, is a major.

The body explains what was true before, what is true now, and why the obvious alternative was rejected. The "why" is the part that is unrecoverable from the diff later.

## Credentials

Resolution order, first match wins:

1. a literal `apiKey` in the settings row
2. the harness **credentials service**, by the channel's own reference: `apiKeyEnv` for `direct`, `monidKeyEnv` for `monid`
3. the harness **launch environment** — the snapshot frozen at boot, which is what keeps a value stable across a `chdir` or a workspace switch
4. `MONID_API_KEY` / `MONID_MCP_TOKEN` / `TINYFISH_API_KEY` from the live env
5. the CLI stores — `~/.config/monid/credentials.yaml`, `~/.tinyfish/config.json`

The reference is chosen **by the channel that is about to use it**, inside `resolveApiKeyAsync`, which is the only function that takes both. A single shared reference sends a TinyFish key to Monid as its bearer token, and that fails upstream as a 401 — indistinguishable from "your Monid key is wrong". Two rules follow, and both have a test that fails without them:

- `tinyfishSearch` / `tinyfishFetch` resolve through **`resolveApiKeyAsync`**, never the synchronous `resolveApiKey`. The sync form cannot reach the credentials service, so calling it here means the ref, the service, and the settings page's secret field all exist while no request ever consults them.
- `hasCredential` (the `available()` path) is synchronous by contract and so cannot await the service. It reads the channel's own ref out of the live environment — `apiKeyEnv` for `direct`, `monidKeyEnv` for `monid`, then the channel's conventional names, in `resolveApiKey`'s own order, so the check and the request cannot disagree — and, when a resolver is wired, answers "a key may exist" instead of the "no" a local miss would give. `dsh-web` gates on `available()` before it dispatches, so the alternative is a key saved only from Settings failing as `WEB_PROVIDER_CONFIGURED_UNAVAILABLE`. The resolver is never invoked here: still a cheap, network-free liveness check, and a genuinely absent key still declines.

The CLI stores are a **bootstrap fallback, not a home**. Reading another tool's credential file is a boundary crossing — its format can change, its permissions are someone else's decision, and a static file can never do what a service can: rotation, and one day OAuth. So the DSH credentials service is the documented home for both keys, and it sits above the environment and the CLI stores in the order for exactly that reason.

The fallback stays because removing it strands every user who authenticated the CLI and never saved a key in DSH. It is last, so it never overrides an intentional value, and the day the service backs a ref with a refreshable token this code needs no change: every search resolves the credential fresh rather than caching it, which is the one property a refresh flow depends on, and a test asserts the resolver is called per resolution rather than once.

The settings page shows **one secret field per channel, both at once**, each labelled with the service it authenticates and each hint naming the reference the save lands on, so a key cannot be pasted into the field the other service authenticates with and the channel you are _not_ using can be configured without touching it. Channel used to decide which field rendered, which made a live setting double as the only route to the other key — and with Direct selected there was no way even to tell whether a Monid key existed.

Both harness services are **peers, not dependencies**, pinned to the exact harness version. That is deliberate: a private copy would be a second service instance with its own store, and the user changing a key in Settings would never be seen. `apply` builds the lookup from `ctx.get("credentials")` and `launchEnvironmentOf(ctx)`; both are optional at runtime and both lookups are guarded, because a missing service must degrade the credential path rather than fail plugin registration.

A **failing** credentials service falls through rather than failing the search; the CLI stores are a working fallback. An **aborted** caller does not — the guard runs _before_ the resolver is invoked, so a cancelled lookup never starts and never leaks an unhandled rejection.

`available()` must stay synchronous: the seam calls it to choose between providers, so a network call there would turn selection into a latency spike on every search. That is why `resolveApiKeyAsync` is a separate entry point, for the credential lookup only.

## The build and `lib/`

`lib/` is gitignored, so nobody can commit a stale copy — but that means it can silently fall behind `src/`, which is invisible because the tests read `src/` and only the harness would ever see the old artifact. The package check closes that with a timestamp comparison: `lib/` older than `src/` is a failure. It is deliberately not a rebuild-and-diff, because every flow it runs in has already rebuilt — comparing against that would be comparing a build to itself, which is how the previous 118-line version managed to be both elaborate and incapable of failing.

The scratch directory has to sit inside the project at the same depth as `lib/`. TypeScript writes a source map's `sources` relative to the output directory, so building to `/tmp` makes every map differ for a reason that has nothing to do with staleness.

## Changing the config surface

`src/index.ts` holds the only normalisation: `channel` and `attempts` are clamped, filters are translated from the harness's camelCase to the upstream's snake_case, and `apiKey` / `purpose` are trimmed, and `search` / `fetch` become booleans. Adding a filter means touching `resolveOptions` **and** `test/plugin.test.ts` in the same change — the translation is the contract, not an implementation detail.

`search` and `fetch` are switches, not registrations: both providers always register and a disabled kind declines through `available()`. Not registering would make `dsh-web` raise `WEB_PROVIDER_CONFIGURED_MISSING`, which reads as a broken install rather than a choice. A switch is off only on an exact `"false"`, so a malformed row cannot silently disable a provider.

`test/config.test.ts` guards this whole area against going inert: it checks the schema's key list against a table of stated defaults, and each field against an explicit value that must round-trip. A field declared but never threaded through `resolveOptions` passes every other test in the suite — which is exactly the bug `attempts` had.

Validated sections hand back **boxed schema nodes**, not plain values, and not uniformly: a `union` of consts resolves to a bare value while a `default(...).volatile()` field stays a node. `readField` in `src/index.ts` handles both and refuses to stringify an object — a typo'd key must not become `"[object Object]"` in a request.

A **nested** section is boxed one level deeper. On a validated row `filters` and `fetchOptions` hand back a node whose members are boxes again, so an `isRecord` test alone finds a plausible-looking object whose every field reads `undefined` — and the section resolves to `{}` while the raw row beside it produces the real values. `readSection` unboxes first and then decides, and members are read one at a time through `readField`.

Numeric members go through `readInteger`, not the string `pick`, because a falsy check would drop a legitimate `0` — `ttl: 0` forces a live fetch, and `pub_year_min: 0` is a real bound. An unusable value **degrades to unset rather than being clamped**, for the reason below: the schema rejects it before anyone sees it, so anything reaching that path came in unvalidated, and clamping it would apply a setting nobody made. `readInteger` trims first, because blank is unconfigured (invariant 5) and `Number(" ") === 0` would otherwise turn a whitespace `ttl` into "force every fetch live".

The schema **rejects** out-of-range values rather than clamping, which is better: a silently clamped `attempts: 99` looks applied and is not. The clamp in `resolveOptions` is defence for a raw row that reached it unvalidated. The same reasoning is why `purpose` is capped rather than truncated: it rides every search _and_ fetch, so a standing default that upstream refused would take both tools down with it — the schema refuses the row, and a raw one loses the sentence.

## Docs

Three documents, each with one job:

| file | job |
| --- | --- |
| [`README.md`](README.md) | the public API reference and the npm landing page |
| [`docs/dsh-contracts.md`](docs/dsh-contracts.md) | every DSH contract this package depends on, with the evidence for it |
| `AGENTS.md` | invariants, process, and the reasoning behind both |

Types are generated from `src/` — there is no hand-written `.d.ts` to fall out of sync, which was the whole point of the TypeScript conversion. `docs/dsh-contracts.md` exists because those contracts are the ones a version bump can break, and each was read out of the installed harness rather than assumed from convention.
