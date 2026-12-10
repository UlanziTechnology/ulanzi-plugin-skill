# Ulanzi Plugin Workflow Reference

## Table Of Contents

- Recommended Layout
- Manifest Checklist
- Protocol V3.1.0 Notes
- Runtime Lifecycle
- Property Inspector
- Architecture Patterns
- First-principles failure modes and the pre-delivery acceptance checklist
- Third-party integration and Property Inspector reliability
- Device coordinate systems and profile generation
- D200X And Encoder Feedback
- AI Agent Protocol
- Icon Requirements
- Banner Requirements
- README And Localization
- Build And Packaging
- Local installation and host acceptance
- Capability boundaries and delivery checklist
- Publishing To UGC
- Reference Code Sources
- Positive Examples

Read `protocol-v3.1-notes.md` for compatibility and source inconsistencies, then `js-plugin-protocol-V3.1.0.md` for exact command payloads, startup arguments, D200X layout schema, AI Agent payloads, data types, UI sizing, and protocol QA. Keep this file as the daily implementation guide.

## Recommended Layout

Simple HTML plugin:

```text
com.ulanzi.example.ulanziPlugin/
├── manifest.json
├── libs/
├── assets/
│   ├── icons/
│   ├── banners/
│   └── actions/
├── plugin/
│   ├── app.html
│   ├── app.js
│   └── actions/
├── property-inspector/
│   └── action/inspector.html
├── README.md
├── README.zh.md
├── en.json
└── zh_CN.json
```

Node plugin:

```text
com.ulanzi.example.ulanziPlugin/
├── manifest.json
├── package.json
├── webpack.config.js
├── dist/app.js
├── plugin/app.js
├── plugin/plugin-common-node/
├── libs/
├── assets/
├── property-inspector/
└── README*.md
```

### Package identity

Keep these identities distinct:

| Field | Purpose | Example |
| --- | --- | --- |
| Folder | Documented package naming format for new plugins | `com.ulanzi.weathercard.ulanziPlugin` |
| Manifest `UUID` | Stable plugin identity: exactly four nonempty segments | `com.example.tools.weathercard` |
| Action `UUID` | Plugin UUID extended with the action identifier | `com.example.tools.weathercard.current` |
| `Name` and localized names | Human-readable labels shown in Studio | `Weather Card` / `天气卡片` |

The protocol's folder convention is separate from the publisher's UUID namespace. Keep existing UUIDs stable during repairs or folder renames so saved actions retain their identity. Check affected paths and rebuild the ZIP after a rename; when an installed copy moves, reload the host and check its inspector paths. A plugin that loads may still depart from documented packaging conventions.

## Manifest Checklist

Required top-level fields:

- `Author`
- `Name`
- `Description`
- `Icon`
- `Version`
- `UUID`
- `Type: "JavaScript"`
- `CodePath`
- `Actions`

Recommended top-level fields:

- `Category`
- `CategoryIcon`
- `Detail` for detailed marketplace setup/usage text (the required `Description` is the short introduction); `URL` for an optional related link
- `Banner` as an array of plugin-relative Banner image paths. Put the primary/first Banner first, for example `["assets/banners/plugin-banner-1.png", "assets/banners/plugin-banner-2.png"]`
- `OS`
- `Software.MinVersion` when host features require a minimum Ulanzi Studio version. Use `"3.3.0"` when requiring V3.1 features; see the compatibility matrix in `protocol-v3.1-notes.md` for earlier features. `Software.MinimumVersion` is deprecated
- `ApplicationsToMonitor` when the host should notify app launch/quit
- `Inspect` for Node remote debugging, for example `--inspect=127.0.0.1:9201`; use unique ports and the host `--nodeRemoteDebug` flag
- `PrivateAPI` only when the plugin intentionally uses private APIs
- `Profiles` when installing profile templates with the plugin
- `InstallToDepsApp` when the plugin must install an additional JavaScript script into a dependent third-party app

Action fields:

- `Name`
- `Icon`
- `UUID`
- `PropertyInspectorPath` when configurable
- `States` with **1–2 entries**, each containing `{ "Name", "Image" }`; state indices are 0 and optionally 1. See [Action state limits](protocol-v3.1-notes.md#action-state-limits).
- `state` when the action has a default state index: integer 0 or 1, referencing an existing `States` entry
- `Tooltip` for action help text
- `SupportedInMultiActions: false` when the action must not be used in multi-actions
- `SupportedInKeyLogicActions` to control availability in action triggers (defaults to true)
- Optional `States[].MultiActionImage` for the multi-action icon; each state must have a nonempty `Name`
- `DisableAutomaticStates: true` when plugin code controls state updates
- `Controllers`, usually `["Keypad"]`, `["Encoder"]`, or both
- `Encoder` layout when using Encoder
- `Devices` only when an action should be device-specific

UUID rules:

- Main service UUID: exactly 4 dot-separated segments, for example `com.ulanzi.ulanzistudio.vmix`.
- Action UUID: more than 4 segments and prefixed by the main UUID, for example `com.ulanzi.ulanzistudio.vmix.switchScene`.
- Folder name: `com.ulanzi.{pluginName}.ulanziPlugin`.

Device targeting:

- Missing or empty `Devices` means all devices.
- Device models documented across the source tables are `D200`, `D200H`, `Dial`, `D200X`, `D100N` (DialMini), and `AU05` (Vibe Key). See the notes for the AU05 filter verification caveat.
- Prefix a model with `~` to exclude it, for example `["~Dial"]`.
- `Controllers` controls whether the action appears for Keypad or Encoder surfaces; if omitted, treat it as Keypad-only.

CodePath rules:

- `.html` main services run in QWebEngineView and receive URL query params.
- `.js` main services run under Node.js 20.12.2 and receive CLI args.
- Startup params include address, port, and language; V3.1 adds host `softwareVersion` (see the notes for the incomplete Node example). Property Inspector also receives uuid, actionid, key, controller, and device.
- The main service must keep a persistent WebSocket connection even when no Property Inspector is visible.

## Protocol V3.1.0 Notes

- V2.0+ recommends `keydown`/`keyup` for button semantics. `run` is equivalent to a simple `keydown` path and is still useful for legacy/simple actions.
- `actionid` is the unique action instance identity. Use `key` for device position and include it in context strings only when helper APIs require it.
- `add` is sent when an action instance is configured or loaded; `setactive` toggles visibility/current-page active state; page switches do not call `clear`; `clear` is for deletion/removal.
- Active state matters: inactive actions should not emit recent display results, and `setSettings`/`getSettings` behavior is constrained for inactive instances.
- New work should not use `paramfromplugin` for setting sync. Use settings APIs for persisted data and send APIs for messages.
- Protocol responses from plugin-to-host requests may include `cmdType` such as `NOTIFY` or `REQUEST`.

## Runtime Lifecycle

Main service:

```js
import UlanziApi from "./plugin-common-node/index.js";

const ud = new UlanziApi();
const actionCache = new Map();

ud.connect("com.ulanzi.ulanzistudio.example");

ud.onAdd((event) => {
  const action = ensureAction(event);
  action.updateSettings(event.param || {});
});

ud.onParamFromApp((event) => {
  ensureAction(event).updateSettings(event.param || {});
});

ud.onKeyDown((event) => {
  ensureAction(event).invoke(event);
});

ud.onKeyUp((event) => {
  ensureAction(event).release?.(event);
});

ud.onDialRotate((event) => {
  ensureAction(event).handleDial?.(event.rotateEvent, event);
});

ud.onSetActive((event) => {
  ensureAction(event).setActive?.(event.active);
});

ud.onClear((event) => {
  for (const item of event.param || []) {
    const context = item.context || ud.encodeContext(item);
    actionCache.get(context)?.destroy?.();
    actionCache.delete(context);
  }
});
```

Property Inspector:

```js
$UD.connect();

$UD.onConnected(() => {
  form = document.querySelector("#property-inspector");
  form.addEventListener("input", Utils.debounce(() => {
    $UD.setSettings(Utils.getFormValue(form));
  }));
  // setSettings does NOT echo back to this panel — pull the saved key values actively.
  $UD.getSettings();
});

// On add/context switch, clear stale values and pull this key's persisted settings.
$UD.onAdd((message) => {
  Utils.setFormValue(message.param || {}, form);
  $UD.getSettings();
});
$UD.onDidReceiveSettings((message) => Utils.setFormValue(message.settings || {}, form));
```

Property Inspector rules:

- Set the page background to transparent.
- Load saved params/settings, render controls, and send settings or transient messages.
- Use `sendToPlugin` for UI-to-main messages that are not persisted.
- Avoid durable business logic; the main service owns long-running state.
- Fit the host's available panel rather than a full browser page. Keep the primary inputs, selection, save action, and status visible; use responsive widths and expandable secondary instructions. Measure the actual viewport when available instead of inventing a universal panel size.
- Render the form immediately with a loading/connection status. Keep useful errors visible if startup arguments, WebSocket connection, settings retrieval, or external requests fail; an empty panel is not an acceptable error state.
- Verify the manifest's `PropertyInspectorPath`, relative scripts/styles, host-supplied startup parameters, connection handshake, restored settings, save acknowledgement, and main-service feedback. Use the supplied host address/port rather than assuming port 3906.
- For a blank panel, distinguish document load failure from script errors, connection failure, and layout clipping. Inspect the installed files, resolved paths and available host logs/console; after a directory rename, verify whether the host still references the old path. Reload once when needed and retest the same action. Treat a cache issue as a hypothesis until the observed result supports it.
- Browser mocks help exercise settings and error states; host acceptance also requires opening the inspector in Studio, saving a value, reselecting the action to verify persistence, and observing the resulting key/dial feedback. Report unavailable checks explicitly.

## Architecture Patterns

Use an action cache when multiple instances can exist. Key by `actionid` unless an SDK requires its encoded context string; raw messages need not have `message.context`.

Use action classes when their lifecycle responsibilities justify them; a small plugin can use functions. Keep action methods conventional: `updateSettings`, `invoke`, `handleDial`, `onState`, `destroy`.

Use a shared client object for external apps or services. The client owns connection state and emits normalized state to actions.

Use a poller for external APIs that do not push state. Emit only when state changes to avoid redundant icon updates.

Use `setSettings/getSettings/didReceiveSettings` for persistent settings that must survive PI destruction. Use `setGlobalSettings/getGlobalSettings/didReceiveGlobalSettings` only for plugin-wide values shared across actions. Use `sendToPlugin/sendToPropertyInspector` for transient data like lists, bootstrap payloads, and status messages.

Use `RandomPort` only for local direct PI-to-main-service communication. Ordinary PI-to-main sync should go through UlanziStudio.

Use host utility commands sparingly:

- `openurl` for browser login or external docs; local plugin-relative URLs are supported with local mode.
- `openview` for modal HTML; the opened page should close itself.
- `selectdialog` for file/folder picking.
- `toast` for lightweight feedback.
- `hotkey` for host-executed shortcuts; macOS may require system permissions.
- `logMessage` for plugin logs, with levels `info`, `debug`, `warn`, and `error`.
- `showAlert` for temporary error display on a key.

## Device coordinate systems and profile generation

When a plugin needs a generated profile (preset) — a board game, a multi-key layout, an automatable workflow — use the coordinate systems below and the profile file format. Validate coordinates against real profiles and confirm the generated layout on the target device before claiming support.

### Coordinate tables (authoritative)

| Device | Layout | Keys | Dials | Key coordinates |
| --- | --- | --- | --- | --- |
| D200 / D200H | 5 cols x 3 rows | 14 | 0 | `0_0..0_2`, `1_0..1_2`, `2_0..2_2`, `3_0..3_2`, `4_0`, `4_1` |
| D200X | 5 cols x 4 rows | 15 | 3 | keys `0_0..0_3`, `1_0..1_3`, `2_0..2_2`, `3_0..3_2`, `4_0`, `4_1`; dials `2_3`, `3_3`, `4_3` |
| Dial (D100) | 3 cols x 3 rows | 8 | 1 | keys `0_0`,`0_1`,`1_0..1_2`,`2_0`,`2_1`; dial `0_2` |
| Vibe Key (AU05 / AU05-X / AU05-B) | 1 col x 3 rows | 3 | 1 | keys `0_0`, `0_1`, `0_2`; dial `0_3` |

Coordinate format is `{col}_{row}`, zero-based. Hard rules:

- `4_2` does not exist on any D200-family device — it is merged into `3_2`. Never emit `4_2`.
- `3_2` is the merged key and the host fixes it to the system action `com.ulanzi.ulanzideck.smallwindow.window` named "背景设置" in real profiles. Do NOT overwrite it with a plugin action; leave it as the background-settings action.
- D200X dials are `2_3`, `3_3`, `4_3` and must live in a `Controllers` entry with `Type: "Encoder"`, never inside `Keypad`. `2_4`/`3_4`/`4_4` do not exist.
- Dial (D100): `2_2` does not exist; `0_2` is the dial.
- Vibe Key has only 3 keys plus 1 dial. Multi-key layouts (e.g. a 5x3 board game) cannot be adapted to it by remapping coordinates. If a plugin declares `Devices: ["D200","D200H","D200X"]` it is intentionally NOT for Vibe Key; when the active device is AU05, an imported D200X profile will not appear — that is a device mismatch, not an import failure. Guide the user to switch to a supported device.

### The 13-cell rule for 5x3 board games

A 5x3 game wants 15 cells, but on D200/D200X only 13 coordinates are both physically independent and free to assign: `4_2` is absent and `3_2` is reserved. Generate **13** game actions plus the reserved `3_2` background-settings action. The game engine's pool is the set of registered instances, so a 13-cell board plays correctly with fewer cells — do not force 15 by overriding `3_2` or inventing `4_2`. Record this reduction in the delivered usage notes.

### Profile file format

A profile is a folder `<GUID>.ulanziProfile/` installed in `ProfilesV2` (Windows: `%APPDATA%\Ulanzi\UlanziDeck\ProfilesV2\`; macOS: `~/Library/Application Support/Ulanzi/UlanziDeck/ProfilesV2/`). Key files:

```text
<GUID>.ulanziProfile/
├── manifest.json                       # Device.Model/UUID, Name, Icon, Pages.Current/Pages, Version "2.0"
├── profileIcon.png
└── Profiles/<pageGUID>/
    ├── manifest.json                   # Controllers[].Type + Actions{coord:{...}}
    └── Images/                         # action icons referenced by ViewParam[].Icon
```

Referencing a plugin action from a profile:

```json
{
  "Action": "com.ulanzi.example.boardgame.cell",
  "ActionID": "<fresh GUID per key>",
  "ActionParam": {},
  "LinkedTitle": true,
  "Name": "游戏格 01",
  "Plugin": {
    "Name": "Board Game Example",
    "UUID": "com.ulanzi.example.boardgame",
    "Version": "1.0.0"
  },
  "State": 0,
  "ViewParam": [{ "Icon": "Images/cell.png", "IconRel": "Images/cell.png", "Text": "" }]
}
```

- `Action` = the plugin's action UUID; `Plugin.UUID` = the plugin's main UUID; `Plugin.Name`/`Version` mirror the plugin manifest. `ActionID` is a new GUID for each key.
- `ActionParam` holds that action's settings. When an action identifies its instance by the host-injected `key` coordinate (e.g. a board game decoding `col_row`), `ActionParam` can stay empty.
- Icons are relative to the page folder (`Images/...`). Generate them from the plugin's existing PNG assets rather than inventing new artwork when the plugin already has suitable state icons.

Packaging: output two archives — a plain standard ZIP, and one whose first bytes are `#Version: 2\n` immediately followed by the ZIP data (no ZIP comment). Both use the `.ulanziProfile.zip` extension. Use `zipfile` with `ZIP_DEFLATED`, UTF-8 flag (`flag_bits |= 0x800`) on entries, and include the root `<GUID>.ulanziProfile/` directory entry.

Import (only when the real desktop is reachable and the user wants it applied): copy the folder into `ProfilesV2`, then point the matching device's `CurrentProfile` in `Config/setting_source.json` to that folder name — back up the whole JSON first and write it back as a single merged object so other plugins' keys survive. Restart Studio to load it. Static checks (JSON validity, coordinates, icons, ZIP testzip) are not on-device validation; after import, ask the user to press the real keys and confirm.

Generate profiles from the device coordinate spec and validate JSON, coordinates, icons, and ZIP integrity before import.

## D200X And Encoder Feedback

D200X feedback requires host 3.0.1+. Use Encoder support when the action naturally responds to dial press/release/rotate or needs D200X feedback.

Manifest:

```json
{
  "Controllers": ["Keypad", "Encoder"],
  "Devices": ["D200", "D200H", "D200X"],
  "Encoder": { "layout": "$UA1" }
}
```

This fragment uses the default D200-series filter. `Controllers` declares the action's supported surfaces; the device list does not imply every model has a dial or the same display. Honor explicit narrower targets and verified hardware constraints. Read [D200X Encoder drag/drop compatibility](protocol-v3.1-notes.md#d200x-encoder-dragdrop-compatibility) before restricting a D200X Encoder action: some host paths reject dial assignment when the filter is narrowed to `D200X` only.

Layout rules:

- D200X layout coordinates are 126 by 140.
- Preset `$UA1` is icon plus title; `$UA2` is text plus title.
- A custom layout path is relative to `manifest.json`.
- Element `key: "icon"` maps to the standard icon, and `key: "title"` maps to the standard title.
- Supported layout elements are `text` and `pixmap`. The protocol documents `bar`, but marks it unavailable because of device limitations.
- Update whole layouts with `setFeedbackLayout`; update specific elements with `setFeedback`.

## First-principles failure modes and the pre-delivery acceptance checklist

Dozens of surface symptoms from long-running plugin projects reduce to eight root causes; the first four come from a core plugin, the next four from production third-party integrations. Diagnose by root cause, not by symptom — patching a symptom without removing its root cause produces another bug in the next iteration.

### Root cause 1 — Contract mismatch (using an API/protocol the host does not implement)

Every host, runtime, and file format has an actual contract; assuming a contract from a *similar* product or from an outdated doc fails silently because unsupported commands are usually dropped, not rejected.

- **Do not import APIs from another host.** Elgato-style `window.$UD`, `cmd:"openurl"`, `textdata`, `setPathIcon` are not guaranteed in Ulanzi Studio. Verify each API against the real host/runtime before building on it; use `app.openExternalUrl()` for URLs, native WS for panel↔main, and `setBaseDataIcon` with base64 for icons.
- **Trust observed behavior over docs when they conflict.** A doc may say `textdata` while the host renders `textData`; a protocol may define `sendToPropertyInspector` while the host does not forward it. Probe the running host with a minimal client and record the result. If plugin→panel WS forwarding is absent, open a local read-only HTTP/JSONP endpoint instead — never keep retrying the dead channel.
- **A config file is not the running app's state.** Writing a third-party app's preference JSON may succeed on disk while the app keeps an in-memory copy and rewrites it on exit. Distinguish "wrote file", "app consumed it", "UI refreshed" and never claim the last from the first.
- **Route/field/envelope details matter.** Host-bound commands often need top-level `uuid`/`key`/`actionid`, business errors may arrive as HTTP 200 with `body.error`, and one host increments both `keydown` and `run` on a single press (drive the state machine from one event only). Verify the exact payload shape with a captured log.

**Guardrail:** before relying on any external contract, run one minimal probe against the real host/runtime and keep a one-line evidence note. Never say "done" for a contract you have not observed working.

### Root cause 2 — Unmanaged state across async/process boundaries

State that is cached, awaited, spawned, or restarted without an owner and an invalidation rule is the source of all "stuck forever", "settings wiped", "works once", and race bugs.

- **Every cache needs an invalidation trigger.** Device lists go stale on hot-plug; SDK paths change when reinstalled; disabled/pending flags (`_busy`, `_starting`) must reset on every exit path including early failures. Cache the source identity (path, URL, device list) and re-resolve when it changes; clear failed results instead of caching them.
- **Whole-document writes must merge first.** `setGlobalSettings` and any "save one field" write replace the entire object. Always merge with the last known full settings before writing, or unrelated keys are silently erased. Never probe a real plugin's settings with a destructive empty write.
- **Async setup must buffer events that arrive during it.** If a key's start is async, a `keyup` or a second press during startup must be queued, not dropped, with a hard watchdog as backstop. Reopen/restart flows must mark the old child retiring and ignore its late `exit`/`close` events so a second action does not write to a dying process.
- **Restarting a transport creates an unreachable window.** Restart the bridge only when its config actually changes; a blind close→listen on every settings push produces ECONNREFUSED that a poller can hit and then cache as a permanent "disconnected". Pollers keep the last known good state during an in-flight check and only declare failure after consecutive timeouts.
- **Long-lived child processes need full lifecycle logs.** Log spawn attempt, pid, each command sent, stderr, and exit for the *success* path too — failure-only logging leaves a blind spot where "process up but window not visible" cannot be diagnosed.

**Guardrail:** for every mutable cross-boundary state, write down its owner, invalidation trigger, and reset-on-failure path. If any is missing, the bug is not fixed.

### Root cause 3 — Verification that does not exercise the real path

A green test proves only what the test exercised. Tests that pre-create directories, use saved files instead of live buffers, or skip the host produce false confidence and catch nothing.

- **Use the exact production input.** If the product sends raw PCM, test with raw PCM — not the WAV that was written to disk (adding a header hides a missing-header bug). If the product runs from a desktop-launched app, test from a clean environment, not a shell that inherits a special PATH.
- **Cover initial conditions, not just units.** Unit tests that mkdir a cache dir will never catch an installer that deletes the cache and forgets to recreate it. Add end-to-end cases starting from "directory absent", "half-download present", "service holding file locks".
- **A probe must never mutate real state.** A one-byte Range probe must attach an `error` listener to the destroyed response — an unhandled delayed error kills the whole process. Read remote ZIP central directories via Range instead of downloading full archives; do not test `setGlobalSettings` against the live plugin.
- **Browser/screenshot tools have their own contracts.** A headless `--window-size=390` still reports a wider `innerWidth` due to a minimum viewport — measure `window.innerWidth` before concluding a layout overflow. Sweep light→dark→light for theme correctness.
- **Mock tests must model timing.** Stub probes need a sleep; long-press cases must rewind the press timestamp. A probe whose anchor lands inside a log string truncates the wrong region — anchor on the code line before the marker.

**Guardrail:** every bug fix ships with a test that fails on the unfixed code through the same path production uses. If you cannot reproduce it in a test, say so and mark the fix unverified.

### Root cause 4 — Missing explicit conversion at process/network/file/UI boundaries

Implicit conversions at boundaries (shell quoting, encoding, scaling, framing) are where correct logic silently produces wrong bytes.

- **Process args are passed literally.** `spawn` does not use a shell: `audio="Device"` sends quotes as part of the device name — pass the bare name. A PATH command like `ffmpeg` has no filesystem path: skip `existsSync` for bare commands and search all call sites when fixing this.
- **Decode network bodies as bytes, not string concatenation.** `body += chunk` breaks multibyte UTF-8 split across TCP reads — collect chunks and `Buffer.concat(...).toString("utf8")`. Restrict localhost JSONP by rejecting foreign `Origin` outright (a `<script>` gets no CORS protection), and cap POST body size.
- **Audio/format contracts need headers and correct options.** ASR expecting `wav` requires a RIFF header on raw PCM; Intel array mics need one channel picked (`pan=mono|c0=c0`) instead of `(L+R)/2` downmix which phase-cancels speech; resample with output options, not dshow input options.
- **UI geometry lives in DIU, not physical pixels.** At 200% scaling `win.ActualWidth` and `GetWindowRect` differ by 2× — measure with DIU. Set process DPI awareness before loading WPF assemblies; use `LayoutTransform` for scaling, `Show`+`Opacity=1` before bring-to-front (animations may not run in `-NonInteractive`), and a fixed corner radius ≈ half height for a true pill. CJK text uses 2 width units per char when truncating to fit; size the label's real MaxWidth, not just the string.

**Guardrail:** at each boundary ask "what is being converted implicitly here?" and make it explicit + asserted.

### Root cause 5 — Silent fail-open to a benign default (state fidelity)

A displayed value is a claim about reality. When the source cannot be read, folding the gap into a plausible "safe" value — idle, default image, empty — produces a confident green that is actually false.

- **Unknown is not idle.** Enumeration must be exhaustive: `planning`/`working`/`pending`/`waiting_for_approval` are running or awaiting-approval states, not idle. Any value outside the known set, or a missing field, must render as an explicit `unknown`/`offline`/`error` state — never reuse the idle/default icon. A missing status is not evidence of inactivity.
- **Transient unreadability keeps the last known-good, not the default.** When a selector or control is temporarily unavailable (e.g. an approval dialog removes the model picker), keep the last successfully read value for that entity; show the default only if the entity was never read. Clear the cache only when the entity actually changes.
- **Labels must not over-claim what was observed.** "本轮已完成" not "待查看" when the plugin only knows `status=completed` and cannot know whether the user read the result. A label that implies unobserved facts is a false claim.
- **Distinguish per-key state, then emit only on change.** Diff each target key's new frame against its last frame and push only the keys that actually changed; a single logical change must not re-broadcast every status key, task key, and knob. A host-side update that looks timely but floods the device queue makes the device side lag — measure emitted update count before blaming the transport.
- **Every async branch needs its own outcome.** An authorization step that exits with the same message for allow, deny, and timeout makes the user re-press with no idea what happened. Branch and word each outcome separately.

**Guardrail:** list the complete state set, including explicit `unknown`/`offline`/`error`. Prove that an unreadable source produces one of those — never idle/default/empty. Verify that one logical change emits only the changed keys.

### Root cause 6 — State not bound to the entity it describes (identity and context leakage)

State read from "the current thing" is only valid for the specific entity it was read from. Without an entity id, values bleed between sessions, tasks, and keys.

- **Bind every piece of state to an entity id.** Session model, approval selection, task status, and key settings belong to a session/task/context id, not to a global "current" slot. Cache per entity, invalidate on entity switch, and never render entity A's cached value while B is active.
- **Respect source priority and show it.** When two state sources exist (for example, an official primary API with a fallback), declare the order explicitly, show which source is currently active, and on disconnect degrade to a visible offline state — do not silently synthesize a plausible value from the fallback. Removing a fallback path must be a deliberate, documented decision with an honest offline display.
- **Re-read after focus/visibility changes.** A client in the background may respond slowly or time out; verify the state after it returns to the foreground rather than trusting the last background read. Async icon/state loads must not block the action itself.

**Guardrail:** for each state field write down its entity id, its source, and its invalidation on switch. If two entities can share a value that should differ, the state is not correctly bound.

### Root cause 7 — Success or liveness judged from a proxy, not the authoritative target

Intermediate signals ("the process exists", "the write returned OK", "the event arrived") are not the outcome the user cares about. Treating a proxy as the result hides the real failure.

- **Liveness uses the authoritative source, not a proxy process.** Background sidecars/CLI helpers sharing an Electron runtime make "a related process exists" a false signal that the app is still running — and block relaunch. Query the application's real run state (OS app state / official status), not the presence of a child process.
- **"Write succeeded" is not "target consumed it".** A system-level text insert may report success while a web page never receives an input event; prefer the target application's own `Paste` command and verify the field actually changed. Keep the clipboard intact when the result cannot be confirmed. (Same family as root cause 1: a config file written is not a running app updated.)
- **"Event arrived" is not "action started".** A `keydown` reaching the plugin while the recording step never begins means an intermediate branch (permission grant) aborted — trace each branch, do not report success from the arrival alone.
- **Provider errors need the exact cause.** `403 requested resource not granted` means a service entitlement is missing; `404 InvalidEndpointOrModel.NotFound` means a wrong model id or region. Map the real error to an actionable, specific fix instead of a generic "check your key".

**Guardrail:** name the authoritative signal for each success/liveness claim and verify that exact signal. A proxy may be a hint, never the evidence for "done".

### Root cause 8 — Visual output treated as a content swap, not a measured, layered, token-derived system

Looking wrong is rarely fixed by swapping one image or one string. Visual correctness has four independent dimensions, each needing measurement and real-host inspection.

- **Measure geometry; never eyeball.** Before shipping text on a key/knob, measure the longest real label's pixel width against the available area and wrap accordingly. Draw icon + text into one image at the actual display size; do not rely on a hidden `title` label or a placeholder image that was never replaced.
- **Check the layer stack before blaming data transfer.** "Image set but not visible" can be a host overlay covering the background (a white page layer in one client) — inspect z-order/overlay layers first. Reduce an overlay that hides the artwork rather than adding more image pushes.
- **A theme is a token set, not a wallpaper.** Derive the whole palette (title/body text, sidebar, input background, selected state) from the image's dominant color and luminance, then measure contrast on both light and dark artwork. Changing only the picture while fonts and backgrounds stay put is an incomplete theme.
- **One consistent icon set.** Plugin, category, action, and state icons share a style: same base color, same corner radius, same selected state, and unified disabled/error colors (e.g. a single gray). Inconsistent new icons are a defect, not a style choice.
- **Verify in the real host window and on the real device.** Browser previews and generated thumbnails do not reproduce host overlays, scaling, or knob rendering; check the actual window screenshot and, where possible, the physical key before calling a visual fix done.

**Guardrail:** for any visual change, state the measured geometry, the layer check, the derived tokens, and the set-consistency check, and record where it was visually verified. "Looks better to me" is not acceptance evidence.

### Recognizing a root cause from its symptom

| Symptom reported | Root cause |
|---|---|
| Unknown/transient state shows as idle/default; device lags though host is timely | 5 — fail-open default / emit fan-out |
| Model or selection wrong after switching session; approval state shows default | 6 — entity/context not bound |
| "Process is up" but app won't relaunch; "insert succeeded" but field unchanged | 7 — proxy mistaken for authoritative target |
| Text clipped, image not visible, theme only half-applied, icons mismatched | 8 — unmeasured visual system |
| Command dropped, field name wrong, HTTP 200 with error, keychain prompt each press | 1 / 2 — contract mismatch / unmanaged state |

## Pre-delivery acceptance checklist (self-check before every handoff)

Print this checklist, tick each item against evidence, and only deliver when all pass. A passing unit suite does not substitute for these checks.

- [ ] **Contract** — every external API/protocol used was observed working against the real host/runtime; no $UD/openurl/textdata assumptions; plugin→panel data has a working channel.
- [ ] **State** — every cache has an invalidation trigger; whole-document writes merge `lastSettings`; async setup buffers keyup/second-press; transport restarts only on real config change.
- [ ] **Verification** — tests use the real input path (raw buffers, clean environment, initial conditions absent); each fix has a test that fails on old code; no destructive probes on live settings.
- [ ] **Boundaries** — spawn args literal; bodies via Buffer.concat; audio headers/options correct; UI geometry in DIU with DPI awareness set.
- [ ] **Observability** — success-path logs present for spawned children and external calls; business errors (HTTP 200 + `body.error`) surfaced with the backend's specific question, never reported as executed.
- [ ] **User copy** — zero jargon (no SDK/ffmpeg/port/debug.log in user-facing text); status wording matches what was actually verified; on-device claims are honest.
- [ ] **Delivery** — installed files match rebuilt source (hash/size check); restart Studio reminder given; uninstall/reinstall path preserves user settings.
- [ ] **State fidelity** — the full state set is enumerated with explicit `unknown`/`offline`/`error`; an unreadable source never renders as idle/default; one logical change emits only the changed keys (measure push count).
- [ ] **Entity binding** — every session/task/key state is keyed by entity id and invalidated on switch; two sources declare priority with a visible active source; background reads are re-verified on foreground.
- [ ] **Authoritative signals** — "done"/"running" claims name and verify the authoritative source (app run state, target field changed, provider error code mapped), not a proxy process or intermediate return.
- [ ] **Visual system** — geometry measured on the longest real label; layer/overlay checked; theme tokens derived + contrast measured; icons share one style set; verified in the real host window / device.

Record any item that cannot be checked (e.g. needs a real device) explicitly as "unverified" rather than silently passing it.

## Third-party integration and Property Inspector reliability

Rules distilled from multi-iteration third-party integration builds. These are recurring failure modes; apply them before shipping any plugin that reads another app's state or persists per-key settings.

### Read another application's config only with verified evidence

When a feature depends on a third-party desktop app's data (app lists, current selection, device inventory):

- **Confirm the official path first.** Check official docs/protocol for a supported API. If none exists, state the limitation before promising real-time behavior; do not imply a live API you have not found. Reverse-engineered config paths, JSON field names, IPC names, and local ports are unstable and version-dependent — label them as such in the README.
- **Verify field names with a real evidence chain before writing.** A wrong field name, including a singular/plural mismatch, makes the feature silently do nothing. Locate the exact field in the app's config structure or documented interface and confirm which one the UI reads, then write it. Do not flip-flop between guesses across iterations; settle it with evidence once.
- **Distinguish three states, and keep feedback honest.** (1) wrote the file, (2) app picked up the change, (3) UI updated live. Writing a config file from an external process often succeeds on disk while the running app keeps its own in-memory state and never refreshes, or overwrites the file on exit. Never report "switched" when only the file write succeeded — say "config written; reopen the app's panel if the UI does not update".
- **Do not present stale config artifacts as live data.** Scanning a config directory counts historical entries, not currently connected devices. If there is no reliable online-device source, do not show a device count at all, or label it explicitly as historical. Prefer omitting a misleading number over inventing a statistic.
- **Offer the honest ceiling.** If true live switching needs a vendor API that is not open, say so plainly, deliver the best achievable behavior (write-to-disk + documented reopen step), and offer to draft a feature request. Do not repeatedly probe CLI pipes / RPC ports hoping for an undocumented shortcut and present it as a solution.

### Property Inspector settings lifecycle

- **`setSettings` does not echo back to the panel that called it.** The SDK pushes `didReceiveSettings` to the *other* side (main service), not to the inspector itself. Therefore the inspector must actively call `getSettings()` on `onConnected` and on `onAdd`/context switch to load the current key's saved values. Relying only on `didReceiveSettings` makes a selection appear to work, then "revert" when the user leaves the key and returns (the panel reloads with an empty value).
- **Scope settings by `context`.** On switch, overwrite the form including clearing fields when the new key has no value; otherwise selections leak between keys. Use a `context`-keyed `localStorage` entry as a fallback for hosts that do not answer `getSettings()`.
- **Cache transient lists and bound every request.** Panel-side app/device lists fetched from the main service need a cache, a timeout, bounded retries, and an explicit failure message — an unanswered request must not leave "loading..." spinning forever. Copying an action to another key re-fires `onAdd`; reuse the cached list and restore the already-selected value instead of re-requesting and hanging.
- **Make asset paths relative and verify them after packaging.** A Property Inspector whose HTML references `libs/js/*.js` / `libs/css/*.css` will silently fail if packaging nests SDK assets one level deeper (`libs/js/js/`, `libs/css/css/`). `$UD` then never initializes and every refresh/request button is dead. After every build, resolve each script/style/`PropertyInspectorPath` reference against the installed directory and assert it exists; test with zero missing references.
- **Explicit styling and layout for the panel.** Do not depend on host/SDK default styles for readability: set high-contrast text on a dark control background, avoid translucent gray status text, and drop unreadable placeholder labels on keys. Align the form as a left label column plus a right field column with matching left edges for selects, buttons, and status. Render immediately with a loading state and keep errors visible.

### General guidance

- If a fix only touches panel scripts or installed files, remind the user to restart Studio (a running host keeps old scripts in memory); verify the installed files actually match the rebuilt source before concluding a fix "did nothing".
- When changing authorship/metadata, change only the real field (e.g. manifest `Author`); SDK license text and dependency notices are not authorship fields.
- Ask about icon sourcing up front for app-integration plugins: official brand assets need a legitimate source and redistribution terms; extracting embedded icons from a host binary is a last resort, not a default promise.

## AI Agent Protocol

Only the plugin main service should subscribe to AI Agent state and context capabilities.

Flow:

Prerequisites: host 3.2.0+; the source currently requires an online AU05 to enable subscriptions. Treat unsupported/unavailable subscriptions as a user-visible unavailable capability.

1. Connect the main service.
2. Send `subscribeAiAgentState` with `agent_ids`, optional `states` and `events`, and `include_raw: false` by default.
3. Receive async `didReceiveAiAgentState` notifications from the host.
4. Query `getAiAgentProjects` or `getAiAgentSessions` only after subscribing to that `agent_id`.
5. Forward relevant status to actions or Property Inspectors through `sendToPropertyInspector` or `sendToPlugin`.
6. Resubscribe after reconnect, because subscriptions last only for the current WebSocket connection.

State values:

- `idle`
- `thinking`
- `working`
- `attention`
- `notification`
- `error`
- `sleeping`
- `sweeping`

Sensitive fields such as raw hook payloads, tool input, cwd, process ids, and pid chains are not forwarded unless `include_raw` is explicitly true. Avoid enabling it unless the user specifically needs raw debugging data.

## Icon Requirements

Create PNG icons at 196x196 pixels:

- Plugin icon
- Category icon
- Action icon
- Each state image

Keep icons centered, high contrast, readable at small size, and matched to the function. Prefer symbolic visual metaphors over long text. Use state pairs for toggles: off/on, disconnected/connected, inactive/active, failed/success.

Choose artwork in this order:

1. For a plugin integrating an application, first inspect supplied assets, the relevant example, and official application resources for the application's icon. For each action, look for that application's corresponding feature/tool icon, including suitable state variants. Reuse recognizable assets where available rather than inventing replacements.
2. Check the asset's source and terms for the intended plugin use and redistribution; retain attribution and notices where required. An installed application or a public download alone does not establish redistribution permission. If reuse is restricted or unclear, use an original functional symbol instead of copying the logo or restricted artwork.
3. For missing or unsuitable assets, design icons around each action's meaning. Keep new icons consistent with the reused set in weight, palette, contrast, and padding; distinguish related actions and states. A plugin with no target application needs its own visual identity.

For original artwork, discover the image-generation/editing tools and relevant skills actually available in the current session and follow their instructions. Choose by available capability rather than agent brand: ChatGPT/Codex, Claude, Gemini, WorkBuddy, and Doubao clients may expose different tools. When an image-generation tool such as `imagegen` is available, use it for artwork that benefits from generation. Otherwise, use available SVG/Canvas drawing and PNG export tools for clear functional symbols, or suitable user-supplied assets. If the environment cannot produce final assets, report that limitation and label any remaining placeholders explicitly. The fallback helper generates development placeholders; replace them before calling the icons finished.

Inspect every selected or created icon at full resolution and at the target key's thumbnail size. Check recognizable meaning, clean edges, padding, background/alpha behavior, consistent style, and distinguishable states. Size validation alone does not establish visual quality. Normalize final assets and verify the plugin, category, action, and state paths in the manifest.

Run these helpers from the skill directory (or resolve their paths from the loaded skill):

Image normalization uses Pillow (`python3 -m pip install Pillow`) or macOS `sips`. Pillow preserves aspect ratio with transparent padding; the `sips` fallback resizes to a square, so use square source artwork there. Image-generation services are optional.

Normalize generated art:

```bash
python3 scripts/icon_tool.py --from draft.png --out assets/icons/pluginIcon.png
```

Generate fallback icon:

```bash
python3 scripts/icon_tool.py --name "OBS Record" --kind record --out assets/actions/record.png
```

## Banner Requirements

Create marketplace/intro Banners under `assets/banners/` when requested or when delivering a publish-ready plugin:

- Use the user's requested size and ratio; 960x640 PNG is a suggested 3:2 default, not a protocol requirement.
- Banner 1 should be icon-led: show the plugin icon prominently, include the plugin name, and communicate the core function at a glance.
- Additional Banners may show the plugin configured on real Ulanzi hardware, configuration UI, or feature states. Prefer one clear key/dial example over cluttering many controls; two Banners are usually enough unless the user asks for a third.
- For hardware Banners, use supplied real device assets when available and compose deterministically. Use D200/D200H only for 3-row key devices. For D200X, combine the D200/D200H key area image with the D200X dial area image when the device is represented as two source images. For Dial/D100-focused plugins, use the full Dial/D100 device image.
- Show the actual runtime key display, not generic placeholder art, when demonstrating the plugin on a device.
- Use `imagegen` for creative bitmap backgrounds or icon-focused hero artwork; use local SVG/canvas/Pillow-style compositing for exact product imagery, device mockups, or text edits that must preserve an existing image.
- Verify final Banner dimensions and visually inspect the result before claiming completion; check that hardware is not cropped into accidental black bars and that any configured key display is readable.

Device asset lookup:

- Check plugin/project-provided images first. If none are provided, use the bundled portable device assets in this skill before searching local Ulanzi Studio resources or generating hardware.
- Bundled device asset root: `assets/devices/` relative to the `ulanzi-plugin` skill directory.
- D200/D200H 3-row key device image: `assets/devices/d200-bg.png`.
- D200X is composed from `assets/devices/d200-bg.png` plus `assets/devices/d200x-dial-area.png`.
- Dial/D100 full device image: `assets/devices/dial-d100.png`. Use this image when a plugin is primarily for Dial/D100 hardware.
- DialMini/D100N image: `assets/devices/dialmini.png`.
- Vibe Key/AU05 image: `assets/devices/au05.png`.
- Use user-supplied newer artwork when needed. Bundled images are licensed only for Ulanzi plugin development and promotion. Include `assets/devices/LICENSE` when redistributing source or modified artwork; the code/documentation MIT license does not cover these images.
- These images are composition resources, not screen-coordinate specifications. D200X geometry does not establish DialMini/AU05 geometry.

## README And Localization

`README.md` and `README.zh.md` should include:

- What the plugin does
- Actions provided
- Setup requirements
- Configuration fields
- Runtime behavior
- Troubleshooting

Language JSON files can include:

```json
{
  "Name": "Plugin Name",
  "Description": "Short marketplace summary",
  "Detail": "Detailed description with setup and configuration steps",
  "Actions": [
    { "Name": "Action Name", "Tooltip": "Action tooltip" }
  ],
  "Localization": {
    "Host": "Host",
    "Port": "Port",
    "Save": "Save"
  }
}
```

Supported localization filenames include `zh_CN.json`, `zh_HK.json`, `en.json`, `ja_JP.json`, `de_DE.json`, `ko_KR.json`, `pt_PT.json`, and `es_ES.json`. For marketplace publishing, localize `Name`, short `Description`, and detailed `Detail` across present language files. Choose the languages required by the audience; eight files are not mandatory.

## Build And Packaging

Run bundled helpers with Python 3.9+, resolving paths from the loaded skill directory. Structure validation and placeholder icon generation need only the standard library.

`validate_plugin.py` checks JavaScript plugin manifests and paths. `--strict-icons` requires 196x196 PNG icons; `--marketplace` also checks `Description`, `Detail`, Banner paths, and corresponding metadata in locale files that exist. It does not require fixed Banner dimensions or all eight locales. Legacy SVG assets and missing state names can fail these delivery checks without proving the older plugin cannot run. The helper does not validate Python plugins or establish application/device compatibility.

All validation modes reject more than two `States` entries and invalid or out-of-range manifest default `state` values. Runtime messages are not checked by this static helper; validate their state indices in the plugin.

If `CodePath` points to source (`plugin/app.js` or `plugin/app.html`), no build may be required.

If `CodePath` points to `dist/`, rebuild after source changes:

```bash
npm install
npm run build
```

Run cheap checks when available:

```bash
node --check plugin/app.js
npm run check
npm run smoke
```

Do not claim a repaired plugin is complete until manifest paths, icons, CodePath, and PI paths validate.

## Local installation and host acceptance

For local plugin creation or repair, deploy proactively when Studio is installed on the target desktop, unless the user requests source/package only. A missing companion application or disconnected device limits runtime testing but need not prevent Studio deployment. When Studio is absent, the desktop is inaccessible from a remote/container environment, or permissions prevent deployment, deliver the package and report the specific limitation.

1. Establish the running host version, automatically detected desktop OS, selected device and actual plugin directory before changing files. Common locations are `~/Library/Application Support/Ulanzi/UlanziDeck/Plugins/` on macOS and `%APPDATA%\Ulanzi\UlanziDeck\Plugins\` on Windows; confirm them from the local installation rather than creating a guessed path. Use the platform-specific development deployment below.
2. Build and validate the complete `.ulanziPlugin` folder with `manifest.json` directly inside it. Inspect the destination entry even if it is a broken link, and check for the same UUID under other folder names. Reuse a link already pointing to this package. Preserve existing independent installations, source changes and settings; before an intentional replacement, back up the entry outside the scanned Plugins directory. Never recursively delete through a directory link. Verify the resolved destination files and version before reporting deployment complete.
3. Reload plugins through a supported host mechanism when available. If the host has not rescanned, normally quit and reopen it within the user's authorized testing scope, preserving ongoing work. Verify that the management page recognizes the expected name, version, and running status.
4. Select the target device and surface, clear the action-list search, and look for the current UI language's plugin/category/action names. If still absent, inspect `Devices`, `Controllers`, manifest action entries, and load errors in that order. A search for the English name may hide a Chinese-localized action.
5. Drag each declared controller type onto an unused matching key or dial slot, preserving existing assignments. Confirm that an instance was actually created; appearing in the list or working on a key does not establish dial assignability. Open its inspector, configure it, save, reselect it, and exercise the key/dial behavior. Check the actual external result and visible success/failure feedback, not just process status. If dial drop fails, inspect `Controllers`, `Encoder.layout`, target surface and device-filter compatibility; consult the D200X notes before broadening filters.
6. Report installation, registration, inspector/settings, runtime result, and hardware verification separately. If hardware is disconnected, distinguish the Studio preview from a physical-device test. Rebuild the final ZIP after any fixes so installed and delivered files agree.

### Platform-specific development deployment

Link the entire package from a stable development workspace into the confirmed Plugins directory, using the documented package folder name as the link name. Resolve absolute paths and quote paths containing spaces. Keep the source outside temporary build directories and outside the installed skill; tell the user that moving or removing it breaks the deployment. Links expose source edits, but generated bundles still need rebuilding and running services may need reloading.

| Desktop platform | Preferred development deployment | Fallback |
| --- | --- | --- |
| macOS | Directory symbolic link: `ln -s "$pluginSource" "$pluginDestination"` | Supported Studio installation mechanism or a complete directory copy if links fail host recognition/access checks. |
| Windows | For a local directory target on a filesystem supporting junctions, PowerShell: `New-Item -ItemType Junction -Path $pluginDestination -Target $pluginSource` | A directory symbolic link when already permitted, otherwise a supported installer or complete directory copy. |

These commands assume the source exists and the destination is absent after inspection; use neither force-overwrite flags nor an extra directory level. On Windows, use native Windows paths, not WSL paths or POSIX `ln`. Symbolic links may require Developer Mode or elevated privileges; use an available fallback rather than changing system policy or requesting elevation solely for linking. See [PowerShell New-Item](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/new-item) for link types and permission requirements. On any other platform, establish Studio support and its actual installation mechanism before deploying; do not infer a plugin path from macOS or Windows conventions.

After linking, verify the link type, resolved target, readable manifest/assets/entrypoints, and Studio registration. Filesystem link creation alone does not prove Studio follows it. If copying is necessary, record that later source changes require recopying. Build release ZIPs from the real package contents so recipients receive files and dependencies rather than a development link.

## Capability boundaries and delivery checklist

State these boundaries honestly; do not promise work the skill cannot verify or perform.

| Tier | Items |
| --- | --- |
| Supported directly | JS plugin full lifecycle (protocol V3.1.0), HTML/Node architecture choice, on-demand examples, implementation + icons + banners + localization, static validation, both ZIP formats, local directory deployment, the install → find → use user steps, profile generation from the coordinate spec and import, guiding real-device key/dial validation and iteration, UGC publishing guidance. |
| Guidance only (never do it for the user) | Downloading/installing Ulanzi Studio, connecting a device, granting OS permissions, installing/authorizing Adobe UXP/CEP/Lua companion extensions, UGC upload (needs the user's authenticated session). |
| Not supported | Python plugin (DaVinci, Jianying) protocol validation — the JS validator does not cover the Python runtime contract; inventing a profile without a real template/spec; proving host or hardware compatibility; any physical check while the device is disconnected (external result, key feel, continuous dial events); AI Agent access when the AU05 is offline. A green status, browser simulation, or static check is never an on-device pass. |

Before reporting a create task complete, confirm each item or state explicitly why it could not be checked:

- [ ] Device was single-chosen, and `Devices` / `Controllers` match it (including the D200-family filter note).
- [ ] An action map existed before coding; each action has a trigger, result, feedback, and acceptance condition.
- [ ] One complete interaction was wired, then the remaining actions added.
- [ ] Icons 196x196 and written via base64; localization and user docs present.
- [ ] `validate_plugin.py` passed; generated bundles rebuilt after source edits.
- [ ] The `.ulanziPlugin` folder itself is the ZIP root.
- [ ] If a profile is included: legal coordinates, 13-cell rule, `3_2` reserved, both ZIP formats, config JSON merged as a whole after backup.
- [ ] Delivery includes the install → find → use steps and distinguishes "deployed" from "user must install".
- [ ] On-device result confirmed by the user; checks that were not done are labeled as such.
- [ ] Capability boundaries were stated; no preview/green-status claim was presented as an on-device pass.

## Publishing To UGC

Public marketplace: [Ulanzi UGC](https://ugc.ulanzistudio.com/). The homepage exposes **Upload Works**; unauthenticated visitors are redirected to sign in. See the [official plugin publishing tutorial](https://bbs.ulanzistudio.com/forum.php?mod=viewthread&tid=464) for the upload workflow.

### Prepare the package

1. Finish relevant build/runtime checks and run `validate_plugin.py <plugin-dir> --strict-icons --marketplace`. Confirm manifest paths, `Description`, `Detail`, `Banner`, `Software.MinVersion`, state labels, and the translations for the languages actually provided.
2. Zip the `.ulanziPlugin` folder itself as the archive root, including its entrypoint, runtime dependencies, configuration pages, icons, and locale files. Keep the package's version consistent with the release being submitted.
3. Prepare a separate cover and at least one Banner for the upload form. Keep uploaded artwork consistent with package metadata and confirm that third-party code and artwork can be redistributed with the required notices.
4. Check the current form's package-size limits and image requirements before uploading. The linked tutorial contradicts itself about cover ratios (1:1 in its resource table, 2:1 later); follow the live form rather than treating either value as universal. The tutorial describes 3:2 Banners, with Banner 01 required and additional Banners optional. A 960x640 Banner is a convenient default when the form accepts it, not a fixed protocol requirement.

### Guide the user through publishing

1. Open [ugc.ulanzistudio.com](https://ugc.ulanzistudio.com/), sign in with the user's account, and choose **Upload Works**. Select the plugin work type if prompted; use this public publishing flow rather than an internal administrator site.
2. Upload the ZIP in **Main work file** and wait for parsing. Review the detected name, author, UUID, version, and action information. Resolve parsing errors before proceeding.
3. Upload the cover and at least **Banner 01**, following the live size/ratio prompts. Additional banners can show settings, device use, or distinct feature states.
4. Review the name, short introduction (`Description`), detailed usage/setup text (`Detail`), and supported language versions. The form can populate these from manifest and language files; verify the imported values instead of assuming they are complete.
5. Resolve the form's **Auto check** findings. Review the package, preview, and publication details together before submitting.
6. Submit when the user has requested publication. Read the actual receipt/status, and tell the user whether it is submitted, under review, approved, or listed according to what the site shows. A completed upload alone is not proof the plugin is public. If the result is unclear, inspect the user's work record before retrying to avoid duplicates.

Page labels and requirements may change. If login prevents inspection, report that limitation and use the official tutorial as guidance without claiming that the authenticated form was verified. The assistant can guide the user without signing in or uploading. When assisting in the browser, use the user's existing authenticated session or let them sign in; keep credentials out of files, logs, and packages.

## Reference Code Sources

When implementation details need examples, use remote Ulanzi reference code by required pattern rather than by the new plugin's name:

1. Start with `examples.md` and select a creative application plugin by integration pattern and runtime. Fetch it with `scripts/fetch_example.py` (relative to the skill directory) only when needed; keep the download in the development workspace. Existing examples may predate V3.1; see their migration and build caveats.
2. Prefer the public SDK demos: `https://github.com/UlanziTechnology/UlanziDeckPlugin-SDK/tree/main/demo`.
3. Use `https://github.com/UlanziTechnology/Plugins-HHY` as an additional pattern source when accessible. The skill must remain usable without that repository.
4. Match examples by architecture or feature: HTML main service, Node/webpack main service, Property Inspector settings sync, external app/API polling, Encoder/D200X feedback, local self-hosted service, packaging metadata, or runtime icon drawing.
5. Treat remote examples as patterns to adapt, not as plugin-name templates. Keep the new plugin's UUIDs, action IDs, names, assets, localization, and package layout internally consistent.

## Debugging Flags

Use these host startup flags during debugging when relevant:

- `--log` enables host and plugin logs.
- `--logLevel=info|debug|warn|error` controls `logMessage` output.
- `--webRemoteDebug` and `--webRemotePort=<port>` enable HTML plugin remote debugging.
- `--nodeRemoteDebug` enables Node plugin remote debugging with manifest `Inspect`.
- `--doubleClick` enables double-click triggering of `run` and `keydown`.

## Positive Examples

Look these up in the remote reference sources above when their pattern is relevant:

- `analogclock`: minimal HTML main service, canvas-generated runtime icon, simple PI param sync.
- `APIRequest`: Node/webpack, HTTP request settings, polling, JSON field parsing, generated text/icon feedback.
- `OBS Web`: shared external WebSocket client, multi-action state sync, Encoder handling.
- `vMix`: clean modern structure with `BaseAction`, action registry, external API client, state poller, smoke tests.
- `windowActions`: modern system integration with action definitions, helper client, transient PI bootstrap messages.
- `timestamp`: self-hosted local service and random port pattern for PI direct connection.
