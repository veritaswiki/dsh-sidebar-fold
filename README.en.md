# dsh-sidebar-fold — Fold DSH sidebar plugin entries

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Node >= 20](https://img.shields.io/badge/node-%3E%3D20-339933.svg)](https://nodejs.org/en/download)
[![DSH 0.2.x](https://img.shields.io/badge/dsh-0.2.x-5A67D8.svg)](#compatibility)
[![npm version](https://img.shields.io/npm/v/dsh-sidebar-fold-native.svg)](https://www.npmjs.com/package/dsh-sidebar-fold-native)

Folds the plugin entries in the DSH sidebar into the **Plugins** row: a small arrow at the right edge opens the group, **the group then folds itself back**, and the settings page decides which entries belong to it and how soon it folds back.

**Presentation only — no plugin is modified.**

> **Maintenance mode (since 0.2.2)**: this repository only fixes host-adaptation problems — DOM changes, breakage or errors caused by a DSH upgrade.
> No new capabilities: no extra fold shapes, no theming, no new configuration keys.
>
> **Migration**: if all you need is "fold the plugin entries away", the upstream [drscrewdriver/dsh-sidebar-fold](https://github.com/drscrewdriver/dsh-sidebar-fold) covers it and serves a wider audience.
> What this repository keeps is three differences: **auto-collapse** (the group folds itself back after a delay), **per-entry switches** (each entry decides on its own whether it joins the group), and **hands off the icon rail** (nothing happens once the sidebar becomes an icon rail).

## What it is

- It turns the official Plugins row into the header row of a foldable group: the arrow at its right edge folds or unfolds the group, while clicking anywhere else on the row still opens the plugins page.
- With nothing kept out of the group, folding leaves only Plugins and More in the sidebar; once opened, the group folds itself back as configured.
- `Settings → Sidebar plugin entries` holds the per-entry switches, the auto-collapse delay, and the three collapse triggers.

**What it does not do**: it does not inject into, rewrite or proxy any plugin, adds no sidebar entry, opens no menu, does not take over the host's pin state or the More menu, and changes no plugin behaviour or data. It does exactly three things — render a small `<style>` block, intercept clicks on the right-most 30px of the Plugins row during the document capture phase, and run one `setTimeout` that performs the auto-collapse.

## Quick start

**A. Through `plugin_manager` (recommended)**

Ask the agent in DSH to install `dsh-sidebar-fold-native`; it calls:

- `action: "install_bundle"`, `target` = an install spec:
  - local clone: `file:/abs/path/to/dsh-sidebar-fold`
  - or the repository: `github:veritaswiki/dsh-sidebar-fold`
- then `action: "set_bundle"` to enable it.

**B. Attach to a profile by hand**

1. Put the repository anywhere (referred to as `/abs/path/to/dsh-sidebar-fold`).
2. Edit the profile's `package.json` (`~/.dsh/profiles/<profile>/package.json`):
   - add `"dsh-sidebar-fold-native": "link:/abs/path/to/dsh-sidebar-fold"` to `dependencies`
   - add `"dsh-sidebar-fold-native"` to the `dsh.profile.bundles` array
3. Install dependencies in the profile directory (DSH also does this on its next start).

It works right after install and starts folded. The npm package is `dsh-sidebar-fold-native` because the unscoped `dsh-sidebar-fold` on npm belongs to another author; the repository keeps its name.

## How it works

**Host interface**: the client bundle (`dsh.client`, web, `immediately`) injects `@deepseek-ai/dsh-client-ui-sidebar` and `@deepseek-ai/dsh-client-ui-settings`; it only reads the entry list (`id` / `order` / `label`) from the `sidebar.panellist` slot, mounts a renderless engine into `shell.overlay`, and mounts one settings page into both `settings.section` and `plugins.bundle.config`. It imports no runtime export of any Harness client package.

**Data**: the fold state, the list of entries kept out of the group and the four behaviour keys are written twice — to Host Config (the profile's Cordis config, the source of truth, shared across ports and browsers) and to `localStorage` (a first-frame flicker guard and read-only fallback).

**UI**: the engine renders a small `<style>` block that hides the group's entry rows according to the `<html data-sf-phase>` phase; the right-most 30px of the Plugins row is intercepted during the document capture phase so it toggles the fold instead of navigating; one `setTimeout` drives the auto-collapse, cleared and re-armed on every pointer or key event.

## Configuration

The Schemastery `Config` in `index.js` (every key is `volatile()`, so hot reloads do not restart the plugin):

| Key | Type | Default | Effect |
| --- | --- | --- | --- |
| `folded` | boolean | `true` | Current fold state; starts folded after install |
| `excluded` | string[] | `[]` | Entry ids kept out of the group; they always stay visible on their own |
| `autoCollapse` | boolean | `true` | When off, an opened group stays open until you fold it by hand |
| `autoCollapseDelayMs` | number | `5000` | Idle milliseconds before folding; `0` disables it |
| `collapseOnEntryClick` | boolean | `true` | Fold immediately after opening an entry in the group |
| `collapseOnPointerLeave` | boolean | `false` | Fold when the pointer leaves the sidebar area |

**Invalid values**: `autoCollapseDelayMs` always goes through `normalizeBehavior()` — a non-number falls back to `5000`; `≤0` becomes `0` (no auto-collapse); anything else is clamped to `1000–30000` and rounded. Non-string items in `excluded` are dropped. A non-boolean `folded` falls back to `true`. Everything is normalised before it is written, so Host Config never stores an out-of-range value.

## Commands and UI

This plugin has **no slash commands**; everything happens in the UI.

| Place | Element | Behaviour |
| --- | --- | --- |
| Plugins row · right-most 30px | chevron ⌄ / › | Folds or unfolds the group; it rotates in step with the group; clicking elsewhere on the row still opens the plugins page |
| Settings dialog, left rail | its own icon | Distinct from the default gear used by general settings |
| Settings → `Sidebar plugin entries` | fold switch | Folds / unfolds; toggles both ways |
| Same section · fold behaviour | auto-collapse, delay, collapse after opening an entry, collapse when the pointer leaves | Four independent switches; turning auto-collapse off disables the delay field |
| Same section · fold behaviour | Restore defaults | Resets the behaviour, the fold state and the entry list; **it takes two clicks** and cancels itself after 3 seconds |
| Same section · entries in the group | one switch per entry + group all / group none | Decides who joins the group; with no other entry in the sidebar it shows one line of text instead of a dead switch |
| Plugin manager · this plugin | the same settings page | Same configuration, same wording as the settings dialog |

## Interaction and motion

Follows the motion grammar of the shared delivery charter, section 2: enter `cubic-bezier(0.23,1,0.32,1)` 110ms, exit `cubic-bezier(0.32,0,0.67,0)` 79ms (= enter × 0.72), only `transform` and `opacity`, no bounce, expressed as `transition` so it can be interrupted.

- **Fold / unfold**: the group's entries fade out and move 4px towards the Plugins row (79ms), and the space is reclaimed only after the fade; unfolding puts the start state down first and then fades in (110ms). The arrow rotates on the same phase and the same curve.
- **Clicking again mid-unfold**: the phase switches straight to the target and the `transition` continues from the current computed value — it never waits for the previous run.
- **Settings switches**: the thumb travel and the track colour flip both take 110ms; the track uses an `opacity` transition on `::before` instead of animating `background-color`.
- **Reduced motion**: `@media (prefers-reduced-motion: reduce)` zeroes every fold and switch transition, yet the states stay distinguishable — an entry is either there or not, the arrow points down or right, the thumb sits left or right.

## Known limitations and failure behaviour

- **It depends on the host's sidebar DOM.** Folding locates rows through the CSS-module suffixes `_root` / `_collapsed` / `_fading` / `_panelList` / `_panelEntry` / `_panelRow` and the row title (`aria-label`); the host exposes no public row DOM/id contract. Since 0.2.1 there is also a `[data-sidebar-scrollport]` marker as the stable wide-content boundary. Changed markup can make folding stop working.
- **Failure is fail-open**: the worst case is that entries stop being hidden (the arrow may disappear too) — nothing throws, clicks are not blocked, no configuration is corrupted. Every read is wrapped in try/catch and falls back to "do not fold".
- **The space is reclaimed in one step**: it is released after the fade ends, so the sidebar does tighten once, but there is never a gap where the content is gone and the rows still occupy space, and it never jumps twice. (The motion grammar forbids animating `height`, so reclaiming size can only be that one step.)
- **No folding in the icon rail**: rows narrower than 80px are neither folded nor intercepted; the rail is already compact.
- **Native More keeps its own pin state**: the fold only affects mounted panel rows, leaves More and its menu usable, and never calls the host's pin callbacks; expanding the group does not restore an entry unpinned through More.
- **Rows are matched by title**: two entries with an identical title fold together (rare).
- **The hot zone overlaps the host's own target**: the right-most 30px is resolved during the document capture phase; a heavily customised theme that changes the row layout may shift it.
- **Auto-collapse only listens to `pointermove` and `keydown`**: a touch-only interaction that produces no pointer movement does not restart the countdown, so the group still folds after the delay. "Pointer left the sidebar" is judged from the sidebar container rectangle, so a theme that resizes that container can skew it.

## Compatibility

| Item | Range / requirement |
| --- | --- |
| DSH | `>=0.2.2-rc.1 <0.3.0` (`engines.dsh`); selectors verified against the 0.2.2-rc series |
| Node | `>=20` |
| Platform | web client only (`dsh.client.platform: "web"`); the host side only uses `@deepseek-ai/schemastery`, shipped with DSH |
| Browser | needs `:has()` and `transition`; `prefers-reduced-motion` is respected |

The adaptation plan for host 0.3.0 and the conditions that end maintenance mode are in [ROADMAP.md](ROADMAP.md).

## Roadmap

See [ROADMAP.md](ROADMAP.md). Version `0.2.2` is a maintenance release: host adaptation and motion convergence only, no new capabilities.

## Uninstall and rollback

- **Uninstall**: `plugin_manager`'s `remove_bundle`, or delete the `dependencies` and `dsh.profile.bundles` entries from the profile's `package.json` and reinstall dependencies.
- **After uninstall**: the injected `<style>` and the `<html data-sf-phase>` marker disappear with the component; the Plugins row becomes a normal row again and every plugin entry shows as before.
- **Roll back to the previous version**: pin the profile dependency back to `0.2.1`. The configuration keys (`folded` / `excluded` / the four behaviour keys) are unchanged, so nothing needs migrating.

## License

MIT © 2026 veritaswiki
