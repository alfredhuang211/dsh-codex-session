# Development, release and publishing

How to change this plugin, verify it, and ship a version.

> Every command here was run on this repository. If one stops working, fix the
> document — a runbook that lies is worse than none.

---

## 1. What this package is

A **DSH bundle**: an npm package whose `package.json` declares `dsh.bundle`, so
installing it adds a configuration layer to a DSH profile. This one adds a
`Codex` agent preset plus a session-dialog control.

```
package.json       name, exports, dsh.bundle / dsh.client, engines.dsh
cordis.patch.yml   the layer: the codex-session row and the Codex preset
lib/               host half (hand-written, no build step)
lib/client.js      browser half (hand-written classic script, no build step)
locale/{en,zh}.json  display title/description for the Plugins page
icon.svg           Plugins-page artwork
SPEC-provider.md   the provider contract this plugin implements
```

**There is no build step.** `lib/` is the source of truth and is committed
as-is, because the consumer's pnpm blocks dependency build scripts and a Git
install must carry runnable output.

**Zero runtime dependencies.** Nothing is installed alongside it; it talks to a
locally authenticated `codex` CLI.

---

## 2. Everyday development

```bash
npm ci        # install exactly what the lockfile pins (it pins nothing: zero deps)
npm test      # node --test — 38 tests, hermetic
```

The suite is hermetic: it injects a fake `spawnFn` instead of launching a real
Codex App Server, so it runs in CI without the `codex` CLI installed. The
`scripts/` probes below are the opposite — they *do* need a live install.

### Manual probes (not part of the release gate)

```bash
npm run models-check        # list the models this machine's Codex really offers
npm run live-check          # drive a real Codex App Server end to end
npm run bypass-check        # verify the preset pinning path
npm run verify-preset-pin   # shell check of the preset row
npm run verify-install      # clone as a bare repo and install from it
```

These need `codex` on `PATH` and an authenticated `~/.codex`. They are excluded
from the published tarball on purpose (`files` lists neither `scripts/` nor
`test/`), so a consumer never runs them.

### Editing the host half

`lib/index.js` and `lib/provider.js` are plain ESM. Keep the plugin shape
intact: `export const name`, optional `export const inject`,
`export function apply`.

### Editing the browser half

`lib/client.js` must keep the shape the Harness module table expects:
`window.__ModuleLoader__.load({ id, factory })`, where **`id` must equal the
package name**. A test reads the expected id from `package.json` and asserts it,
so a rename cannot drift silently.

### Editing the bundle patch

`cordis.patch.yml` carries the `codex-session` row **and** a full `Codex` agent
preset with its own child rows. Two identifiers in the plugin row, only one of
which follows the package name:

| Field | Follows the package name? | Why |
|---|---|---|
| `name` | **yes** | Node resolves the module by package name |
| `id` | **no** | the profile override key; renaming orphans user overrides |

Inside the preset, rows like `name: Codex` are display text, not package
identifiers — a rename must not touch them.

`name:` must be **quoted** when it starts with `@`: `@` is a YAML reserved
indicator and an unquoted value fails to parse, silently disabling the bundle.

### Editing display metadata

`locale/en.json` and `locale/zh.json` carry `meta.title` and
`meta.description`, read by the Plugins page **without activating the plugin**.
English titles use sentence case. Both files plus the icon must be exported:

```json
"exports": {
  "./locale/*.json": "./locale/*.json",
  "./icon": "./icon.svg"
}
```

Icons: SVG/PNG/JPEG/WebP, under 256 KiB, inside the package.

---

## 3. What must stay consistent

**Module identifiers follow the package name. On-disk and on-wire state does
not.**

| Identifier | Scope | Why |
|---|---|---|
| package `name` | scoped | consumed by npm and Node |
| row `name` in the patch | scoped | resolved as a module |
| client bundle `id` | scoped | must equal the package name |
| row `id` in the patch | unscoped | profile override key |
| preset id (`codex`) | unscoped | sessions record the preset they were started on |

---

## 4. Versioning and `engines.dsh`

**Prereleases need an explicit branch.** node-semver only lets a prerelease
satisfy a range when a comparator on the *same* `major.minor.patch` tuple carries
a prerelease tag:

```
>=0.2.0-rc.2                                   ✗ rejects 0.2.3-alpha.2
>=0.2.0-rc.1 <0.3.0 || >=0.2.3-alpha.2 <0.3.0  ✓
```

This package uses the second form. DSH's check runs with `includePrerelease`; a
user's plain `npm install` does not, so the first form fails outside DSH while
passing inside it.

---

## 5. Release checklist

```bash
npm ci
npm test
npm pack --dry-run
```

Confirm the pack list has 11 files: `lib/` (three files), `cordis.patch.yml`,
`locale/{en,zh}.json`, `icon.svg`, `README.md`, `SPEC-provider.md`, `LICENSE`,
`package.json`. No `scripts/`, no `test/`, no credentials.

Then bump, commit, tag:

```bash
npm version patch --no-git-tag-version
git add -A && git commit -m "release: v0.1.1"
git tag v0.1.1
git push origin main --tags
```

**The tag must equal `package.json` `version`**; the workflow refuses to publish
on a mismatch.

---

## 6. Automated publishing (OIDC)

`.github/workflows/publish.yml` publishes on a `v*` tag using npm **trusted
publishing**: GitHub signs a short-lived OIDC token, npm exchanges it for a
publish token. **No `NPM_TOKEN` secret exists, and none should be added.**

Pipeline: `install → test → pack → verify tag/version → publish --provenance →
poll until the tarball is downloadable`.

A manual `workflow_dispatch` run publishes nothing (it stops after `pack`) and is
the safe way to check the pipeline.

### Requirements that are not in this repository

The trusted publisher is registered on npmjs.com, per package:

| Field | Value |
|---|---|
| Publisher | GitHub Actions |
| Organization or user | `alfredhuang211` |
| Repository | `dsh-codex-session` |
| Workflow filename | `publish.yml` (filename only, case-sensitive, with `.yml`) |
| Environment name | empty |
| Allowed actions | **must include "Allow npm publish"** |

### Two workflow settings that are load-bearing

**No `registry-url` on `setup-node`.** Setting it writes
`_authToken=${NODE_AUTH_TOKEN}` into the runner's `.npmrc` and exports
`GITHUB_TOKEN` in its place; npm then prefers that credential and never performs
the OIDC exchange. The symptom is a signed provenance statement followed by
`E404` on the PUT.

**Node 24, not 22.** OIDC needs npm ≥ 11.5.1; Node 22 ships npm 10.x.

The workflow asserts that no static credential is present, so this cannot
regress quietly.

---

## 7. When publishing fails

| Symptom | Cause |
|---|---|
| `E404 Not Found - PUT ...` **and** provenance signed fine | a static credential suppressed OIDC (§6). Check `registry-url` and the Node version. |
| `ENEEDAUTH` / `Unable to authenticate` | trusted-publisher config mismatch: wrong repo, workflow filename, or package |
| `You cannot publish over the previously published versions` | **authentication worked**; the version already exists. Bump it. |
| Workflow stopped after `pack`, nothing published | that was a `workflow_dispatch` run, which publishes nothing by design |

Publishing is only proven when the tarball downloads:

```bash
curl -s -o /dev/null -w '%{http_code}\n' \
  https://registry.npmjs.org/@alfredhuang211/dsh-codex-session/-/dsh-codex-session-<version>.tgz
```

`npm publish` prints success *before* the tarball is servable — measured 1.5 to 6
minutes on first releases.

---

## 8. Installing the result

```bash
dsh plugin --profile desktop add @alfredhuang211/dsh-codex-session
```

Requirements on the target machine: a DSH build the `engines.dsh` range accepts,
plus the `codex` CLI installed and signed in (`codex` on `PATH`, or `~/.codex`
authenticated). The plugin ships no dependencies of its own.

**A fresh release is not installed by default.** pnpm holds back recently
published versions; naming the version explicitly makes DSH add a
`minimumReleaseAgeExclude` entry to the profile and proceed.

**Verify with `--dump-config`**, which proves the layer loaded:

```bash
dsh --profile desktop --dump-config | grep '== @alfredhuang211/'
```

---

## 9. Why the old PUBLISHING.md is gone

The previous `PUBLISHING.md` described pushing to GitHub from a path that no
longer exists and publishing by hand with `npm login` + `npm publish`. Both are
superseded: the repository exists, and publishing is automated through this
document's §6. Its still-useful parts — how another machine installs the plugin,
and what the Codex prerequisite is — are folded into §8 above.
