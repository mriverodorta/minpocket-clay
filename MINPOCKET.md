# minpocket-clay

A fork of [Clay](https://github.com/nicbarker/clay) by Nic Barker, maintained for
[MinPocket UI](https://github.com/mriverodorta/minpocketui), which compiles `clay.h` into its library as a private
layout solver. Clay is released under the zlib licence (`LICENSE.md`); this fork keeps it, and every changed file is
marked as modified.

## Branches

- `main` follows upstream `nicbarker/clay` unchanged.
- `minpocket` is the version MinPocket UI vendors: an upstream release plus the commits listed below, one change per
  commit. It is based on **v0.14**.

## Changes from upstream (branch `minpocket`)

| Change | Why |
|---|---|
| Persistent scroll/clip storage is sized at twice the configured element budget instead of a fixed 10 containers | Declarative trees can contain more than ten clipped components; memory sizing uses the same arena path |
| A clip on the cross axis no longer grows the parent's grow children to their content (upstream does it for scroll panels) | MinPocket UI scrolls along the main axis only; a grow child holding long text widened past its clipped parent instead of wrapping |
| `Clay_ClipElementConfig.drawOnly`: a clip that only clips drawing, so its children still compress along the clipped axis | `mp_ui_style.clip` means "clip children to this box"; scroll containers keep the upstream behaviour |
| `clay.h` marked as modified | zlib licence, clause 2 |
| `CLAY_DISABLE_DEBUG_VIEW`: defined together with `CLAY_IMPLEMENTATION`, it leaves the debug view out of the build, and `Clay_SetDebugModeEnabled()` keeps debug mode off | MinPocket UI never enables the debug view, but `Clay_EndLayout()` reaches it through a run-time flag, so no linker can drop it: about 20 KB of code in every program and in the shared library |
| The element map keeps only the ids the last layout declared: `Clay_BeginLayout()` drops the others and links the buckets again | Upstream keeps every id it has ever seen and, once the map is full, leaves new elements out of it without an error, so `Clay_GetElementData()` no longer finds them: a list walked through thousands of rows, or a screen whose pages get new ids, filled it (MinPocket UI 2.12.0) |

## Updating from upstream

```sh
git fetch upstream --tags
git checkout main && git merge --ff-only upstream/main && git push origin main
git checkout -b minpocket-<release> <release-tag>
git cherry-pick <the MinPocket commits of the current minpocket branch>
```

Then check MinPocket UI with the new `clay.h` (its `meson test`, goldens included), move `minpocket` to the new branch,
and vendor the file into MinPocket UI's `vendor/clay/` (local checkout `../minpocket-ui`) with the commit id in its README.
