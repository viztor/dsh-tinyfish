# The DSH contracts this package is built on

Every claim here was read out of the installed harness, not inferred from convention. Where a fact was checked by running something, the command is recorded. Read this before changing the manifest, the config row, or the provider registration — each section is a contract that a change can break.

Installed runtime for all of it: **DSH 0.2.3-alpha.4**, `@deepseek-ai/cordis` 4.2.0-alpha.3. The packages live in the pnpm store; `scripts/check.ts` resolves them the same way the plugin does. The five `@deepseek-ai/dsh-*` devDependencies are pinned to that same version, one exact pin each: the surface checks in `scripts/check.ts` read their types, so a devDep left behind makes them assert the previous release's surfaces and pass — which is why that check also asserts the version each package resolved to, not merely that resolution succeeded. `@deepseek-ai/cordis` is pinned separately, to the version that DSH release depends on (`~4.2.0-alpha.3` here) — it is versioned on its own line, and the harness packages peer on it, so a stale devDep would resolve a second cordis and give the plugin two type identities.

## The manifest is one object, two independent readers

A package's `dsh` field is read by two subsystems that never consult each other:

| key | reader | effect |
| --- | --- | --- |
| `dsh.bundle` | `dsh-app-boot` | the package's patch joins the composition |
| `dsh.client` | `dsh-client-modules` | the web client loads `lib/client.js` |
| `dsh.profile` | `dsh-app-boot` | only meaningful in a profile manifest |

`dsh-app-boot`'s own source documents the first:

> `"dsh": { "bundle": { "patch": "./cordis.patch.yml" } }` (one file, or an ordered list of files)

and `dsh-client-modules` documents the second as "an optional string-array field read from a `dsh.client` declaration".

**Consequence:** one package may declare both. No installed package does, because the upstream monorepo keeps host and client code in separate trees with separate build targets — a layout convention, not a manifest rule. This package relies on that: the provider and its settings UI ship as one install.

The bundle contract itself:

- The loader resolves a bundle entry, and every patch row's `name`, to a path under the profile's `node_modules` — so the name that must equal the installed package name is the **row** name, not the exported one. `dsh-opencode-patch` shipped that failure: its row named the unscoped `dsh-opencode` under a scoped package, and the entry answered "failed to import" until the row name matched. The exported `name` is the plugin's own identity and need not match the manifest — `@viztor/dsh-tinyfish` exports `dsh-tinyfish`. This tree stays unscoped, which `scripts/check.ts` enforces, and the scoped alias works because `scripts/publish-scoped.ts` rewrites the row name to the scoped package name.
- Bundles resolve from `dsh.profile.bundles`, re-read on every composition rather than frozen at boot. `dsh-plugin-manager`'s `reload()` calls `reconcileProfilePatches` with a fresh `readProfilePatches`, which goes through `loadProfileDirectory` and so re-reads the bundle list and each bundle's patch; on a live profile (HMR mounted) an install therefore mounts without a restart and reports `application: "applied"`, and only a host without HMR reports `restart-required`. Two things still need a restart: a `package.json` edit made outside the manager, which nothing watches, and a package _replacement_, which needs a fresh module generation.
- Patch lists apply in `dsh.profile.bundles` order over an empty entry list, then the profile's own patches, then any launch patch. **Later layers win**, which is what makes a host row able to override a bundle's default.

### A patch `name` is an assertion, not a label

Read out of `dsh-app-boot`'s patch merge (`lib/index.js`):

```js
const { id, insert, name, ...overrides } = patch;
// …
if (name && name !== target.name) {
  warn(
    "patch: name mismatch for %C (expected %C, got %C), skipping",
    id,
    target.name,
    name
  );
  continue;
}
```

A non-insert patch is matched by **`id`**. `name` is optional, and when present it must equal the target's existing plugin name — it _asserts_ an identity rather than renaming anything. So a third-party bundle that writes an official package's scoped name in order to override that row's config is claiming the official identity, which a patch-safety check reads as impersonation. The override needs nothing but the `id`.

`config` is replaced **wholesale**, not deep-merged, so an override must restate every field it means to keep. That is safe for `ctx.web`, whose config is exactly `searchProvider` and `fetchProvider`.

### `dsh.compatibility` is metadata, not a contract

`dsh.compatibility` — and the `dshReleases` map inside it — is read **nowhere in the harness**: no code reads the field, and `dshReleases` appears nowhere in it. DSH's own compatibility machinery is a separate mechanism — `evaluatePluginCompatibility` in `dsh-app-boot` reads `engines.dsh` when the manifest declares one (that range then decides alone) and otherwise checks every `@deepseek-ai/dsh` / `@deepseek-ai/dsh-*` peer, matching either with `semver.satisfies(runtime, range, { includePrerelease: true })`, and exemptions are recorded in the profile's `compatibility.json` — so the two are not to be confused. It is consumer-facing metadata for catalogs that want an explicit per-release verdict instead of a range. No behaviour in this package depends on it, and a wrong verdict there cannot break an install: `engines.dsh` is what the loader reads, and `scripts/check.ts` keeps that range, the peers and the map in agreement.

## The web seam

`ctx.web` exposes exactly two provider kinds, and a provider is a plain function interface — not a tool surface:

```ts
interface WebSearchProvider {
  readonly id: string;
  /** Cheap local usability check; must not make network calls. */
  available(): boolean;
  search(
    request: WebSearchRequest,
    signal?: AbortSignal
  ): Promise<WebSearchResult>;
}
interface WebFetchProvider {
  readonly id: string;
  available(): boolean;
  fetch(
    request: WebFetchRequest,
    signal?: AbortSignal
  ): Promise<WebFetchResult>;
}
```

Three details that constrain the implementation:

- **`available()` must be synchronous and must not touch the network.** The seam calls it to choose between providers.
- **`WebSearchRequest` carries `maxResults`**, and its own doc says a provider whose API has a result-count control should apply it at the request layer. The seam truncates and flags `truncated` regardless, so a provider without such a control simply lets the seam do it — which is what this one does.
- **`WebFetchBody` has an `html` and a `text` arm.** Returning `text` is what skips `dsh-tool-web`'s turndown conversion.

Selection is `dsh-web`'s, not the provider's: its config has `searchProvider` and `fetchProvider` as separate fields, so the two kinds are independently pointable at different providers. `search` and `fetch` on this plugin's own row control only whether each registers-and-declines.

Registration errors the seam raises: `WEB_DUPLICATE_PROVIDER` when an id is already registered, and `WEB_PROVIDER_CONFIGURED_MISSING` (a named id never registered — reads as a broken install) versus `WEB_PROVIDER_UNAVAILABLE` (a registered provider that declined). That distinction is why a switched-off kind still registers.

## Errors and credentials

- `WebError` comes from `@deepseek-ai/dsh-web` and carries a machine-routable code. A retryable failure is a **subclass**, so `instanceof` still holds downstream. Codes this package raises: `WEB_PROVIDER_ERROR`, `WEB_PROVIDER_CREDENTIAL_MISSING`, `WEB_ABORTED`.
- `@deepseek-ai/schemastery` is the harness's **fork** (3.18.4). It has `.role()`, `.volatile()` and `.get()`, which the public package does not, and those are what make the settings row work. It is a **runtime dependency**, pinned; the harness peers are ranges.
- `credentialRef(name)` returns the **plain string**, not a wrapper object. A stub that matches `.name` silently never fires.
- The credentials service is reached as `ctx.get("credentials")` and resolves a ref to `{ value }`. `launchEnvironmentOf(ctx)` reads a `launchEnvironment` service and returns an object with `.get(ref)`.
- Both lookups must be guarded: a host mounting neither still has to load this plugin, falling through to the environment and the CLI stores.

## The settings UI is slot-contributed, not schema-rendered

This is the fact that decides whether a config row appears in the GUI, and it is not what the naming suggests.

`dsh-client-ui-settings-plugins` renders a page of tabs and calls `renderSlot`. Its own doc comment:

> Render one Plugins page whose contents arrive from feature-owned tabs; one contribution shows as the page itself.

It never reads a plugin's `Config`. **A page exists only because a package contributed one.** So a plugin with no client bundle has no form, no matter how well its schema is declared — and the harness degrades quietly.

### Registering one

The verified shape, read out of `dsh-client-ui-settings-web-search/lib/client.js`:

```js
const NS = "dsh-tinyfish"; // spelled here: a client package must not import a Host package

export const inject = [
  "slots",
  "locale",
  "remote",
  "remote.credentials",
  "configForms",
];

export function apply(ctx) {
  const t = ctx.locale.bind(NS);
  ctx.effect(() => ctx.locale.register(NS, { zh, en }), "…: dictionaries");

  const card = new CardController(ctx.configForms.get(NS), ctx);
  ctx.effect(() => () => card.dispose(), "…: form subscription");
  ctx.effect(
    () =>
      ctx.remote.$on("credentials/reference-updated", (ref) =>
        card.refreshCredential(ref)
      ),
    "…: credential invalidations"
  );

  ctx.effect(
    () =>
      ctx.configForms.whileServed([NS], () =>
        ctx.slots.inject("plugins.bundle.config", () =>
          ctx.slots.register(
            {
              name: "plugins.bundle.config",
              key: "dsh-tinyfish",
              locale: NS,
              inject: () => card.inject(),
            },
            Card
          )
        )
      ),
    "…: page"
  );
}
```

Three things that were hard to find and are easy to get wrong:

- **The scope is `ctx.configForms.get(namespace)`** — a `ConfigForm`, passed straight to `SettingsFormModel`. There is no separate scope object.
- **The slot is `"plugins.bundle.config"`, not `"plugins.item"`.** The plugin manager declares three config slots with three jobs: `plugins.item` renders the _official_ plugins as cards beside the official bundles; `plugins.bundle.config` renders a form section on a bundle's _own_ detail page, filtered by `entryKey: pkg.name`; `plugins.row.config` renders a page for a single row. A third-party bundle's form belongs on its own page, so it registers into the keyed `plugins.bundle.config` slot with `key` set to its package name — which the detail page matches against `pkg.name`. (`plugins.item` is a list slot requiring `options.id`; `plugins.bundle.config` is a keyed slot requiring `options.key`. Registering into the wrong one renders nothing, silently.)
- **The loader id is the package name, not the row id.** The client graph keys entries by package name (`table.set(packageName, …)`), serves `${package}/client.js`, and `arrive()` requires the executed script to register that same id. A bundle that registers its row id instead loads without registering and fails the row.
- The credential invalidation event is **`credentials/reference-updated`**; `credentials/record-updated` is its sibling. A page that shows whether a key is configured has to refresh on both, or it goes stale after a rotation.

Slot declarations are `declare module` augmentations of `SlotMap`, and declaring a slot is claiming it: registering into an undeclared slot throws at load.

### Display names are not localizable by third-party packages

`packageText` resolves a title from `pkg.meta?.title` through the locale service, falling back to the raw package name — which is why this plugin shows as `dsh-tinyfish` while built-in rows show Chinese names. But **no manifest in the entire harness store carries a `meta` field**, official packages included, and the host inventory builds `pkg` objects without one. The `meta` path exists in code and is unreachable in practice; the official Chinese titles come from built-in locale dictionaries, not from a per-package mechanism. There is no verified way for a third-party bundle to localize its list name. What _is_ localizable is everything inside the bundle's own surfaces — the settings card ships en and zh dictionaries — so the form reads natively even though the list row does not.

### Package artwork _is_ reachable: declare `icon` in the manifest

The correction to the blanket claim above. The Plugins page renders `pkg.meta?.icon` through `PackageArtwork` on cards, rows, and detail headers, with a default fallback when absent — and the manifest `icon` field (`"icon": "./icon.svg"`, shipped in `files`) is how a third-party package populates it. `dsh-opencode-patch` has done this all along; `dsh-tinyfish` did not until the fish moved from `assets/` to root `icon.svg`. So: names stay raw, artwork renders. The two `meta` sub-paths really are independent — one dead, one live — and any future claim about "no third-party mechanism" needs to name which one.

### The form API

```ts
configForms.get<T>(entryId: string): ConfigForm<T>
interface ConfigForm<T> {
  getSnapshot(): ConfigFormSnapshot<T>;
  subscribe(listener: () => void): () => void;
  set(field: string, value: unknown): Promise<boolean>;
  unset(field: string): Promise<boolean>;
  mutate(ops: readonly SettingsPathOpView[], expectedRevision?: number): Promise<boolean>;
}
```

Every name above was confirmed present in the installed packages: `SettingsFormModel` (a class), `settingsTextField`, `settingsNumberField`, `SettingsForm`, `SettingsSecretField`, `SettingsValueField`, `whileServed`, and the `plugins.item` declaration itself.

### The form API, in full

Read out of `dsh-client-ui-primitives/lib/types/settings-form/form-model.d.ts`. `configForms.get(ns)` returns exactly a `SettingsFormScope`, so it is passed straight to the model — there is no separate scope object to construct:

```ts
interface SettingsFormScope<T> {
  getSnapshot(): {
    status: "loading" | "ready" | "unavailable";
    value: T | undefined;
    base: unknown;
    user: unknown;
    writable: boolean;
    revision: number | undefined;
  };
  subscribe(listener: () => void): () => void;
  mutate(
    ops: readonly SettingsFormPathOp[],
    expectedRevision?: number
  ): Promise<boolean>;
}

class SettingsFormModel<T> {
  constructor(
    scope: SettingsFormScope<T>,
    specs: SettingsFieldSpec[],
    secrets?: SettingsSecretSpec[]
  );
  bind<S>(project: () => S): SnapshotStore<S>;
  shell(): SettingsFormShell; // { available, writable, dirty, invalid, saving, failed }
  field(field: string): SettingsFieldState; // { text, overridden, invalid }
  actions(): SettingsFormActions; // { edit, resetField, save, discard }
  save(): Promise<void>;
  dispose(): void;
}

interface SettingsFieldSpec {
  field: string;
  format: (v: unknown) => string;
  parse: (
    t: string
  ) => { kind: "set"; value: unknown } | { kind: "clear" } | undefined;
}
interface SettingsSecretSpec {
  field: string;
  write: (text: string) => Promise<boolean>;
}
```

`settingsTextField(field)` and `settingsNumberField(field)` build the two shipped specs. **There is no boolean spec** — a boolean control needs a hand-written `SettingsFieldSpec`, and `parse` returning `undefined` is what blocks a save on a typo rather than silently dropping the edit.

A field is marked overridden by **presence in the user layer**, not by comparing values: an override equal to the composition default is still an override. `base` is what a field reverts to when cleared.

Credentials are written outside the section, because a literal never rides a response:

```js
ctx.remote.credentials.describe([ref])      // is one configured?
ctx.remote.credentials.set(ref, value)      // write it
ctx.remote.$on("credentials/reference-updated", …)   // and refresh on rotation
```

Components come from `@deepseek-ai/dsh-client-ui-primitives`: `SettingsForm` (`{labels, state, onSave, onDiscard, children}`), `SettingsSecretField`, `SettingsValueField` (`numeric`), and `SettingsFormModel(scope, [settingsTextField(…), settingsNumberField(…)], [credentialWriter])`.

Client packages are bundled with **tsdown** (`scripts.bundle`), which is what `vp pack` already is, and emit a `window.__ModuleLoader__.load({ id, factory })` wrapper. Their manifest declares `dsh.client.inject`, `dsh.client.platform: "web"`, and a `./client` export.

This package imports `@deepseek-ai/dsh-client-ui-primitives` from its **package root**, not from `<package>/client`. That is deliberate: `0.2.3-alpha.2` turned the host's `ui-slots`, `ui-primitives` and `ui-dockkit` into `immediately` dynamic plugin packages and made `<package>/client` the recommended specifier, but it keeps the root and `/client` spellings equivalent in the browser and merges their declarations for TypeScript. The rc channel cannot use `/client` at all — `dsh-client-ui-primitives@0.2.2-rc.5` exports only `.` (checked against its published `exports` map), so a `/client` import would not resolve there. The root spelling is the only one that builds against both channels.

`@deepseek-ai/dsh-client-store` is a devDependency that **nothing in `src/` imports**, and `knip.json` lists it under `ignoreDependencies` for that reason. It is not dead: the primitives' `form-model.d.ts` imports `type SnapshotStore` from it, and the primitives declare it as neither a dependency nor a peer, so TypeScript resolves it out of this package's own `node_modules`. Remove it and `model.bind(projection)` in `src/settings-page.tsx` resolves to TypeScript's `error` type, which the type-aware lint then reports as six `no-unsafe-*` errors. A direct `import type` purely to satisfy knip would be a claim that this code uses the type; it does not — it consumes a declaration that leaks it.

## Runtime compatibility

The loader reads `engines.dsh` when the manifest declares one; that range then decides alone and `peerDependencies` are ignored. Without it, every peer named `@deepseek-ai/dsh` or `@deepseek-ai/dsh-*` must match, and `@deepseek-ai/cordis` is never checked. Both go through `semver.satisfies(runtime, range, { includePrerelease: true })`, and for peers only `workspace:^`/`~`/`*` mean "current runtime" and always pass (they are an unmet requirement in `engines.dsh`).

npm resolves the same peer ranges at install time with the **default** semantics instead: there a prerelease matches only when the range carries a prerelease on the same major.minor.patch. That is why the engine, the `dsh.compatibility.dsh` range and the peers are one union string with a clause per patch line — it is the only shape that a consumer `npm install` resolves the same way the loader does. Each clause stops before the line it does not describe (`>=0.2.3-0 <0.2.4-0`), so the next patch line needs its own clause before it is claimed.

Both wrong answers have shipped here and both are guarded in `scripts/check.ts`: an **exact pin** orphans the plugin on every DSH prerelease, and **`workspace:^`** satisfies the loader while making `npm install` answer EUNSUPPORTEDPROTOCOL.

Verified against both published channels on 2026-12-07: `0.2.2-rc.5` (npm `latest`/`next`, cordis 4.1.0) and `0.2.3-alpha.4` (npm `alpha`, cordis 4.2.0-alpha.3), each by pinning all five `@deepseek-ai/dsh-*` devDependencies and running `release:gate` with `NODE_PATH` unset, so nothing resolved through the running installation. `0.2.3-alpha.3` is admitted by the range but `unknown` — nothing has run against it.
