# TOOLS.md

The scripts in `tools/`: how to run them and how the extractor reads the mod. `CLAUDE.md` covers the rest of the repo; check `CLAUDE.local.md` for this machine's paths first.

## Commands

Node 26+ (`.nvmrc`) and git 2.39+, on Windows, Linux or macOS. No npm dependencies. Each tool has `--help`, and `npm run <tool>` runs it too.

```sh
node tools/update.mjs    # mod -> newest release tag, extract, check, diff, record (--tag, --no-checkout, --no-fetch, --commit, --preview, --report <file>)
node tools/extract.mjs   # rebuild the data from the mod as checked out (--web-root to write elsewhere)
node tools/serve.mjs     # http://localhost:8765/  (--port to change, --root to serve another folder, --edit for the text editor)
node tools/release.mjs   # tag vX.Y.Z[-alpha.N|-beta.N|-rc.N]+es<mod release> (--version, --bump, --pre, --rc, --plain, --push, --dry-run)
node tools/package.mjs   # dist/exiled-sector-planner-<tag>.zip (--tag, default: the planner tag on HEAD)
node tools/auto-release.mjs   # a new mod release, if simple: sync, tag, package; never pushes (--dry-run, --out, --no-fetch)
node tools/text-check.mjs     # check web/text/*.js against app.js and index.html (errors exit 1)
node tools/text-baseline.mjs  # capture every text the page shows into baseline/ (--check to compare, --out, --browser)
```

- **The mod checkout** is `--mod-root <path>`, else the `ESP_MOD_ROOT` environment variable, else `ExiledSector/` in the planner folder (`modRootFrom` in `tools/lib/common.mjs`). A relative value is taken from the planner folder, wherever the command runs. `extract.mjs` and `update.mjs` need it (they stop with a hint without one); `release.mjs` only uses it to check the data against the mod, and says so when it isn't there.
- **Shared helpers** are in `tools/lib/common.mjs`: output colours, `fail`, paths (`fromRepo`, `modRootFrom`, `existsCaseless`, which matches mod paths without case like the game on Windows), `readText`/`readJson`/`readCsv` (strips a BOM; the CSV reader works like PowerShell's `Import-Csv`), and `git(dir, args, {allowFail, keepIndent})`. `git` allows up to 64 MB of output (Node's default is 1 MB), so long `diff --name-only`, `rev-list` or `log` output doesn't stop `update.mjs` between writing `planner-data.js` and `mod-sync.json`.
- `package.mjs` builds the zip with one `git archive` of `<tag>:web` (the four site files, and `text/` for tags that have it) plus `--add-virtual-file` for `version.js` and README.txt, and `--add-file` for `LICENSE` (GPL-3.0, the same as the mod; the tag's own copy, or the current one for tags made before it existed, written to a temporary `dist/.license-<name>/` folder because it's too long for a Windows command line). It holds no art. It runs git with `core.autocrlf=false`, because archiving the `web/` subtree leaves the repo's `.gitattributes` behind, and `--prefix` doesn't apply to virtual files, so their paths name the top folder. `dist/` is in `.gitignore`.
- The planner version in the summary panel's footer comes from `web/version.js` (`window.PLANNER_VERSION`). The committed file says `'dev'`. `package.mjs` writes the tag into the zip's copy, and `serve.mjs` answers `/version.js` with `git describe --tags --match 'v*' --dirty` (kept for 2 seconds), but only when serving the repo's own `web/`; any other `--root` (`preview/`, an unpacked zip) serves its own `version.js`. `extract.mjs` also records where a git mod checkout stands as `modGit` (`release`: the nearest tag, `ahead`: commits since it, `commit`, `branch` unless detached, `dirty`), since `mod_info.json` keeps the last release's version on a branch like `Dev`. `app.js` (`modVersionShort`) shows `D.modVersion` on a release, and past one the nearest release with the branch and commit ("0.11.2-alpha + Dev 93ceafe2"); a mod folder that isn't a git checkout has no `modGit`. `app.js` (`plannerVersionShort`) shows the tag without `+es...`, with `+N` for commits since and "(edited)" for `-dirty`; the full string is the footer's title.
- `release.mjs` takes the mod release from `tools/mod-sync.json` and refuses on a dirty tree, stale data, or text check errors (step 2b, the same check as `text-check.mjs`; its warnings are printed). With neither `--version` nor `--bump`, it continues the newest open pre-release (`--pre alpha|beta|rc`) or releases it (no `--pre`). Stages only move forward (alpha, beta, rc). The user chose alpha for internal test builds. Only create or push real tags when the user asks; test in a scratch clone whose `origin` is a scratch bare repo, since a clone's `origin` is this repo.

- `extract.mjs` prints how many effects have no wording, plus any image the data refers to that the mod doesn't ship. A jump in either usually means the mod's Java or CSV layout changed and a regex in the extractor needs updating.
- `update.mjs` compares against `tools/mod-sync.json` (last synced release and commit, plus the lists of effects without wording and absent images, so only new ones are flagged). Its `rulePattern` lists the mod files whose logic the planner reimplements. Add a class there when you port new mod logic into `app.js` or `extract.mjs`. If app.js's template versions change, update `PlannerTemplateVersion` and `PlannerFileVersion` at its top. It compares type fields with sorted keys (`canon`), so key order never shows up as a change. It compares a type's `integrated` block too, and prints how many types have one. It also flags effects whose `mode`, `stat`, `lowerIsBetter` or `live` changed from the previous data (the fields `app.js` computes with), since a field disappearing usually means the extractor no longer reads the mod's code for that effect. It flags data with no theme tags, since an empty Filter usually means the mod moved its theme list (as it did from `SkillTags.THEME` to `theme_tags.csv`).
- `update.mjs --preview` tries the mod checkout as it is (for example unreleased work on `Dev`) without touching the release data. It implies `--no-checkout`, refuses `--tag` and `--commit`, and builds into the git-ignored `preview/`: a fresh copy of `web/` (except `data/` and `version.js`), the extracted data, and a `version.js` saying `preview`. The report compares with the committed `web/data/planner-data.js` and lists rule files changed since the last sync, but `mod-sync.json` isn't written, so `release.mjs` never sees preview data. View it with `node tools/serve.mjs --root preview --port 8766`.
- `update.mjs --verdict <file>` writes the outcome as JSON at the very end (so a run that stops early leaves none): `release`, `modVersion`, `previous` (the last synced release), `summary` (the Result line's changes), `structural` (nodes added, removed, retyped, moved or relinked, skill types added or removed) and `attention` (everything it flagged). Both empty is what `auto-release.mjs` calls a simple update.
- `update.mjs --report <file>` also saves the report as plain text (colours stripped), relative to the planner folder, with or without `--preview` (`preview/report.txt` keeps it beside the preview and out of git). It wraps `process.stdout`/`stderr.write` and pipes `extract.mjs`'s output through itself, and writes the file on exit, so a run that stops early still leaves its report. `--commit` stages and commits only `web/data/planner-data.js` and `tools/mod-sync.json` (`SyncFiles`), so other edits, staged files and untracked files stay out of the sync commit. If a sync ever writes another file, add it to `SyncFiles`.

## Automatic releases

`.github/workflows/mod-sync.yml` runs hourly (`cron: '17 * * * *'`) and on **Run workflow** (`workflow_dispatch`, with a `dry_run` input that defaults to on). It checks out `main` with its history and tags, sets up Node from `.nvmrc`, clones the mod into `ExiledSector/` with `--filter=blob:none` (history and tags, file contents fetched for the release checked out), sets the git identity to `github-actions[bot]`, and runs `tools/auto-release.mjs`. On `released` it pushes `main` and the tag and runs `gh release create --latest` with the zip and `notes.md`, titled "Exiled Sector Planner <tag without +es...>" (a full release, like the ones made by hand). On `needs-you` (not in a dry run) it opens an issue from `issue.md` unless one with the same title is open. It uses the built-in `GITHUB_TOKEN` (`contents: write`, `issues: write`), and `concurrency` keeps two runs from overlapping.

`auto-release.mjs` holds the logic, so it can be run and tested locally; it never pushes:

1. Refuses unless the planner repo is clean and on `main`.
2. Fetches the mod's tags and takes the newest release (`newestModTag` in `common.mjs`, the same rule as `update.mjs`). If `mod-sync.json` already has it: `up-to-date`.
3. Runs `update.mjs --tag <it> --commit --report --verdict`, always, so a refusal still has the report.
4. Refuses to release (`needs-you`; resets `main` to where it started, writes `issue.md`) when the verdict's `attention` or `structural` isn't empty (only number and wording changes go out unattended), or when `main` has commits since the newest planner tag that change what a release ships (`ShippedPaths`: `web/`, `LICENSE`, and `tools/package.mjs`, which writes the zip's README.txt), since they would ship unreviewed, or when there's no planner tag at all. Tool, doc and `TODO.md` commits don't block it; the tag message still lists them. If `package.mjs` starts packing another file, add it to `ShippedPaths`.
5. Otherwise runs `release.mjs --pre <the newest tag's stage>` (`--bump patch --pre alpha` after a final release) and `package.mjs --tag <it>`, and writes `notes.md`: the single line `- Synced to Exiled Sector <mod release>` (for example `0.12.7-alpha`).
6. `--dry-run` then deletes the tag and resets `main`, with the outcome `would-release`.

Outcomes go to `<out>/outcome.json` (`--out`, default `dist/auto-release/`, with `update-report.txt`, `verdict.json` and `notes.md` or `issue.md`), and in GitHub Actions also to `$GITHUB_OUTPUT` (`outcome`, `release`, `tag`, `zip`, `notes`, `title`, `body`, paths relative to the planner folder). `--test-attention <text>` adds a flagged item, to try the `needs-you` path.

Test changes to it in a scratch clone whose `origin` is a scratch bare repo, with a scratch clone of the mod (`--mod-root`), on `main`, with HEAD tagged as a planner pre-release and `mod-sync.json` on an older mod release.

## Text tools

The planner's own text is in `web/text/*.js` (see `CLAUDE.md`, Text). Two tools keep it and the code in step, and `serve.mjs --edit` edits it on the page:

- **`text-check.mjs`** (`tools/lib/text-check.mjs`, also run by `release.mjs`) reads each text file in a `vm` sandbox, and the keys in use from `app.js` (key-shaped literals with a text file's prefix, and keys built in a template literal, as patterns) and `index.html` (`data-t`, `data-t-html`, `data-t-title`, `data-t-placeholder`, `data-t-aria-label`).
  - Errors: a key in use that no file has (a key counts as present with its `.one` and `.other` forms), a key written twice, a `{placeholder}` that a call with inline values (`tr('key', { … })`) doesn't fill, `.one`/`.other` with different placeholders, a text file `index.html` doesn't load (or a script tag for a missing one).
  - Warnings: unused keys (`name.requirement.*`, `name.gameState.*`, `name.subKind.*` are looked up by data id and skipped), a `req_*` tag, `gate_*` tag or subroutine kind in the data with no name line, and a `// e.g.` example that no longer contains its text (markup left out, any value for a placeholder, either plural form).
  - A placeholder filled after `tr()` (by a later `.replace`) has to be passed through explicitly (`text: '{text}'`), or the check reports it.
- **`text-baseline.mjs`** records every text the page shows, to check that a change meant to keep the output (a refactor, moving text) does. It serves `web/` with `serve.mjs`, opens headless Edge or Chrome with a throwaway profile (never the user's browser; `--browser <path>` or `ESP_BROWSER` when it isn't found), runs the scenarios in `tools/lib/text-baseline-page.js` through `window.planner` and the other test hooks, and writes `baseline/text-baseline.txt` (git-ignored, about 9 MB). `--check` captures again and lists the sections that differ.
  - Two passes: the full one, and a page without the file APIs (as Firefox) for the read-only branches.
  - The page gets a fixed planner version (`FIXED_VERSION`, answered for `version.js` through the browser's debugging protocol), so the output doesn't change per commit.
  - `--check` ignores what moving text changes without changing what's shown: `data-t*` attributes, `<span data-t>` holders, attribute order, `data-group`, and line breaks inside text that come from `index.html`'s layout.
  - When the output changes on purpose (a wording change), check the differences are the intended ones, then save it again without `--check`.
- **`serve.mjs --edit`** adds the text editor to the page (`web/editor/`; the file side is `tools/lib/text-edit.mjs`). Only for the repo's own `web/` (it refuses `--root`). It never reaches users: without `--edit` nothing loads it, and `package.mjs` zips named files and `text/` only.
  - The served `index.html` gets `editor/record.js` before `app.js` (it sets `window.ESP_EDIT`, which `textTemplate` and `idName` in `app.js` report each key and its values to) and `editor/editor.css`, `editor/text.js` and `editor/editor.js` at the end.
  - `GET /_edit/keys` answers every key with its file, saved text and `// e.g.` example. `POST /_edit/save` (`{key, text, example}`) rewrites only that key's line (a key written over several lines is refused), replaces its example with the page's last filled-in text when the old one no longer fits (`exampleFits`, shared with `text-check`), checks that the file still runs and gives the new text (otherwise it's put back), and answers with the text check's errors and its warnings about that key. A save must come from the page itself: the `Host` and `Origin` headers have to be this server.
  - The editor's own words are in `web/editor/text.js` (same format, outside `text-check`, since it doesn't ship).

## Extractor (tools/extract.mjs)

`extract.mjs` reads mod data without running Java, so much of it parses Java source with regexes:

- **Effect wording:** each `*SkillEffect.java` enum constant gives a mode (`statEffect(PERCENT|FLAT|MULT, …)`), a stat key (a `"stat.x"` literal or a `static final String` constant) and `lowerIsBetter`. Custom `description()` overrides give `.arg(name, expr)` expressions, with numeric constants resolved across all main sources.
- **Description helpers:** `getDescriptionArgs` follows calls in a description body into helper methods (for example `BorrowedGraceListener.describe(this, magnitude, X)` or `RiftStrike.describe(msg)`), replacing the helper's parameters with the call's arguments. It also handles `<Table>.withShipSizeArgs` (`HullSizeTable` constants, giving frigate/destroyer/cruiser/capital) and `AffinityScaling` step constants (`{step}`). `LowBaseArmorBonus` is special-cased: `join(...)` builds "a/b/c/d" lists, and `hullArgs` drives the `effect.NAME.hullSize` wording.
- **Integrated effects:** a skill type's `integrated` block (mod `Dev` after 0.11.2-alpha: the effects an integrated node uses instead of its normal ones, bought with story points like an s-mod) is copied into the type as is, and its effects count as used, so their wording is extracted. `app.js` doesn't read it yet.
- **Description forms and value helpers** (added for mod 0.11.2-alpha+ `Dev`):
  - Both `description(float magnitude)` and `description(float magnitude, DescribeContext context)` are read, since the one-argument form may just hand over to the other (`description` is in `skipCalls`, so that hand-over isn't followed as a helper). `context.magnitudeOf(X)` (what a related, `refines()` effect adds) is 0, as with the game's `DescribeContext.NONE`, so the planner shows base values.
  - `resolveExpression` inlines small numeric helpers, `Owner.method(args)` or a same-class `method(args)` whose body is one `return <expr>;` (for example `AbsorbReserveListener.maxReserve(0)` -> `ParameterBonus.increasedBy(MAX_RESERVE, 0)`), choosing the overload whose parameters fit (numbers, or a `DescribeContext` for a passed-on `context`). A value that ends up constant is folded to its number.
  - A bare constant name is looked up in the current class first, then in any class: names like `RANGE` or `MAX_DAMAGE` exist in many classes. (Before, the first class seen won, which gave Rift Strike the Resonator Payload's `share`/`max`.)
  - Local numbers in a description body (`int riftsPerSeries = ...;`) are resolved and substituted into its `.arg(...)` values, and `.count(n)` fills `{count}`.
  - Added for mod 0.14.0-alpha:
    - Constants that are arithmetic on plain numbers (`MEDIUM_DAMAGE_SHARE = 2f / 3f`) are evaluated.
    - Record constants built from plain numbers (`UNSTEADY = new Timings(3f, 9f, 3f, 6f)`) keep each component (`recordConstants`), so a local naming one (`Timings timings = UnstableShieldsListener.UNSTEADY;`) fills its accessor calls (`timings.holdSeconds()`).
    - Helpers are also looked up in the class's superclasses (`classChain`): `AuxiliaryScreenListener.range` calls `scaledAuraRange` from `AuraSourceListener`.
    - A helper called with an enum constant that answers with a `switch` on it (`SoulStealerListener.killMultiple(HullSize.FRIGATE)`: `case FRIGATE -> 1;`) gives that case's value.
    - `AuraHullScale.values(x)` (reserving auras scale 1/2/3/4 by the source's hull size) becomes `join(x*1, x*2, x*3, x*4)` from the `AuraHullScale.MULTS` table, shown "a/b/c/d" as in game. `update.mjs` can't flag this kind of miss, since `{value}` always counts as filled.
  - `backingOf`: an effect built by a factory on a class implementing `EffectBacking` (`DamageTakenWhile.within(condition, describedRange)`, `AffinityScaling.whileAllEqual(...)`) takes its mode, stat, lower-is-better flag and wording from that class when its own body has none. The factory's function arguments (a method reference `Owner::method` or a lambda `x -> expr`) are filled in where the class applies them (`describedRange.applyAsDouble(context)`).
  - `StatMode.describeStat(±magnitude, [subject,] "stat.x")` in a description sets the effect's mode and stat to the call's, `negate` when it passes `-magnitude` (the survey cost reductions are stored as positive amounts and worded as negative), and `subject` from a `"subject.x"` literal or a `static final String` constant (`subject.*` constants are kept with the `stat.*` ones). The `subject.*` strings are extracted.
  - To find regressions, scan in the browser for any `describe(name, 3)` output that still contains "?".
  - Let it run to the end: piping it into `head` can stop it before it writes the data file, so the next check reads stale output.
- **Kept from the PowerShell extractor it replaced,** so the data stays the same: numbers as text use 15 significant digits (`numText`), CSV whole numbers round half to even (`toInt`), name matching ignores case where PowerShell's `-match`/`-in` did (`inCaseless`, `startsCaseless`, the `i` flag), and `asList` turns a missing value into `[null]` like `@(...)`.
- **Weapon effects:** these are generated names (`ScopedWeaponEffect`: `<SCOPE_>WEAPON_<FAMILY>_<MODE>`), so they're matched by pattern.
- **Other tables:**
  - affinity step bonuses (`AffinitySteps`)
  - retired affinity options (`AffinityOptions`)
  - unqualified weapon families (`WeaponStatFamily`)
  - hull mod names: the in-game names in the mod's test resource `exiledsector-core/src/test/resources/i18n/hullmod_names.csv` (vanilla and other mods), then `docs/analysis/balance.csv`, then `data/hullmods/hull_mods.csv`. `app.js` falls back to the name of the skill type that grants a hull mod, then the id. `update.mjs` warns if the test resource moves. The Ship rules dialog lists hull mods by name, adding the id only when two share a name.
  - hull mod conflicts (`hullmod_conflicts.csv`, as symmetric partner lists), the logistics cap (`LogisticsNodes.DEFAULT_CAP`), and a `blocks` flag on effects that override `blockAllocationReason`
  - block reasons and gate wording (`node.block.*`, `node.requires.*`, `socketable.anchor.gate.*` strings)
  - subroutines:
    - `subroutines.csv` merged with `doctrine_archives.csv`
    - doctrine modifier ranges (`item_modifiers.csv`, scope doctrine)
    - `node_radii.json`
    - per-kind limits (`SubroutineKind`)
    - item icons
  - a `live` flag on effects read live in combat (`StatTarget.liveStat/liveBonus` in the enum constant, a helper class that only builds live targets, or a live `WeaponStatFamily`). It decides what survives gating.
  - anchor item ↔ exit node (`wormhole_anchors.csv`)
  - node and type renames (`node_replacements.csv`, `node_id_renames.csv`, `type_id_renames.csv`)
  - mod version (`mod_info.json`, `{major,minor,patch}`)
  - theme tags, as `themes` (`{id, name, parent?}`): from `data/config/exiledSector/theme_tags.csv` (mod `Dev` after 0.12.6-alpha; the tags whose `scopes` include `ship`, in its order, names from `tag.*`, and `parent` when the parent is also a ship tag, as `ThemeTags` drops broken parents), else from `SkillTags.THEME` (in order, names from `theme.*`, no parents)
  - the mod settings' Optional Volumes toggles, as `optionalVolumes` (`{id, name, volumes}`): volumes from `VolumeToggles` (`<X>_VOLUMES = Set.of(...)`), key and name from `SkillTreeSettings` (`<X>_FIELD_ID` → `settings.volumes.<key>.name`)
  - the in-game stat sheet sections: `statGroups` (the `StatGroup` enum order) and a `group` on every effect, from the package of its `*SkillEffect.java` file through `StatGroup.of`'s `case "pkg" -> GROUP` lines (default `MECHANICS`; generated weapon effects are `WEAPONS`). Types keep `temporaryAfterDeploymentSeconds`.
- **Output:** a JS global (`window.PLANNER_DATA = …;`), not JSON. Spot-check it with `node -e "const t=require('fs').readFileSync('web/data/planner-data.js','utf8'); const d=JSON.parse(t.slice(t.indexOf('=')+1).trim().replace(/;$/,'')); console.log(d.modVersion, d.nodes.length)"`.
