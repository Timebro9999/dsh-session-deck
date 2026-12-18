# Changelog

## 0.2.8 — clearer selection, more glass, and closing the activity view can't blank the sidebar

- **Selected conversation is visibly deeper.** The shipped row now paints `13% label colour over the page
  background` (hover 7%, selected hover 15%) instead of the same faint tone as hover; the pinned band,
  pinned-project sub-rows and activity rows mirror the selection with a `.dsd-current` mark that follows the
  shell's `aria-selected`. Mixing toward the theme's / label colour means light themes darken and dark
  themes lighten automatically.
- **More translucent glass.** The sidebar tint dropped from 94% / 92% to **84% light / 80% dark**, so the
  macOS vibrancy blur shows through again while the hue stays the page background.
- **Fixed: closing the activity view could leave the sidebar empty.** `syncListVisibility` cached the cell's
  current inline `display` as its "default"; after a bundle reload a new instance could capture the old
  instance's `none` and restore that forever. The cell is now driven only by the open/closed flag, and that
  flag is shared across live instances (`window.__dshSessionDeckActivity`), so a reload while the view is
  open keeps them in agreement. Disposal also removes the widget and panel headers it created.

## 0.2.7 — keep a little of the glass in the sidebar tint

0.2.6 made the sidebar match the page background exactly, but at 100% opacity — no vibrancy left.
The tint is the page background again, now at **94% light / 92% dark** through a colour-mix with
transparent, so the sidebar still sits within 3–4 levels of the page colour (249,249,247 vs about
245,246,245) while the window's blur shows through. The blue / lavender washes stay off, and dark
mode uses its own 92% tint over the dark `--dsw-alias-bg-base`.

## 0.2.6 — the sidebar is the page background

On macOS the sidebar glass used a hard-wired cool-blue tint with a blue and a lavender wash, so a warm
theme got a cool grey sidebar next to a warm page. The tint is now the active theme's page background
itself (`--dsw-alias-bg-base`) and the coloured washes are off, so both sides measure the same pixel
(249,249,247 on the current light theme). Dark mode uses the same rule and follows the dark page colour
(`body[data-ds-dark-theme]`), so switching appearance keeps the two in step. Measured: at 94% tint the
sidebar was still 3–4 levels darker than the page; only a full tint matches exactly, so the vibrancy blur
no longer shows through — put the tint back in a `color-mix(… N%, transparent)` to trade that back.

Also fixed while verifying live: after a bundle reload the old `<style>` tag stayed in effect (new CSS
never arrived) and the 插件 header stacked up once per loaded instance. `injectStyles` now refreshes a
stale tag and `renderPanelsSection` runs the same newest-wins `hideSiblings` dedupe as 置顶/组件.

## 0.2.5 — the 插件 header no longer disturbs the sidebar

0.2.4 inserted the header as a **sibling of the plugin nav**, inside the React-rendered scroll area. React
reconciles that area by its own children, so the foreign node drifted onto the 工作区 row and the toggle
stopped responding.

The header now lives **inside the nav** — the same place the bell lives inside the header row — and the nav
collapses through a class on itself (`dsd-nav-collapsed`), so nothing is moved and React keeps finding its
own children where it left them. Leftover sibling nodes from 0.2.4 are swept up on the next scan.

## 0.2.4 — the plugin nav rows collapse too

The rows above 工作区 (插件 / 自媒体工作台 / 歸藏设计 … — one per installed panel) now get their own
collapsible **插件** header, the fourth section next to 置顶 / 项目 / 组件. Clicking it hides the whole nav
block (the rows stay in the DOM, only the container is hidden), the state is remembered, and in rail mode
the header stays out of the way.

## 0.2.3 — one owner, decided by the newest instance

Every instance used to keep its own container and hide the siblings it saw, which meant two instances
created from the same bundle load could hide each other — the section headers then vanished altogether
(`heads0of6` on the live probe). Ownership is now a **shared, strictly increasing id** written on
`<html>` (`data-dsh-session-deck-seq`): the highest id wins, every instance computes the same winner, and
a losing instance stands down (and resumes if the winner goes away). Exactly one 置顶/项目/组件 header, one
pinned band and one activity panel stay on screen, and the visible copy is always the newest code.

## 0.2.2 — no duplicated sections after a plugin update

- Compatibility metadata now names DSH `0.2.0-rc.1` (the release the desktop app auto-updated to) as well as
  `0.1.7-rc.2`; the plugin itself was verified running on `0.2.0-rc.1`.

Leaving the desktop app open across a plugin update (or any profile change) could leave the sidebar
"scrambled": the section headers — most visibly 组件 — piled up, one per plugin instance. The shell does
not unload an old client instance when it reloads a bundle, and every instance paints its own copy of the
sidebar furniture; a restart used to be the only cure.

Now every pass picks a winner **structurally**: the instance that is scanning keeps its own container and
hides every other copy of it (the 置顶/项目 band, the activity panel, the 组件 header). Nodes are hidden
rather than removed, because an owner whose node was removed simply inserts a new one — hiding is what
actually converges. If a newer instance marks this one stale, this one stands down instead of fighting.

## 0.2.1 — the pinned area matches the project area, and the data never goes stale

- **Type metric.** The section heads and pinned rows no longer hard-code a font size: they inherit the
  shell's own row metric, exactly like the shipped project rows, so 置顶 and 项目 are the same size in
  every theme.
- **Self-healing reads.** The session/workspace snapshot is cached for half a second and the store
  subscriptions are (re)attached on every read, not only at mount. A plugin that mounted before the
  client services were live used to keep serving an empty snapshot — which is how the activity view could
  show "nothing yet" next to a sidebar full of conversations, and how a running conversation could miss
  its ring.
- **Container takeover.** Section/pinned nodes and the activity panel now carry the same stale marker the
  bell uses: when a newer instance takes over, the older one stands down instead of re-inserting its copy
  (a page can hold instances from earlier bundle loads; the shell does not unload them).

## 0.2.0 — live everywhere, and the running ring

- **One state, every view.** The pinned band and the activity view now resolve each row against the live
  session/workspace stores instead of the snapshot taken when you pinned it: rename a conversation and it
  renames in every view the moment the shell broadcasts it; the same for a project title, a running turn,
  and the project icon. The stored snapshot is only the fallback (and is refreshed with what we resolved).
- **The shell's own running ring.** A conversation that is working shows the same 14px spinner ring the
  project list shows — same geometry, colour and 1.5s period, `prefers-reduced-motion` respected — in the
  pinned band (including the conversations unfolded under a pinned project) and in the activity view,
  instead of the project emoji.

## 0.1.1 — cross-platform copy

- The emoji-panel hint is now platform-aware: macOS (`Control + Command + Space`), Windows (`Win + .`),
  anything else gets the neutral wording. Nothing else in the plugin was platform-specific — it is a
  browser-side DOM overlay, so the same build runs in the macOS, Windows and Linux desktop apps.
- README: an explicit "Platform" line, and a test that fails if a macOS-only shortcut leaks into the
  copy on a non-Mac platform.

## 0.1.0 — first public release

Everything below is the initial release: the plugin was developed against DSH `0.1.7-rc.2` in a live profile.

- **Pinned band (置顶)** — pin conversations *and* projects into one band at the top of the workspace list
  (the built-in pin only orders a conversation inside its own project). Rows are click-to-open,
  `✕` unpins, the header collapses.
- **Activity view (bell)** — a bell at the end of the workspace icon row switches the sidebar to
  "recently used": day groups (today / yesterday / weekday / date), two-line rows with the project name
  and **the beginning of the last answer** as preview, running indicator, click-through that keeps the
  view open.
- **Project icons** — replace a project's folder icon with an emoji, on the sidebar project rows and in
  the directory picker, from a Codex-style picker (recent row, category tabs, grid, reset).
- **Collapsible sections** — 置顶 / 项目 / 组件 headers, each collapsing its own area; the project list is
  hidden by a class on the scroller (the shipped rows are never removed), the widgets section hides only
  the sidebar's foot actions, never the settings/account row.
- No slots, no client services required: the plugin is a pure DOM overlay (`inject: []`), marking every
  node it adds so a reload reclaims its predecessor's leftovers.
- 148 + 7 assertions in `npm test` (fake DOM + fake module loader + fake client services, no dependencies).
