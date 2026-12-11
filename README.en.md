# dsh-companion

> **⚠️ End of maintenance (2026-12-11)**
>
> This repository is no longer maintained: no new features, fixes, or releases. The code and
> past issues remain available for reference only.
>
> To keep using the client, switch to **[dsh-Chat](https://gitee.com/westanke/dsh-Chat)** — one
> Flutter codebase for Android / iOS / HarmonyOS, speaking the same bridge protocol.
>
> - Downloads (primary): <https://gitee.com/westanke/dsh-Chat/releases>
> - GitHub: <https://github.com/westanke/dsh-Chat/releases> ·
>   AtomGit: <https://atomgit.com/westanke163/dsh-Chat/releases>
>
> <img src="assets/notice/dsh-chat-download-qr.png" alt="Scan to download dsh-Chat" width="200">

<p align="center">
  <strong>Your own DeepSeek Harness, on Android.</strong>
</p>

<p align="center">
  <img src="assets/promo-16x9.png" alt="Android native client: chat, settings and files" width="100%">
</p>

<p align="center">
  <a href="./README.md">中文</a> · English
</p>

<p align="center">
  <img alt="Upstream" src="https://img.shields.io/badge/upstream-Hakunm%2Fdsh--android--app-555">
  <img alt="Android" src="https://img.shields.io/badge/Android-8.0%2B-3ddc84">
  <img alt="Jetpack Compose" src="https://img.shields.io/badge/UI-Jetpack_Compose_%2B_Material_3-6750a4">
  <img alt="License" src="https://img.shields.io/badge/license-AGPL--3.0-2da44e">
</p>

## About this repository

This is a **fork** of [Hakunm/dsh-android-app](https://github.com/Hakunm/dsh-android-app), continuing
development on top of upstream `v1.0.0`. The full upstream commit history is preserved, so provenance
is traceable commit by commit.

- **Based on**: upstream [Hakunm/dsh-android-app](https://github.com/Hakunm/dsh-android-app)
  (native Android client, Jetpack Compose + Material 3).
- **Why it exists**: upstream's connection model only supports "one computer = one address", which
  falls short in real mobile use. See the next section.
- **License**: upstream is released under **AGPL-3.0**; this fork keeps the same license
  (see [LICENSE](./LICENSE)). Upstream copyright notices, [NOTICE](./NOTICE) and
  [THIRD_PARTY_LICENSES](./THIRD_PARTY_LICENSES) are preserved unchanged.
- **What changed, why, and what was tested**: see [the development log](./docs/project/CHANGELOG-DEV.md).

## The problem this fork solves

Four problems surfaced in daily use. They look unrelated, but they share **one root cause**:
the old model welded "one computer" and "one address" into the same thing. Its data model was only:

```kotlin
data class StoredConnection(val endpoint: String, val token: String)
class DshClient(endpoint: String, private val token: String? = null)
```

`endpoint` is a **single string**. Consequently:

| What the user hit | The actual root cause |
|---|---|
| Only one path could be added | The model has exactly one `endpoint` slot |
| Cannot pair when already away from home | A pairing code must be generated on the computer — but you are no longer next to it |
| LAN / virtual net / WAN cannot coexist | Same: only one address slot |
| Files mentioned in a session cannot be opened | Absolute paths in session events are never matched against authorized roots |

### On the "away from home" scenario

This one deserves its own note, because it overturns an assumption in upstream. Upstream connects via a
**one-time pairing code** generated in the WebUI on the computer and then typed into the phone. That
flow assumes **you and the computer are together**.

The real scenario is the opposite: **you are already out, the computer is at home, and you cannot see
its screen**. "Go generate a pairing code on the computer" is then not inconvenient — it is impossible.
QR scanning has the same flaw: you cannot scan a screen you cannot see.

So this fork makes **configuration import** the primary path:

```
Generate one line of text on the computer → send it to yourself (WeChat / email / private note)
→ paste it into the app once you are out
```

No computer nearby, no camera. The pairing code is kept as a **secondary** entry (it is genuinely
faster when you *are* sitting at the computer), and the UI states that precondition explicitly.

## What this fork changes

### 1. One computer, many addresses

The connection layer is remodeled (`data/ConnectionModels.kt`):

```
Host          one computer: name, credential, N endpoints, last working endpoint
 ├─ Endpoint     one reachable address: label, baseUrl, kind, probe history
 └─ Credential   attached to the computer, not to an address
```

**This requires no server-side change at all.** DSH's `devices` table is
`id, name, token_hash, scopes_json, created_at, last_seen_at, revoked_at` — it **has no address
column**. A device token is inherently host-level and valid on any address. Multi-address was always
something the client could do; it simply had not been done.

On launch the app probes **all** endpoints of that computer concurrently (each with its own 1.5s
timeout), ranks them by latency with "LAN wins if close enough", and falls back automatically.
Also, **the app always lands on the connect page first**: a successful automatic reconnect does not take
you straight into the app; a user action (Enter app / import a configuration string / pair) lets you through.

### 2. Configuration import instead of QR scanning

`ConnectionShare.kt` defines the wire format `DSH1:<Base64URL(JSON)>`. Decoding tolerates real paste
conditions: newlines and zero-width characters inserted by WeChat, surrounding label text
(`Pixel 9 config: DSH1:xxx`), missing `=` padding, both standard and URL-safe Base64 alphabets, and
punctuation glued to the end. The generator is `tools/emit-config.mjs`.

### 3. Address diagnostics

When no address works, the app no longer just says "connection failed" — it lists each endpoint's result:

```
LAN        192.168.1.126:3090   Unreachable — timeout after 1500ms
Virtual    100.64.250.1:3090    Reachable · 38 ms
```

Previously the user had to guess which address to type. Now they can see.

### 4. Disconnect no longer erases the credential

Upstream tied "disconnect" and "delete token" to one button, so a network hiccup or a mistap forced a
fresh pairing — which in turn requires you to be next to the computer. Now `disconnect` only
disconnects; deleting a computer is a separate action (`removeHost`).

### 5. Automatic migration from the old format

Saved addresses and the device token are migrated into the new `Host` structure on first launch, with no
re-pairing. Migration is idempotent, and old tokens are decrypted with the **legacy Keystore alias**
before being carried over.

### 6. Plugin inventory page

A new "Plugins" tab shows what is installed on the machine, **which version is actually running**, and
whether anything is in a bad state.

This one **does require a server-side change**: `dsh-remote-bridge` (then named `dsh-workspace`)'s `/api/v1` had 10 endpoints
(`healthz` / `pairings/exchange` / `devices/self` / `roots` / `trash` / `chat/sessions` /
`chat/workspaces` / `chat/agent-presets` / `settings/models` / `settings/providers`), **none related to
plugins**, so `GET /api/v1/settings/plugins` was added to the plugin first.

It distinguishes four states, two of which can only be derived by comparing two sources
(`dependencies` = what is installed, `dsh.profile.bundles` = what is actually loaded):

| State | Meaning |
|---|---|
| `loaded` | Declared and present on disk |
| `runtime-provided` | An official package shipped with the DSH runtime (not in the profile's `node_modules`) — **normal** |
| `installed-not-loaded` | Installed but not enabled |
| `declared-missing` | A non-official package declared for loading but missing — usually means startup trouble |

The gap between "installed" and "running" is exactly the point — on the reference machine it revealed
that `dsh-hyperframes` and `dsh-remotion` are installed but not enabled.

> **DSH 0.2.x compatibility**: this fork also carries the upstream fix for an enum-contract mismatch.
> DSH 0.2.x no longer returns `trust` on `AgentPreset`, while the client's strict decoder requires it,
> so the Agent preset picker failed entirely with
> `Field 'trust' is required ... missing at path: $.items[0]`. The fix adds defaults to optional
> fields so a single missing field can no longer break the whole list.
>
> **Three-way version table (added 2026-10-20)**: this app reaches the DSH kernel **only through**
> `dsh-remote-bridge` (≥ 2.4.1) and never connects to the kernel directly. The verified combination is
> "App v2.2.46 ↔ bridge 2.4.3 ↔ DSH 0.2.0-rc.2 / 0.2.1-rc.2" — all 10 host-service `inject` entries of
> the bridge still exist with unchanged signatures on 0.2.1-rc.2 (see
> `dsh-remote-bridge/docs/project/DSH-0.2.1-ADAPTATION.md`). The kernel's new
> `session/working-directory/{get,set}` belongs to the **SDK profile**, which the bridge does not pass
> through yet, so this app remains **read-only** for a session's working directory (it can display it
> and use it as the `@` completion base, but cannot switch it inside a session).

### 7. Configurable send behaviour: queue vs. steer (v1.3.0)

What happens when you press send during a run used to be hard-coded. The settings page now offers radio
options, and while a run is active the send key shows the current default (`Enter=queue` / `Enter=steer`),
so you do not have to go back to settings to check.

The same release fixed a worse problem: **the agent could not send messages at all while running**. The
old code disabled the send key with a global `busy` flag that **any background refresh** would set — so
"cannot send while running" became "cannot send, ever". Files mentioned in a session also became openable
in this release.

### 8. Session images visible + messages copyable + links tappable + send image/file (v1.4.0)

"Images in a session are invisible" was **two problems stacked**; fixing either alone changed nothing:

1. an image-only message (no text) was judged an **empty message** and dropped entirely;
2. historical images are only an `attachmentId` **reference** in the event stream; the bytes need a
   separate request.

Messages are now copyable, links tappable, and the composer can send images and files (images inline as
base64, files exchanged for a receipt first). Attachment size is rejected **before sending**
(8 MiB images / 24 MiB files) with advice you can actually follow ("compress it and try again") rather
than a bare "file too large".

### 9. Native rendering of dsh-ui interactive cards (v1.5.0)

In the web UI the JSON inside a `dsh-ui` fence renders as real components. The app drew the fence as a
code block, so users saw a lump of **raw JSON** — the most concrete consequence being that **a
multiple-choice question the assistant raised on the web was impossible to answer on the phone**.

22 component types (card / table / list / button / option / progress / timeline …) now render natively.
A choice button in a card is equivalent to typing that line and sending it, through the same message path.

### 10. Session files listed at the end of the message stream (v1.6.0)

Matching the web UI: after a turn finishes, files produced by the session are listed automatically at the
end of the stream (count shown, collapsible, tap to view). The toolbar folder icon **stays**; the two do
not conflict.

Paths inside `bash` commands are deliberately **not** parsed — most of them are search scopes, variables,
or text that was merely `echo`ed, and **a false listing is worse than a missing one** (tapping a path that
will not open makes users think the feature is broken).

### 11. dsh-ui diagnostics switch (v1.7.0)

A new switch in the settings **Debug** group (off by default). When on, each assistant message shows a
grey line explaining why the card did not render: one result per stage —
**fence detection → JSON parsing → node dispatch** — tap to expand, long-press to copy.

"Fence not recognised", "JSON broken" and "unknown node type" all looked identical on screen, and in an
environment with no usable device that left guessing as the only option.

### 12. Failed sends no longer swallow text + attachment failures state the cause (v1.8.0)

- **Failed sends no longer swallow your text**: the body is put back into the input box. Previously only
  attachments came back and the text was gone — you typed a long message, the send failed, and the box
  was empty with nothing recoverable.
- **Attachment failures show the real cause**: 401 expired authorization / 403 missing `files.read` /
  404 the attachment is really gone are distinguished, instead of always saying "image unavailable (may
  have been cleaned up)". Authorization failures are retryable — previously one failure was remembered
  forever, so re-pairing could not heal it.

### 13. Long-press selects text + preview by file type (v1.9.0)

**Gesture split**: long-press is reserved for **text selection**, and copying a whole message moved to
**double-tap**. Long-press used to be consumed by "copy whole message", so the selection handles never
appeared and users could only copy the entire block. A one-time dismissible hint at the top of the message
stream explains the change.

**Preview by type**: `.md` renders as Markdown, `.html` goes through structural extraction
(headings / paragraphs / lists / quotes / code / links, with `<script>` and `<style>` **discarded
entirely**). WebView is deliberately **not** used — that would hand execution rights to any file that
happens to appear in a session.

### 14. The 2.0–2.2 line: the WebView chat page, and aligning the native one

Since 2.0.0 the session detail page has a second implementation — a **WebView** one (`assets/chat.html`,
letting the browser do Markdown and card rendering) — coexisting with the native Compose page and toggled
in Settings under "Chat page implementation" (**native stays the default**; it is the real-device-verified asset).
From 2.2.15 on, that web presentation was ported back into native. The main changes in this line up to 2.2.20:

- **The connect page is the entrance, not a fallback**: the app always lands there first (a process-level
  latch, `connectGate`, opened only by an explicit user action); even a successful cold-start
  reconnect stays on that page. **Import configuration** and **manual pairing** are both **collapsed** by
  default and open one at a time — you never get two forms at once.
- **Composer rebuilt to match the web page**: a single-row pill (`+` · input · send), with model / agent /
  permission mode / steer moved into a `⋯` menu in the top bar and attachments folded into `+`;
  **the input grows with its content** (44–120dp; it used to be a fixed 34dp, so the second line was clipped).
- **The thinking bar sits on one line above the composer**: during streaming it shows only the current
  reasoning, tail-truncated with an ellipsis; with no reasoning the bar is not rendered at all (zero height).
  Reasoning is no longer shown in history.
- **Tool calls read as action phrases** ("Ran code, Modified file") and **consecutive calls collapse into
  one row**; previously one call per row, so a busy turn filled the whole screen.
- **Context injections are hidden by default**: the run context / time context / background-task notices the
  system injects each turn are not displayed unless you turn them on in Settings.
- **Model providers became their own "Models" page** instead of a block inside Settings, which shrank from
  697 to 297 lines.
- **The settings switches share one shape and take effect immediately**: the three switches (Use the web
  chat page / Show context injections / dsh-ui card diagnostics) now use one `SwitchRow` and live in
  `HarnessState`. They used to read `SharedPreferences` directly — not Compose state — so a tap
  appeared to do nothing until you tapped something else.
- **Session deliverables come straight from a kernel event**: the footer and the toolbar folder sheet both
  read `deliverables/presented` (fired by the `present` tool, carrying an absolute path and a
  human-written description). Only three event types used to be recognised, so anything an agent delivered
  was invisible; both places now share one `sessionFileList()` and cannot drift apart.

Per-release rationale and the bugs behind it live in the version comments in `app/build.gradle.kts` and in
`docs/project/CHANGELOG-DEV.md`; the "not yet ported" list is in `docs/project/webview-port-todo.md`.

## Building

```bash
scripts/build.sh                            # defaults to assembleDebug
scripts/build.sh assembleRelease            # release package
scripts/build.sh :app:testDebugUnitTest     # unit tests
```

`scripts/build.sh` is not redundant wrapping. It exists for three concrete reasons:

1. **It bypasses a silent hang in the Gradle wrapper.** `distributionUrl` points at
   `services.gradle.org`, which is unreachable on some networks, and the wrapper **does not fail — it
   hangs** (measured: 0.3% CPU, no network connections, no daemon log, no output for over ten minutes).
   The script invokes the locally cached Gradle binary directly.
2. **Dependency mirroring.** `maven.google.com` may be unreachable; `scripts/init-mirrors.gradle`
   redirects to a mirror. Note it is the **project-local** copy: the toolchain one adds project-level
   repositories and collides with this project's `RepositoriesMode.FAIL_ON_PROJECT_REPOS`, failing the build.
3. **Serialization.** Gradle is mutually exclusive per project directory; the script uses `flock` so
   concurrent invocations do not fight over the lock.

## Download and install

Download from Releases. **Gitee is the primary host (shipped there first)**; AtomGit is the
in-China code mirror, and GitHub is an auto-synced mirror (pulled from Gitee every 3 hours,
so its Release assets may lag slightly):

- Gitee (recommended, fastest in mainland China): <https://gitee.com/westanke/dsh-companion/releases/latest>
- GitHub (mirror): <https://github.com/westanke/dsh-companion/releases/latest>
- AtomGit (code mirror only, no Release assets): <https://atomgit.com/westanke163/dsh-companion>

```text
DSH伴侣-companion-v2.2.74.apk
```

Requirements:

- Android 8.0 (API 26) or newer
- A running DeepSeek Harness WebUI
- `dsh-remote-bridge` **≥ 2.3.7** installed in the WebUI (formerly `dsh-workspace`; 2.0.0 / 2.0.1 are
  seriously broken: image reads fail entirely and the plugin cannot activate; **approval and question
  cards need 2.3.7+** — older versions show none of them on the phone. **Automatic gap resync, the
  subscription baseline, live deliverable cards and single-meaning `seq` need 2.3.8+** (missing them
  breaks nothing — you just do not get those features)
- At least one authorized root added in the plugin, with remote access enabled
- The phone can reach the IP, domain, and port configured in the plugin

**Signing status (important): since `v2.2.25` the APK is signed with a regenerated release certificate
(`CN=DSH Pocket Client`, same subject as the original).** The original certificate's **password has been
lost** (checked on this machine, in the repo, in CI and in session memory), so the current key is newly
generated: the subject was kept identical on purpose, but it is **not the old key**. A few consequences:

- **`v1.9.0` and earlier cannot be upgraded in place**: different signature, so uninstall first
  (which clears saved connections) and then pair again or paste a configuration string.
- **`v2.2.25` and later upgrade in place** (same certificate).
- **⚠️ The package name changes in `v2.2.41`** (`io.github.hakunm.deepseekharness` →
  `io.github.westanke.dshcompanion`): the app name changes to **DSH Companion** at the same time,
  to avoid the "DeepSeek" trademark. **A new `applicationId` means a different app** —
  `v2.2.40` and earlier **cannot be upgraded in place; uninstall first** (which also clears saved
  connections, so pair again). See [changelog v2.2.41](./docs/project/CHANGELOG-DEV.md) for why.
- The certificate also differs from upstream's original APK (`CN=Hakunm`), so switching from an upstream
  build requires an uninstall too.

Release history: `v1.1.0` / `v1.2.0` / `v1.4.0` / `v1.9.0` are tagged; `v1.5.0`–`v1.8.0` are not tagged
separately — their features shipped together in `v1.9.0`. The `v2.0.0`–`v2.2.19` line has no tags; from `v2.2.20`
onward tags are kept across Gitee / AtomGit / GitHub (GitHub is an auto-synced mirror); artifacts are on the Releases page.

## Screenshots

<!-- All screenshots re-taken on a real vivo V2080A (Android 11) on 2026-10-31, matching the
     current build. The previous set was shot on 2026-10-08, before the team panel, sub-session
     drill-in, the ⋯ menu consolidation and the provider-grouped model sheet — it no longer
     matched. It was kept back then only because no Android device was on hand; now it is fixed. -->
<p align="center">
  <img src="./assets/screenshots/connect.jpg" width="47%" alt="Connect screen: saved machines with LAN and virtual-network endpoints">
  <img src="./assets/screenshots/chat-demo.jpg" width="47%" alt="Session: Markdown, code blocks and deliverable cards">
</p>
<p align="center">
  <img src="./assets/screenshots/workspace-create.jpg" width="47%" alt="New session: workspace, agent mode and permission mode">
  <img src="./assets/screenshots/file-browser.jpg" width="47%" alt="Authorized-root file browser with create, upload and purge">
</p>
<p align="center">
  <img src="./assets/screenshots/file-editor.jpg" width="47%" alt="Text editor with line numbers, search and zoom">
  <img src="./assets/screenshots/model-providers.jpg" width="47%" alt="Model providers: configured and unconfigured at a glance">
</p>
<p align="center">
  <img src="./assets/screenshots/plugins.jpg" width="47%" alt="Plugins: load state and pending items for this profile">
</p>

## Connect to DSH

### On the server

1. Open **Workspace settings** for `dsh-remote-bridge` (formerly `dsh-workspace`) in DSH WebUI.
2. Add at least one authorized root.
3. Enter the bind IP and port under **Remote access**, then save the listener settings.
4. Select **Enable and create pairing** to receive a ten-minute one-time code.

### On the phone

The app opens on the **connect page**, which lists saved computers plus two entries that are **collapsed**
by default (tapping one opens it and closes the other, so both forms are never on screen at once):

1. **Import configuration from the computer** (primary path): paste the configuration string — this is the
   only route that works when you are already out and cannot see the computer's screen.
2. **Manual pairing**: enter the server address (for example `http://192.168.1.20:3090` or
   `https://dsh.example.com`), the pairing code and a device name, then select **Pair and connect**.
   Faster when you are sitting at the computer.

> **Never include a `/dsh-workspace-api` prefix in the address.** Port `3090` is the plugin's remote
> listener and its routes sit at the root; `/dsh-workspace-api` is DSH Web's mount path on `3080`, which
> binds loopback only and is unreachable from the phone. The plugin has been renamed `dsh-remote-bridge`,
> but the mount prefix keeps its historical name (hard-coded), so it is not a typo — and
> `/dsh-remote-bridge-api` does not exist either.

The device token is stored using Android Keystore-backed encrypted storage. Disconnecting only drops the
connection; the token stays until you delete the computer, and the app restores the connection after a
restart. Revoking the device in DSH WebUI invalidates it immediately.

> **Tokens do not expire on their own.** DSH's `devices` table has no expiry column, so once a
> configuration string is issued it stays valid until the device is revoked. Send it only to yourself,
> and if you suspect a leak, revoke that device on the computer
> (`curl -X DELETE http://127.0.0.1:3090/manage/devices/<id>`) instead of hoping it is unreadable.

## Chat and task control

- View authorized DSH sessions and live run state.
- Stream assistant text; reasoning shows on the single line above the composer, and everything reconciles
  with server history on completion.
- Render Markdown headings, lists, quotes, code blocks, and tables.
- Tool calls read as action phrases ("Ran code, Modified file"); a consecutive run collapses into one row
  that you can expand to see each call.
- Render the assistant's `dsh-ui` interactive cards natively (card / table / list / button / option /
  progress / timeline …); tapping a choice in a card is equivalent to sending it.
- Send messages, steer a running task, or cancel it.
- Send images and files (the `+` menu in the composer); whether a send during a run queues or steers is
  chosen in the `⋯` menu or Settings.
- Follow DSH TODO progress and the currently active item.
- Type `/` to browse and run host-provided slash commands; a `/skill-name` that is **not** a command is
  sent to the model verbatim, as the official UI does, and the host injects the skill body. Earlier
  versions treated any leading `/` as a command, so skills could not be invoked at all.
- **Answer the agent's questions**: when it asks mid-run the card appears right there — question,
  supporting detail, and each option's own description rendered separately; `multiSelect` decides
  single vs multiple choice, and a question with no options gets a free-text field. The card turns into
  "answered" once submitted. The desktop UI can answer the same question at the same time; **whichever
  answers first wins**. Requires `dsh-remote-bridge >= 2.2.2` on the computer.
- Switch between Read only, Workspace write, and Full access in the `⋯` menu. Full access asks for
  confirmation again.
- Review redacted approval details and choose Allow once or Deny.
- **Expand a tool call to see the details**: full input, output, success or failure, and duration. There
  is no terminal on a phone, so this is the only way to diagnose a run after the fact.
- **Preview images and PDFs** (both in the file browser and in session attachments): pinch to zoom, drag
  to pan, and page through a PDF.
- Select a model and reasoning effort in the `⋯` menu. Empty sessions can also select an Agent before
  the first message.
- The input grows with its content (44–120dp, roughly one to six lines).
- Double-tap to copy a whole message, long-press to select a fragment, and tap links.
- Files an agent delivered (via the `present` tool) are listed at the end of the message stream; tap one
  to read it. The toolbar folder button lists the same set.

## Workspaces and sessions

New sessions may use a workspace already registered in DSH WebUI. You may also pick an existing directory from an authorized root and register it as a new DSH workspace.

Workspace management includes listing, renaming, and removing registrations. Removing a registration does not delete its directory, files, or session logs.

Each session menu provides:

- **Rename** to change its DSH WebUI title.
- **Fork** to create a child session with the existing history, working directory, and model configuration.
- **Archive** to hide it from the default list while preserving its server log.

The app only shows workspaces and sessions whose working directory is inside a root granted to the device. Server absolute paths are not exposed through the public API.

## File management

- Lazy browsing of authorized roots and directories.
- Create folders/files, upload, download, and replace.
- Rename, move, and send entries to plugin trash.
- View and restore trash items without overwriting path conflicts.
- Edit UTF-8 text with synchronized line numbers.
- Switch between Markdown source and rendered preview.
- Zoom source and preview from `75%-250%` using controls or pinch gestures.
- Detect external changes with ETags and refuse silent overwrites.
- Treat binary files as metadata/download/replace only.

The app cannot add server roots or permanently purge plugin trash. Those high-privilege operations remain available only in the server's local DSH WebUI.

## Model providers

With `settings.read`, the app can view effective provider configuration, models, and whether credentials are present. API key values are never returned by the server.

With `settings.write`, it can also:

- edit provider names, Base URLs, protocols, models, and reasoning settings;
- write or clear provider credentials;
- discover models from compatible services;
- create fully custom DSH providers and model routes.

## Permissions

The server controls which features are available:

| Scope | App access |
| --- | --- |
| `chat.read` | Workspaces, sessions, messages, TODOs, commands, and approvals |
| `chat.write` | Manage workspaces/sessions, send, configure, run commands, and decide approvals |
| `files.read` | Browse, preview, download, and view trash |
| `files.write` | Create, edit, upload, move, and rename |
| `files.delete` | Move files or directories to plugin trash |
| `settings.read` | Provider and model configuration |
| `settings.write` | Provider changes, custom providers, and credential writes |

Every device also needs explicit root grants. A server administrator can change scopes, update root grants, or revoke the device at any time.

## HTTP warning

Both `http://` and `https://` are supported. Plain HTTP sends device tokens, chat, and file content in clear text. It is suitable only for a trusted LAN, VPN, or temporary test.

Use HTTPS through Caddy/Nginx, Tailscale/WireGuard, another VPN, or a trusted tunnel on public or untrusted networks. Do not share pairing codes, device tokens, or APK signing material.

## Privacy

- No advertising or third-party analytics SDKs.
- Device tokens use Android Keystore-backed encrypted storage.
- Provider secrets are written to the DSH credential store and never read back into the app.
- Chat and file data is sent only to the DSH address configured by the user.
- **Generated-content notice**: per Art. 4 of China's *Measures for Labelling AI-Generated Synthetic
  Content*, a persistent notice ("内容由 AI 生成，请甄别后使用") sits above the chat composer.
  You configure the model yourself and generation happens on your own DSH server; this app does not
  provide an AI generation service and sends nothing to any third party.

## Troubleshooting

**No workspace is available when creating a session**

Switch to **New workspace** and select a directory from an authorized root, or register a workspace in DSH WebUI first.

**Some actions are disabled**

The device lacks the required scope. Update it from the plugin's **Devices** page.

**The app cannot connect**

Confirm remote access is enabled, the firewall/security group allows the port, and the address is reachable from the phone. Do not enter the server's own `127.0.0.1` address.

**A session appears stuck**

Check the conversation for an approval panel. Operations that require permission are not approved in the background.

**A save reports a conflict**

Another process changed the server file. Reload, merge the desired content, and save again.

## Known limitations

**A systematic on-device UI pass has not been done yet.** Unit tests and the build artifacts are green, but
these have not been verified item by item on real hardware:

- the boundary between long-press selection and double-tap copy — the conflict with scrolling
  (a double-tap misfire while scrolling) needs a real device to judge;
- layout quality and button hit areas for the `dsh-ui` cards;
- layout quality of the structured HTML preview (styling is discarded; only structure is kept);
- where the composer's `⋯` menu lands on narrow screens and across input methods.

To be clear: the many fixes after 2.0 **were driven by real-device reports and screenshots** (see the
per-release comments in `app/build.gradle.kts`), but that is "fix what someone hit", not a systematic
on-device pass. The interface layer (pairing, connection, sessions, files, plugin inventory, session
deliverables) was exercised end to end against a local DSH WebUI during development.

### 15. Hardening pass: session-page comfort, file cards and reliability (since v2.2.42)

> This batch shipped in v2.2.42. What follows is what a user
> can actually notice.

- **Messages read better**: code blocks gain language labels, a copy button and highlighting;
  thinking / tool / context rows collapse into one group with a **duration summary**; each message
  carries a timestamp (clock time today, date for older ones). Long-press text selection is untouched —
  the new entry points deliberately avoid the long-press gesture.
- **Images open and save to your gallery**; files in the session file panel can be downloaded.
- **Failures can be retried**: a "Retry" button appears next to the error row (not shown for failures
  where retrying is pointless, such as a signed-out account).
- **Fork from a specific message**: each user message offers "Fork here", which creates and switches to
  a new session behind a confirmation dialog.
- **Archived sessions are visible**: the panel can switch to "Archived". **Restoring is not supported** —
  do it from the desktop WebUI: whether the kernel exposes an un-archive call cannot be confirmed from
  the client side, so we do not ship a button that might not work.
- **File cards are live**: a file the agent explicitly presents shows up in the session file panel
  **immediately**, instead of waiting for the next message.
- **Session stats and trajectory** (two new entries in the top-bar `⋯` menu): "Session stats" reports
  turns / assistant messages / tool calls / total events / up-to; "Trajectory" lays the history out as a
  per-turn timeline where **tapping a node reveals the raw event JSON** — for answering "why was this
  step slow, what did it actually call".
  **Token usage and context pressure are not shown**: the kernel exposes no usage data, and we will
  **not pass off a character-count estimate as one** (the error can be several-fold and would mislead
  your sense of the remaining budget).
- **Appearance is adjustable**: the settings page offers an interface style and a separate font scale
  (which can also follow the system).
- **Two changes you feel but do not see**: switching sessions no longer "flashes and jumps back"
  (a stale response can no longer overwrite the new session); after a reconnect, approval and question
  cards still arrive, and the server now guarantees that a fresh connection learns about everything
  still pending.
- This batch **needs the matching server plugin** (the sibling `dsh-remote-bridge` repo carries the
  corresponding changes: capability bits, the subscription baseline, gap detection, interaction replay,
  file-card events). Versions are per-repo — see each `CHANGELOG-DEV.md`.

## Build from source

Use JDK 17 and Android SDK 36:

```sh
./gradlew testDebugUnitTest lintDebug assembleRelease
```

Release builds require a private signing configuration:

```properties
storeFile=/absolute/path/to/release-signing.p12
storePassword=...
keyAlias=...
keyPassword=...
```

Pass it with `-PdshSigningProperties=/path/to/signing.properties`. Never commit signing files or passwords.

## Project

- Version: `v2.2.74` (`versionCode` 10099)
- Package: `io.github.westanke.dshcompanion` (since v2.2.41; `v2.2.40` and earlier used `io.github.hakunm.deepseekharness`)
- App name: **DSH Companion** (Chinese locale shows `DSH伴侣`; since v2.2.41, previously `DeepSeek Harness`)
- Unit tests: 93 test classes / 993 cases at the last run (0 failures). The counts move with the code, so
  for the current numbers run `scripts/build.sh :app:testDebugUnitTest`, or count the classes under
  `app/src/test/` and the `@Test` annotations
- Current APK: `DSH伴侣-companion-v2.2.74.apk`, **3,387,216 bytes**, SHA-256
  `d7914da6325d6c4342d437e78c12774c0dadcd86973c3c26f80788c740d77c51` (kept in sync in
  `artifacts/SHA256SUMS.txt`; real values are backfilled by release stage A).
  **This release (v2.2.73: aligned with bridge v2.12.0 — live tool events + a real "the answer is
  finished" signal)**: four things ship together here — the interface moves to the official DSH look,
  the session list follows the official grouping, a 216px-wide dead zone on the right edge is fixed,
  and the app is aligned with the bridge's new contract.
  (1) **Live tool events** (#22): since bridge v2.12.0 the kernel's `tool/call` / `tool/result` events
  are passed through verbatim as `chat.tool.call` / `chat.tool.result`, and the app had not wired them
  up at all (`grep chat.tool` returned nothing) — so during a run you could not see which tool was
  executing, and the tool row only appeared once the 400 ms debounce re-pulled the history. The row
  now appears live, with stage wording taken from the official client: "Preparing tool calls" /
  "Calling tools". The same call shows up **exactly once** on screen (once the history has the result
  too, the live row steps aside — no duplicated rows).
  (2) **A real "the answer is finished" signal** (the other half of the same contract): the kernel
  settles an assistant message containing only `tool-call` blocks **before** the tool runs, so a turn
  with tools commits **several** assistant messages and only the last one carries the body; the bridge
  used to send only `role`, so the client treated the first one as "the answer is finished" (clearing
  the streaming state, collapsing the process group) — while the tool had not even started. The app
  now follows the bridge's new `hasReplyContent` flag: **a missing field means an old bridge means
  keep the old behaviour** (treating it as false would make turns on an old bridge never finish —
  the compatibility would be inverted).
  (3) **Official DSH look and feel** (#19): a flat 44 dp top bar, a **push** drawer on phones (the
  whole page shifts right by 288 dp instead of being dimmed behind a scrim), settings rendered as
  solid-fill cards with 14 dp corners and no borders, and the session list as plain text rows.
  (4) **The session list is grouped the official way** (#20): today / yesterday / earlier, newest first
  inside each bucket, clustered by workspace, with "earlier" collapsible. This also fixed "only one
  directory shows up" — that was a **server-side authorisation** issue, not a client bug (the device
  had only been granted one workspace root; granting all three in the bridge's device page fixes it).
  (5) **A 216 px-wide dead zone on the right edge** (#21): the phone drawer's scrim carried
  `.clickable(enabled = drawerOpen)`, and **clickable is itself a pointerInput** — a container with a
  pointerInput **always takes part in hit testing**; `enabled = false` only disables the callback, not
  the hit test. In the light theme the scrim is fully transparent (alpha 0) yet it still physically
  covered the right 288 dp and swallowed every click there (the "current task" disclosure arrow and
  the top-bar ⋯ could not be tapped). On-device bisecting put the boundary at exactly **864 px =
  288 dp** (the vivo gesture bar is 1008 px, so the system layer is ruled out). "Should it be drawn"
  and "should it eat clicks" are now two separate predicates.
  **Previous release (v2.2.69: HEIC/AVIF/BMP images always fail to send)**: a user sent a screenshot —
  attaching `280857.heic` came back with
  `Image type image/heic is not accepted by this deployment.`, and **the failure happens after you hit
  send**: the attachment is already in the composer, the text is already typed, then the whole message
  is bounced with one line of English and no actionable hint.
  Two independent gaps: **the kernel's image allow-list is a frozen literal**
  (`imageLimits.mediaTypes` in `@deepseek-ai/dsh-attachment-local` is an `Object.freeze` of
  png/jpeg/webp/gif while every other limit in that same object reads `config.*` — media types have no
  config entry), **and the client passes any `image/…` type through verbatim**. On-device testing also
  proved the pass-through branch is the main path: the `.bmp` error names `image/x-ms-bmp` (not the
  `image/bmp` in the mapping table), so touching the mapping table alone cannot fix it.
  Three-part fix: the allow-list becomes a client constant with an explicit verdict function;
  `imageMediaType` normalises aliases first and otherwise reports the truth (HEIC is not disguised as
  PNG); and a new `data/ImageTranscoder.kt` converts in place — PNG when alpha is present, JPEG at
  quality 90 when it is not, **without downscaling** (this is a format change, not a quality cut,
  consistent with #15's "no needless re-encoding"), sampling down only past 16 M pixels to avoid OOM.
  Each of the three failure modes gets a human sentence (undecodable / too large after conversion /
  still rejected after conversion).
  Previous releases:
  **v2.2.68 (table bleeding, image-channel split, half-dead WS)**: all three came out of
  on-device testing of the previous release.
  (1) **A second table bled into the first** (issue #13): the root cause was not the table parser but
  **the renderer handing over the wrong material** — `MarkdownComponentModel.content` is the **entire
  markdown document**, not the current block. `parseMarkdownTable` re-parsed that whole document, so
  the second table's header row and its `|---|---|---|` separator were swept into the first table's data
  rows (then truncated to two columns by `normalizeColumns` — hence the stray "# 内容" and "--- ---"
  lines on screen). The fix slices the node's own range out of the full text using the AST node's
  `startOffset`/`endOffset`, and adds a "more than one separator row means this is not a table"
  fallback. The same change fixes the narrow-table first column: `**Gitee**（主站）` used to show its
  asterisks verbatim because that branch called `Text(cell)` without parsing inline markup; it now
  goes through the existing `stripInlineMarkup` — **markers are stripped, not rendered bold**, because
  running full Markdown there would flatten the 104dp width cap and the `labelMedium` hierarchy.
  (2) **Image channel chosen by size** (issue #15): the previous release squeezed images to 700 KiB so
  they would fit a WS frame, which made the REST path — **which can carry an 8 MiB original** — a dead
  branch, paid for in image quality. The decision now happens **when the route is picked**: if the
  message's images total **≤ 500 KiB** it goes over WS, otherwise straight to REST at full quality with
  **no compression**. The budget is summed across the whole message (two 300 KiB images together count
  as over budget).
  (3) **Half-dead WS: sending after returning from the gallery or background waited the full 15 seconds
  and did not fall back to REST** (issue #16): that socket could be dead in all but name while
  `ChannelState` sat at `WsReady` — the state machine only updates when frames arrive, OkHttp's
  `pingInterval(20s)` stalls along with the frozen process, and `readTimeout(45s)` lets the half-dead
  state persist quietly for 45 seconds. Three layers: **move the judgement earlier** (before writing to
  the socket, treat the connection as stale based on how long it has been since the last inbound frame,
  rotate the socket on the spot, and fail the frame as "never sent" → REST fallback follows naturally,
  without loosening `WS_TIMEOUT`'s safety rule by a single character); **force one round trip on
  resume** (`onResume` writes a ping directly and swaps the connection if no inbound frame arrives
  within 3 seconds); **a 20-second application-level heartbeat** (shorter than the bridge's 30 seconds,
  which also keeps NAT mappings alive). On device: after locking the screen for 55 seconds the log ran
  `WsDown` → `onResume` → back to WS with no 15-second wait; the heartbeat starts but stays silent when
  nothing happens.
  Details for all three live in the v2.2.68 section of `docs/project/CHANGELOG-DEV.md`.
  **Previous release (v2.2.67: sending a full-resolution photo no longer times out)**: one user report —
  sending a camera original waited 15 seconds, popped "WS request timed out (15000ms)", and the
  message was **silently lost**. Two defects stacked on top of each other:
  (1) **A 300-fold size mismatch**: the client allowed 8 MiB originals based on REST's 300 MiB body
  limit, while the WS channel (`/ws/mobile`) caps a single frame at 1 MiB. The `ws` library rejects
  the frame **as soon as it reads the header** with `close(1009)` — the bridge's message handler was
  never called. There was no image-compression code anywhere in the project.
  (2) **Disconnects did not clear in-flight requests**: `WsRequestRouter` had no "channel closed"
  entry point, so the pending `message` request had nobody to wake it and simply waited out
  `withTimeout(15_000)` — the "timeout" the user saw was fabricated.
  The fix compresses before sending: a quality ladder (85→75→65→55→45), shrinking the long edge by
  0.75 each round for at most 3 rounds, landing under **700 KiB** (headroom for base64 and the JSON
  envelope). **Compression triggers on size only** — a screenshot is 2400px on the long edge but only
  300 KiB, so it already fit; gating on the long edge would re-encode it as JPEG and smear the text,
  breaking the previous release's fix while fixing this one. The constants split into
  `MAX_SOURCE_IMAGE_BYTES` (8 MiB source) and `MAX_ENCODED_IMAGE_BYTES` (700 KiB on the wire);
  `WsRequestRouter.failAll` plus a new `WS_CHANNEL_CLOSED` code joined `isFrameNeverSent` (the bridge
  closes on the header before the handler runs, so resending is safe and REST fallback is allowed),
  kept strictly apart from `WS_TIMEOUT` (which may already have had side effects and is never retried).
  On device: a 4.26 MB original showed **697.0 KiB** on the attachment card and sent in one try; the
  model read back "1200×1600 JPEG". The same 287.8 KiB screenshot was not re-encoded at all.
  **v2.2.66 (four UI and protocol defects closed)**: the first three came from
  screen-by-screen comparisons against the HarmonyOS port, the fourth from a user report.
  (1) **Top-bar spacing tightened** (#8): following the values measured on the HarmonyOS build,
  the gap between the app bar and the big "Sessions" title drops from 53 to 18px, the chat detail
  title row from 48 to 23.5px, and the status row from 108 to 84px. The status row uses an explicit
  `height(28dp)` rather than 24dp: with a 36dp file button the 6dp overflow would sit on top of the
  title row's ⋯ hit target (Compose does not clip, last declared wins).
  (2) **Column widths for tables with 3+ columns are now content-estimated** (#9): ported from the
  HarmonyOS `MarkdownLite.ts` algorithm — full-width characters count as 1, Latin as 0.60, inline
  markup is stripped before measuring (otherwise one long link pins a column at the cap), and widths
  are clamped to [64,240]dp. When everything fits, columns scale up proportionally to fill the row;
  when it does not, the whole table scrolls horizontally. The old implementation gave every column
  of a 3+ column table `weight(1f)`, leaving ~90dp per column on a 4-column table: dense walls of
  text with the rightmost column clipped.
  (3) **File references in message bodies are clickable** (#10): the renderer was not the culprit —
  `ChatPathLinks` swapped the file name for a link but kept the surrounding backticks, producing
  self-contradictory Markdown like `` `[name](path)` ``, which CommonMark renders verbatim as inline
  code. It is now an inline-code-aware scanner (skips fenced blocks, matches equal-length backtick
  runs, and only unwraps the code span when its content is exactly a known file name), and
  `compactMarkdownTypography` finally gets a `textLink` style (primary + underline) — it was missing,
  so bare links looked exactly like body text.
  (4) **Sending PNG images always failed — fixed** (#11): `ImagePart.mediaType` defaults to
  `"image/png"`, and the WS port reused `DshClient.json` (which only sets `ignoreUnknownKeys`) to
  encode it. kotlinx.serialization omits fields equal to their default by default, so mediaType
  vanished from the frame and the kernel rejected it with
  `Image type undefined is not accepted by this deployment.` JPEG slipped through because its
  mediaType is not the default — that asymmetry was the clue. The WS port now has its own
  `wireJson` (`encodeDefaults`) for encoding.
  Details, root causes and on-device verification for all four are in `docs/project/CHANGELOG-DEV.md`.
  **v2.2.65 (the drawer shows the device you are actually on)**: fixes an old
  problem that looked like a bug but was not. The drawer header used to read `HarmonyOS · ICL-AL10`
  while the phone was a vivo V2080A. The bridge row already had `model = V2080A`; only `name` was
  still the value declared when this pairing token was first used, and "a declared name is never
  auto-overwritten" is deliberate — it must not clobber a name the user chose. With a single name on
  screen there was no way to tell "a declared name" from "the machine I am holding". Now, when the
  name and the bridge-reported `model` disagree, a second line shows the actual device
  (**On this device now · Android · V2080A**). The data was already in `DeviceView` (bridge >= 2.6.1
  reports it); it just was not displayed.
  This release also extends the line-budget guard from "only `app/src/main/java`" to
  `assets/chat/*.js`: the debt ledger declared that scope back on 2026-10-18, but the guard never
  implemented it, so `interact.js` grew from 803 to 1,059 lines while still being waved through as
  "3 lines over budget". A rule written but not enforced is not a rule.
  **v2.2.64 (teammates are readable + models fold by provider)**: three device reports
  fixed in one go. (1) Every subagent card in the team panel is now tappable (with a trailing chevron)
  and opens a read-only "teammate conversation" window showing exactly what that teammate said and
  produced; the data comes from the bridge's new read-only narrow port
  `GET /chat/sessions/{lead}/subagents/{sub}/messages` (**requires dsh-remote-bridge >= 2.9.0**; an
  older bridge degrades gracefully with a "bridge is too old" message instead of a raw error code).
  (2) The model picker now folds by provider: only the provider currently in use is expanded by
  default, headers toggle with an animated chevron and a "current" marker, and providers with zero
  models are not tappable. (3) Selecting a model highlights immediately instead of waiting on the
  network — it used to write the RPC and then re-fetch the whole catalog (39.7KB, 0.96–2.84s measured
  on device); it now uses an optimistic pending state with a trailing spinner and a 6-second fallback.
  **Previous v2.2.63** was the hotfix for the app bar being clipped on tall-status-bar devices (the
  detail screen dropped the M3 TopAppBar for a self-built row that consumes the status-bars inset
  itself and keeps a fixed 48dp content row, so total height adapts per device).
  **v2.2.62** made the chat header two rows (back/title/⋯ on the title row, files button moved
  to the status row giving long titles ~30% more width, the full "Agent Team" pill text on 360dp
  screens) and fixed the older-messages race during streaming (auto-refresh now merges instead of
  replacing, with a dedicated regression test). **v2.2.61** shipped the read-only Agent Team panel
  (roster / shared task board / subagent catalog cards plus "add member / assign task / ask progress"
  natural-language chips, with zero bridge changes) and three-tier permission colors/icons; **v2.2.60**
  was a docs-consistency repack; **v2.2.59 (bridge v2.8.2)** fixed the WS bare-array decoding crash
  after creating a new session.
  **Verified**: 88 test classes / 876 cases / 0 failures; `docsCheck`, `lintDebug` and
  `assembleDebug` all green; V2080A device check confirmed a subagent card opens the full 7-section
  report the teammate wrote, all eight providers fold correctly and selection highlights instantly.
  (The WS dual-channel overhaul itself shipped in **v2.2.58**: P1 transport base + P2
  Session/Message/Event + P3 HITL/Command/Model + P4 goal writes, with companion bridge v2.8.1;
  details in `docs/project/CHANGELOG-DEV.md`.)
- Signing: `CN=DSH Pocket Client` (release key, used since v2.2.25). The key did not change, but the
  **package name did in v2.2.41**, so `v2.2.40` and earlier still require an uninstall first
- Author: upstream [Hakunm](https://github.com/Hakunm); this fork maintained by [westanke](https://github.com/westanke)
- License: [GNU Affero General Public License v3.0](./LICENSE)
- Server plugin: [dsh-remote-bridge](https://github.com/westanke/dsh-remote-bridge) **≥ 2.3.7** (loading older messages needs 2.3.1+; the Plugins tab list and enable/disable need 2.3.2+ / 2.3.3+; **approval and question cards need 2.3.7+**; gap resync / subscription baseline / live deliverable cards need 2.3.8+; the "response truncated" notice needs bridge **≥ 2.4.1**; the background-jobs panel needs bridge **≥ 2.4.3**; the model page's catalog add and restore-default-models need bridge **≥ 2.5.0**; **showing the device name as "platform · model" needs bridge ≥ 2.6.1** (below that the app still works — the device table just keeps the placeholder name); **the model context capacity needs bridge ≥ 2.7.0** (below that the model row omits it); **"New Session reuses the blank session" needs bridge ≥ 2.7.0** (below that every new session adds another blank one); **chunked upload / schedules / official speech need bridge ≥ 2.8.0** (below that the corresponding entries stay hidden); **the WS dual channel (sessions / messages / events / approvals / commands / models / goal writes) needs bridge ≥ 2.8.1** (below that the app falls back to REST automatically and loses nothing); **reading teammates (sub-sessions) needs bridge ≥ 2.9.0** (below that, tapping a teammate only shows a "bridge is too old" notice); **a configurable `/ws/mobile` frame limit needs bridge ≥ 2.10.0** (the default stays 1 MiB, so behaviour is unchanged); **DSH 0.2.2-rc.1 adaptation (attachment reference parsing / refreshed schedule surface) needs bridge ≥ 2.11.0**; **live tool-call events and the "the answer is finished" signal need bridge ≥ 2.12.0** (below that, tool rows still appear only after the history refreshes))
  (formerly [`dsh-workspace`](https://github.com/Hakunm/dsh-workspace))
