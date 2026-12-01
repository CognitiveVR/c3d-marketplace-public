---
name: cognitive3d-embeddable-session-replay
description: >
  Cognitive3D Embeddable Session Replay knowledge base and setup guide. Use whenever the user
  wants to embed a Session Replay in their own site or dashboard, set up the Embed SDK
  (session-replay-<version>.min.js, the <c3d-session-replay> element,
  window.EmbeddableSessionReplay with initializeApp / updateConfig / getConfig / updateKey /
  destroy / on), build the backend token route that mints srEmbedTokens JWTs or hands out a
  Project Key, choose a token scenario (specific sessions, multiplayer lobby, a participant's
  own history, a kiosk device, a whole project, internal testing), write updateConfig chains
  ("hide the UI", "set Elevation Clip to 50%", "first-person camera", "pause and seek"),
  generate a raw replay URL or iframe, or asks what any Embed Configurator field, config key,
  query parameter or postMessage means. Do NOT trigger for the Unity/Unreal/C++
  data-recording SDKs, scene upload, or non-embed dashboard work.
---

# Skill: Cognitive3D Embeddable Session Replay

## When to use

The user wants a Cognitive3D Session Replay inside their own web page or dashboard, or has a question about how that works. Three modes:

1. **Setup walkthrough (default for "how do I embed / set up / build a dashboard")**: take the user from nothing to a working embed, backend to frontend, with the token scenario that fits their product. See "Setup walkthrough".
2. **Generator**: produce copy-ready code (backend route, embed snippet, `updateConfig` chain, or a raw URL) from what the user has.
3. **Knowledge base**: answer what a method, event, config field, query parameter or message does. Answer and stop; don't dump code they didn't ask for.

Sources of truth: the live SDK (`EmbeddableSessionReplay.version`, and what it logs) and the Embed Configurator at `https://replay.cognitive3d.com/embed/` with the example code it generates. If this skill disagrees with them, they win; say so and suggest `/plugin marketplace update c3d-marketplace-public` to get the current skill.

## Critical rules

- **Never echo full keys or JWTs.** If the user pastes an `orgkey-…`, `projectkey-…` or a JWT, use it if needed but refer to it as `<orgKey>` / `<projectKey>` / `<jwt>` in your text.
- **The Organization Key never reaches a browser.** It's read/write across the whole org. It lives in the backend's secret store (`C3D_ORG_KEY`) and is only used to mint JWTs or a Project Key. The single exception is the user's own local testing; say so when you show it.
- **The embed code never contains a key.** `initializeApp({ key })` takes a **function** that fetches the key from the integrator's backend route. The SDK calls it on start and again when the viewer reports the key expired. Hard-coding a key string in page source is for local testing only.
- **Every token route needs an authorization check.** `userMayViewSessions()` / `userMayViewProject()` are deliberately left undefined in the examples so an unwired route fails instead of minting for anyone. Never "fill it in" with `return true`. Tell the user it must use their own auth (session cookie, user table, ACL).
- **Prefer the Embed SDK over a hand-written iframe.** The raw URL + `postMessage` protocol still works and is documented at the end ("Low-level: raw URL and postMessage"), but new integrations should use the SDK: it keeps keys out of the URL, refreshes them, validates config, and never throws.
- **Default to production.** Script from `app.cognitive3d.com`, viewer `replay.cognitive3d.com`, API `api.cognitive3d.com/v0`.
- **Ask only what changes the code.** Before the walkthrough, establish: (1) the token scenario (see below), (2) the backend framework (Express, Next.js App Router, Fastify, plain Node, or other), (3) project id, and scene id + version if they have them. Use placeholders for anything else.

## Token scenarios: pick the credential first

The credential decides what the backend route does and how much a leaked key exposes. Ask which of these matches the product, or infer it from what they describe.

| # | Scenario | Credential | Backend route does | Exposure if leaked |
|---|---|---|---|---|
| A | Page shows **specific sessions** (review page for one recording, a training result, a support ticket) | User-Level JWT, `sessionIds` subject | Checks the user may see those sessions, mints for exactly them, per request | Those sessions only, until expiry (≤ 12 h; examples use 60 min) |
| B | **Multiplayer lobby** replay | User-Level JWT listing **every player's session id** (max 20) | Same as A. The API refuses a JWT for a `lobbyId`, so the page passes the session ids, not `lobbyId` | Those sessions only, until expiry |
| C | A user watches **their own history** (learner reviewing past attempts), including sessions recorded later | User-Level JWT, `participantId` subject | Looks up the signed-in user's participant id itself; ignores what the page sent | Every session of that participant, until expiry |
| D | **Shared device / no participant** (kiosk headset, robot) | User-Level JWT, `deviceId` subject | Checks the user may see that device, mints for it | Every session of that device, until expiry |
| E | **Internal dashboard** where every signed-in user may see every session in the project | Project Key (`projectkey-…`, role `projectObserver`) | Checks the user may see the project, returns the stored key | Every session in the project, never expires (revoke it to stop) |
| F | **Local testing only** | Organization Key pasted directly | No backend | Whole org, read/write. Never ship this |

Rules of thumb:

- Customer-facing or multi-tenant: A, B, C or D. Never E unless every viewer may legitimately see the whole project. Pick the narrowest scope that covers what the viewer should see; for a public page showing one demo, prefer `sessionIds`.
- `srEmbedTokens` takes **exactly one** subject: `sessionIds` (1–20 ids, each ≤ 128 chars), `participantId`, or `deviceId`. None, more than one, or an empty value answers 400. IDs must match exactly as the session shows them.
- A read outside the token's scope (another device, another participant, an unlisted session, another project) answers 403.
- A session that has both a device and a participant is readable with either kind of token.
- `expireInMinutes`: 1 to 720 (12 h); 360 (6 h) when omitted. The examples use 60 because the key function re-mints on expiry.
- **Privacy (every scenario):** no token kind hides participant names or properties. Anyone viewing the page sees what the sessions recorded about the people in them, including a person attached to a session on a device (D).
- Session ids are free-form, but a `sessionIds` entry may not contain `/ \ ? # %` or control characters, nor be `.` or `..` (400).
- The mint answers 400 when the signed token would exceed 7,000 characters. The token carries every scene and version id of the project, so a project with very long scene and version lists can't mint any embed token; there's no workaround on the integrator's side.
- Session ids in a `sessionIds` JWT aren't checked to exist; an id not in the project just never loads.
- In C and D the embed code still sends `sessionIds` (the viewer needs to know what to open); the route ignores them for minting.
- With a Project Key (E) a multiplayer embed can pass `lobbyId` to load the whole lobby.

## Setup walkthrough

Walk the user through these in order. Show each step's code filled with their values (project id, scene id/version, framework, scenario). Explain the **why** in one line per step.

### Step 0: prerequisites

1. A Cognitive3D project with recorded sessions (data-recording SDK integrated, scene uploaded).
2. An **Organization Key**: Dashboard → Organization Settings → Manage API Keys → Create API Key. It must be allowed to mint (Read-Write). Minting needs the `CREATE_SR_EMBED_TOKEN` capability on the project, which organization admins and project admins hold: a Project Key with the project admin role (`POST /projects/{id}/apiKeys`, role `projectAdmin`) also works and exposes less if leaked. An embed token can't mint. Copy it once; store it as `C3D_ORG_KEY` in the backend's secret store / `.env`, never in a repo or bundle.
3. The ids to replay. Quickest: open the **Embed Configurator** (`https://replay.cognitive3d.com/embed/`), enter the Org Key and project, pick a session; it fills Project ID, Scene ID, Scene Version and Session IDs, and its **Example Code** buttons generate steps 1–4 with those values. A dashboard session's **Advanced** menu also offers a jump into the configurator. In production the integrator's backend supplies the session ids from their own data.

### Step 1: backend module (server side only)

One module, shared by whichever framework route you use. Pick the variant for the scenario.

**Scenarios A–D, JWT** (`session-replay.js`, mirrors the configurator's "Generate JWT (backend)" example):

```javascript
// ── session-replay.js: gets a JWT from Cognitive3D, server side only ──
const C3D_API_URL = "https://api.cognitive3d.com/v0";   // includes /v0
const C3D_PROJECT_ID = 1234;                             // ← your project id

// Organization Key, exactly as issued ("orgkey-…"). From your secret store / .env, never the browser.
const C3D_ORG_KEY = process.env.C3D_ORG_KEY;

async function c3dPost(path, body) {
  if (!C3D_ORG_KEY) throw new Error('No Cognitive3D Organization Key configured (C3D_ORG_KEY)');
  const res = await fetch(C3D_API_URL + path, {
    method: 'POST',
    headers: { Authorization: C3D_ORG_KEY, 'Content-Type': 'application/json' },
    body: JSON.stringify(body),
  });
  // Cognitive3D's response text stays out of the error, so it can't reach the browser.
  if (!res.ok) throw Object.assign(new Error('Cognitive3D answered ' + res.status), { c3dStatus: res.status });
  return res.json();
}

// Scenario A/B: a JWT for exactly these sessions. Resolves to { token, expiresAt } (Unix ms).
export function mintSessionReplayToken(sessionIds) {
  return c3dPost('/projects/' + C3D_PROJECT_ID + '/srEmbedTokens', {
    sessionIds,
    expireInMinutes: 60,   // 720 at most; the SDK asks your route again when it expires
  });
}

// Scenario C: every session of one participant.
export function mintParticipantToken(participantId) {
  return c3dPost('/projects/' + C3D_PROJECT_ID + '/srEmbedTokens', { participantId, expireInMinutes: 60 });
}

// Scenario D: every session of one device.
export function mintDeviceToken(deviceId) {
  return c3dPost('/projects/' + C3D_PROJECT_ID + '/srEmbedTokens', { deviceId, expireInMinutes: 60 });
}

// The sessions the page asked for: a JSON array of 1 to 20 distinct ids of 1 to 128 chars. Null when malformed.
export function parseSessionIds({ sessionIds }) {
  let ids;
  try { ids = JSON.parse(sessionIds ?? '[]'); } catch { return null; }
  if (!Array.isArray(ids)) return null;
  ids = [...new Set(ids)];
  if (!ids.length || ids.length > 20) return null;
  if (!ids.every((id) => typeof id === 'string' && id.length >= 1 && id.length <= 128)) return null;
  return ids;
}
```

Only include the mint function(s) the user's scenario needs.

**Scenario E, Project Key** (mint once, then the route only reads it back):

```javascript
// ── session-replay.js: holds the Project Key, server side only ──
const C3D_API_URL = "https://api.cognitive3d.com/v0";
const C3D_PROJECT_ID = 1234;

// Mint once with mintSessionReplayProjectKey(), then store as C3D_PROJECT_KEY=projectkey-… in your secrets.
const C3D_PROJECT_KEY = process.env.C3D_PROJECT_KEY;

export function getSessionReplayProjectKey() {
  if (!C3D_PROJECT_KEY) throw new Error('No Cognitive3D Project Key configured (C3D_PROJECT_KEY)');
  return C3D_PROJECT_KEY;
}

// One-off: mints a read-only Project Key with your Organization Key.
export async function mintSessionReplayProjectKey(orgKey = process.env.C3D_ORG_KEY) {
  if (!orgKey) throw new Error('No Cognitive3D Organization Key (C3D_ORG_KEY)');
  const res = await fetch(C3D_API_URL + '/projects/' + C3D_PROJECT_ID + '/apiKeys', {
    method: 'POST',
    headers: { Authorization: orgKey, 'Content-Type': 'application/json' },
    body: JSON.stringify({ description: 'Session Replay embed', role: 'projectObserver' }),
  });
  if (!res.ok) throw new Error('Cognitive3D answered ' + res.status);
  const body = await res.json();   // { "Successful": true, "Key": "projectkey-…", "id": <n> }
  return body.Key;
}
```

**Same calls as curl** (to verify the Org Key before writing code):

```bash
# Scenario A/B: JWT for specific sessions
curl -X POST 'https://api.cognitive3d.com/v0/projects/<projectId>/srEmbedTokens' \
  -H "Authorization: $C3D_ORG_KEY" -H 'Content-Type: application/json' \
  -d '{"sessionIds": ["<session id>"], "expireInMinutes": 60}'
#  → 200 { "token": "<jwt>", "expiresAt": <Unix ms> }
# Scenario C / D: send {"participantId": "<id>"} or {"deviceId": "<id>"} in place of sessionIds.

# Scenario E: one-time Project Key
curl -X POST 'https://api.cognitive3d.com/v0/projects/<projectId>/apiKeys' \
  -H "Authorization: $C3D_ORG_KEY" -H 'Content-Type: application/json' \
  -d '{"description":"Session Replay embed","role":"projectObserver"}'
#  → 200 { "Successful": true, "Key": "projectkey-…", "id": <n> }
```

### Step 2: the token route

`GET /api/session-replay-token` answers `{ "token": "…" }` with `Cache-Control: no-store`. Errors: 400 bad input, 403 not allowed, 502 Cognitive3D failed (detail only in server logs).

**Express, scenario A/B:**

```javascript
// ── Express: register on the app or router you already have ──
import { mintSessionReplayToken, parseSessionIds } from './session-replay.js';

app.get("/api/session-replay-token", async (req, res) => {
  res.set('Cache-Control', 'no-store');
  try {
    const sessionIds = parseSessionIds(req.query);
    if (!sessionIds) return res.status(400).json({ error: "Send sessionIds: a JSON array of 1 to 20 session ids" });

    // REQUIRED: write userMayViewSessions() with your own auth. Return true only when the
    // signed-in user may watch every one of these sessions; what the page sent is a request,
    // not proof. Left undefined on purpose so the route fails until you write it.
    if (!(await userMayViewSessions(req, sessionIds))) return res.status(403).json({ error: "You can't view these sessions" });

    const { token } = await mintSessionReplayToken(sessionIds);
    return res.json({ token });
  } catch (err) {
    console.error(err);   // the detail stays in your logs
    return res.status(502).json({ error: 'Could not create a replay token' });
  }
});
```

**Other frameworks**: same body, different shell.

| Framework | Route shell | Query | Respond |
|---|---|---|---|
| Express | `app.get(route, async (req, res) => { res.set('Cache-Control','no-store'); … })` | `req.query` | `res.json(body)` / `res.status(n).json(body)` |
| Next.js App Router | file `app/api/session-replay-token/route.js`: `export const dynamic = 'force-dynamic'; export async function GET(request) { const headers = { 'Cache-Control': 'no-store' }; … }`, import from `@/lib/session-replay` | `Object.fromEntries(new URL(request.url).searchParams)` | `Response.json(body, { status, headers })` |
| Fastify | `fastify.get(route, async (request, reply) => { reply.header('Cache-Control','no-store'); … })` | `request.query` | `return body` / `reply.code(n).send(body)`; log with `request.log.error(err)` |
| Node.js (only if no server yet) | `http.createServer(...)` matching `GET` + path, `.listen(3000)` | `Object.fromEntries(url.searchParams)` | `res.writeHead(n, { 'Content-Type': 'application/json', 'Cache-Control': 'no-store' }).end(JSON.stringify(body))` |

For other stacks (Python, Go, Java, .NET), port the same logic: parse, authorize, POST `srEmbedTokens` with the Org Key in `Authorization`, return `{ token }`.

**Scenario variants of the route body:**

- **C (participant)**: skip `parseSessionIds`. `const participantId = await participantIdForUser(req)` (their own lookup of the signed-in user); 403 if none; `mintParticipantToken(participantId)`.
- **D (device)**: read the device the page is about (e.g. `req.query.deviceId`), check `userMayViewDevice(req, deviceId)`, `mintDeviceToken(deviceId)`.
- **E (Project Key)**: no parsing; `if (!(await userMayViewProject(req))) return 403`; `return res.json({ token: getSessionReplayProjectKey() })`. The check must mean "may see EVERY session in this project".

### Step 3: install the script

```html
<script src="https://app.cognitive3d.com/scripts/session-replay-1.0.0.min.js"></script>
```

- Defines `window.EmbeddableSessionReplay` and the `<c3d-session-replay>` element. ~23 kB (8 kB gzipped).
- Loaded from the dashboard host, the SDK finds the viewer itself (`app.…` → `replay.…`), so no `viewerOrigin` is needed.
- The version is in the file name and **only the current version is served**. After a bump, an embed pinned to an older file doesn't get a 404: the host answers `200` with its HTML fallback page, and the browser refuses to run it ("Refused to execute script … MIME type ('text/html') is not executable"), so `EmbeddableSessionReplay` is never defined. Check the configurator's "Example Code: Embed iframe" for the current file name.
- Self-hosting: use the configurator's **Download** link, serve the file yourself, and pass `viewerOrigin: "https://replay.cognitive3d.com"` to `initializeApp`.

### Step 4: add the element

```html
<c3d-session-replay style="width: 100%; height: 600px"></c3d-session-replay>
```

A Web Component; the iframe lives in its shadow DOM so the host page's CSS can't reach it. Size it like any block (default 100% × 600px). Optional declarative attributes: `project-id`, `scene-id`, `scene-version`, `session-id` / `session-ids`, `lobby-id`, `viewer-origin`; `initializeApp()` options override them.

### Step 5: initialize the app

```html
<script>
  // From your backend / your page's data, not hard-coded in production.
  const SESSION_IDS = ["1794565147_5b5bf7747b54905cdfc70b71a65b8114"];

  async function getKey() {
    const url = new URL("/api/session-replay-token", location.href);
    url.searchParams.set('sessionIds', JSON.stringify(SESSION_IDS));
    const res = await fetch(url, { credentials: 'same-origin' });
    if (!res.ok) throw new Error('token route answered ' + res.status);
    return (await res.json()).token;
  }

  EmbeddableSessionReplay.initializeApp({
    key: getKey,
    projectId: 431,
    sceneId: "e28e5aa7-74f3-45ae-8453-3d485f6ff319",
    sceneVersion: 18,
    sessionId: SESSION_IDS,
    config: { controlType: "followCamera", renderConfig: { autoplay: true } },
  });
</script>
```

Which replay loads depends on the ids given:

| Given | Loads |
|---|---|
| `sceneId` + `sceneVersion` (the version **number**) + `sessionId` | Scene session (`/scene/{sceneId}`) |
| `sessionId` without both scene fields | Project session (`/project/{projectId}`); warns if only one scene field was given |
| `lobbyId` alone | Whole multiplayer lobby (Project Key / Org Key only) |
| `lobbyId` + `sessionId` | Those sessions of the lobby |

Up to 10 sessions show at once; more are warned about. The key's type is detected from its shape: `orgkey-…`/`org-…` → sent as `apiKey`; `projectkey-…`/`project-…` → `projectToken`; three base64url segments → JWT as `apiKey`. A JWT that is already expired, or for another project, is reported before loading.

### Step 6: control it at runtime

```javascript
// Object form
EmbeddableSessionReplay.updateConfig({ verticalSliceAmount: 0.5, renderConfig: { ui: false } });

// Chain form: one message per synchronous chain, later calls win
EmbeddableSessionReplay.updateConfig.hideUI().updateElevationClip(0.5).pausePlayback();

// Read back (never contains a key), or preview what a chain would send
EmbeddableSessionReplay.getConfig();
EmbeddableSessionReplay.getConfig.showUI().setPlaybackSpeed(2);

// React to the viewer
const off = EmbeddableSessionReplay.on('ready', ({ kind, sessionIds }) => console.log('loaded', kind, sessionIds));
EmbeddableSessionReplay.on('error', ({ message }) => showBanner(message));
EmbeddableSessionReplay.on('playback', (s) => updateScrubber(s.currentTimeMs, s.durationMs));
```

Call `on()` / `updateConfig()` **after** `initializeApp()` (before it there is no app; the call logs an error and does nothing). Changes made before the viewer is ready are queued. The SDK always sends the whole config (last echo + your change), so partial objects are safe.

### Step 7: switch session, refresh key, tear down

- **Switch session**: call `initializeApp()` again with new ids; `key` can be omitted, the same element reloads. With a JWT in scenario A/B, the `getKey` function must fetch for the **new** ids (read them from a variable that you update, as above).
- **Key refresh**: a key **function** is called again automatically when the viewer reports `tokenRefreshRequired`. A **string** key that is refused emits `keyExpired`; respond with `EmbeddableSessionReplay.updateKey(newKeyOrFunction)`.
- **Destroy** (SPA route change): `EmbeddableSessionReplay.destroy()` removes the viewer and every listener (an element the SDK created is removed; a page-owned element is emptied). `initializeApp()` starts over.

### Step 8: framework integration (SPA dashboards)

The SDK is a global script, not an npm package. Load the script once (in `index.html`, or inject it), then initialize against a container you own. React example:

```jsx
import { useEffect, useRef } from 'react';

const SDK_SRC = 'https://app.cognitive3d.com/scripts/session-replay-1.0.0.min.js';
let sdkLoading;
function loadSdk() {
  if (window.EmbeddableSessionReplay) return Promise.resolve();
  sdkLoading ??= new Promise((resolve, reject) => {
    const s = Object.assign(document.createElement('script'), { src: SDK_SRC, onload: resolve, onerror: reject });
    document.head.appendChild(s);
  });
  return sdkLoading;
}

export function SessionReplay({ projectId, sceneId, sceneVersion, sessionIds, config }) {
  const ref = useRef(null);
  useEffect(() => {
    let cancelled = false;
    const getKey = async () => {
      const url = new URL('/api/session-replay-token', location.href);
      url.searchParams.set('sessionIds', JSON.stringify(sessionIds));
      const res = await fetch(url, { credentials: 'same-origin' });
      if (!res.ok) throw new Error('token route answered ' + res.status);
      return (await res.json()).token;
    };
    loadSdk().then(() => {
      if (cancelled) return;
      window.EmbeddableSessionReplay.initializeApp({
        key: getKey, projectId, sceneId, sceneVersion, sessionId: sessionIds, config, container: ref.current,
      });
    });
    return () => { cancelled = true; window.EmbeddableSessionReplay?.destroy(); };
  }, [projectId, sceneId, sceneVersion, JSON.stringify(sessionIds)]);

  return <c3d-session-replay ref={ref} style={{ display: 'block', width: '100%', height: 600 }} />;
}
```

Notes: one viewer per page through the global API (`getApp()` returns it). For Vue/Svelte/Angular, same pattern: load once, `initializeApp({ container })` on mount, `destroy()` on unmount; register `c3d-session-replay` as a custom element so the framework doesn't warn. Live config changes from UI controls go through `updateConfig`, not re-initialization.

### Step 9: verify

1. `curl` the route as a signed-in user (with their cookie): expect `200 { token }`; as a user who shouldn't see it: `403`; with no `sessionIds`: `400`.
2. Load the page: `ready` fires; no `[Cognitive3D Session Replay]` errors in the console.
3. Check the network tab: the iframe URL contains no key (keys travel only by `postMessage`).
4. With a short `expireInMinutes`, wait for expiry: the route is called again and playback continues.

## SDK API reference

### `EmbeddableSessionReplay`

| Method | What it does |
|---|---|
| `initializeApp(options)` | Starts the viewer or switches session. Options: `key` (string or function), `projectId`, `sceneId?`, `sceneVersion?`, `sessionId?` / `sessionIds?`, `lobbyId?`, `config?`, `container?` (element or selector), `viewerOrigin?`. Returns the app |
| `updateConfig(object)` | Applies a config change (the shape `getConfig()` returns, plus `playback`). `camera` may hold config fields (`cameraSensitivity`, `cameraInitialization`, `cameraBounds`) and one camera move (`pose`, `durationMs`, `reset`, `frame`); the SDK splits them |
| `updateConfig.<chain>` | Starts a chain; every chain method below is available and returns the chain |
| `getConfig()` | Viewer's current config, credentials removed |
| `getConfig(object)` / `getConfig.<chain>` | The change object that call stands for; validated, sent nowhere |
| `updateKey(key)` | New key (string or function) |
| `destroy()` | Removes viewer and listeners |
| `on(event, fn)` / `off(event, fn)` | Subscribe / unsubscribe; `on` returns the unsubscribe function |
| `getPlaybackState()` | `{ isPlaying, buffering, currentTimeMs, durationMs, speed, loop }` |
| `getCameraState()` | `{ mode, pose: { position, target, fovDeg \| orthoHeight }, autoZoom, bounds, sceneBounds }` |
| `getApp()` | Running app or `null` |
| `version` / `elementName` | SDK version (matches the file name) / `"c3d-session-replay"` |

### Chain: config

| Method | Sets |
|---|---|
| `updateElevationClip(amount)` | `verticalSliceAmount`, 0–1 |
| `setCameraMode(controlType)` | `controlType`: `orbit`, `fly`, `firstPerson`, `followCamera`, `topDown` / `topdown` (old names accepted) |
| `setCameraSensitivity(mps)` | `camera.cameraSensitivity`, 0.1–20 |
| `setInitialCamera({ position, target, fovDeg?, orthoHeight? })` | `camera.cameraInitialization` |
| `setCameraBounds()` / `setCameraBounds({ min, max })` | `camera.cameraBounds` = scene box / custom box |
| `clearCameraBounds()` | `camera.cameraBounds = { enabled: false }` |
| `focusObject(sdkId)` | `lookAtObject` |
| `setLightIntensity(percent)` | `renderConfig.lightIntensity` |
| `setPathType('head' \| 'floor')` / `setPathSize(n)` | `renderConfig.pathType` / `pathSize` |
| `setCloudPointsSize(n)` | `renderConfig.cloudPointsSize` |
| `setMaxFPS(fps)` / `setResolutionFactor(f)` | `renderConfig.maxFPS` / `resolutionFactor` |
| `setHeatmapConfig(obj)` / `setPointCloudConfig(obj)` | `heatmapConfig` / `pointCloudConfig` |
| `setRender(field, value)` | Any `renderConfig` field |
| `merge(obj)` / `toObject()` | Merge an object into the chain / the chain as a plain object |

### Chain: show/hide, enable/disable (`renderConfig` field)

`showUI`/`hideUI` → `ui` · `showGrid`/`hideGrid` → `gridEnabled` · `showLegend`/`hideLegend` → `legendEnabled` · `showBoundingBox`/`hideBoundingBox` → `boundingBoxEnabled` · `showAxesHelper`/`hideAxesHelper` → `axesHelperEnabled` · `showBoundary`/`hideBoundary` → `boundaryEnabled` · `showAvatarHead`/`hideAvatarHead` → `avatarHeadEnabled` · `showNamePlates`/`hideNamePlates` → `namePlatesEnabled` · `showPath`/`hidePath` → `pathVisible` · `showEventToast`/`hideEventToast` → `eventToastEnabled` · `showControllerModal`/`hideControllerModal` → `controllerModalEnabled` · `showFullscreenButton`/`hideFullscreenButton` → `fullscreenButtonEnabled` · `showSpaces`/`hideSpaces` → `spacesEnabled` · `showScene`/`hideScene` → `sceneVisible` · `showSensorHud`/`hideSensorHud` → `sensorHudEnabled` · `showHeatmap`/`hideHeatmap` → `heatmapEnabled` · `showCloudPoints`/`hideCloudPoints` → `cloudPointsEnabled` · `enableAutoplay`/`disableAutoplay` → `autoplay` · `enableLoop`/`disableLoop` → `loopSession` · `enableDarkMode`/`disableDarkMode` → `darkMode` · `enableDarkModeForWidgets`/`disableDarkModeForWidgets` → `darkModeForWidgets` · `enableAmbientOcclusion`/`disableAmbientOcclusion` → `ssaoEnabled` · `enablePointsAlwaysOnTop`/`disablePointsAlwaysOnTop` → `pointsAlwaysOnTop`

### Chain: playback and camera

| Method | Viewer request |
|---|---|
| `playPlayback()` / `pausePlayback()` | play / pause; last one in a chain wins |
| `togglePlayback()` | toggle; two cancel out |
| `seekPlayback(timeMs)` | seek |
| `setPlaybackSpeed(1 \| 2 \| 4)` | setSpeed; other speeds rejected |
| `setCameraPose({ position, target, fovDeg?, orthoHeight? }, durationMs?)` | setPose |
| `resetCamera()` | reset |
| `frameObject(sdkId, durationMs?)` / `frameScene(durationMs?)` / `frameParticipant(durationMs?)` | frame an object / the scene / the participant HMD |

One camera move per chain (last wins). Playback requests wait until the session has a duration.

### Events

| Event | Detail |
|---|---|
| `ready` | `{ kind: 'scene' \| 'project' \| 'lobby', sessionIds }` |
| `error` | `{ message, detail }`: bad options, unknown config keys, refused key, viewer/camera/playback errors, 60 s start timeout |
| `keyExpired` | `{ status }`, when a string key is refused |
| `config` | Config after each change (no credentials) |
| `playback` | Playback state stream (250 ms throttle) |
| `camera` | Camera state stream (250 ms throttle) |
| `message` | Every viewer message, credentials removed |

### Errors and safety

- Nothing throws. Problems are logged with `[Cognitive3D Session Replay]` and emitted as `error`; the valid part of a change still applies. Tell users to watch the console for that prefix first when debugging.
- `apiKey` / `projectToken` passed to `updateConfig`/`getConfig`/`config` are rejected ("pass the key with updateKey()").
- No return value, event, property, shadow DOM, iframe URL or storage contains the key. DevTools can still see it in the `postMessage` and request headers, as with any browser credential; that's why scope and expiry (the token scenario) matter.

## Config fields

Accepted in `initializeApp({ config })`, `updateConfig({...})`, `{ config }` messages and the `?config=` URL value. Unknown keys are logged and dropped.

### Top level (integrator-facing)

| Field | Type | Default | Meaning | Chain |
|---|---|---|---|---|
| `controlType` | string | `followCamera` (session replay); `orbit` framed on the scene when there is nothing to follow (a robot session, or no gaze in any session) | Camera mode: `orbit`, `fly`, `firstPerson`, `followCamera`, `topDown`/`topdown`. Old names still map: `freeLook`→orbit, `fps`→fly, `thirdPerson`/`followUser`→follow. Resending an unchanged `controlType` (e.g. with a new elevation clip) does not override a mode the viewer picked in its own menu; only a different value switches the mode | `setCameraMode` |
| `camera` | object | — | See `camera` below | — |
| `renderConfig` | object | — | See `renderConfig` below | — |
| `verticalSliceAmount` | number 0–1 | `1` | Elevation clip. 1 = whole scene, 0 = floor only. UI's "50%" = `0.5` | `updateElevationClip` |
| `lookAtObject` | string | — | Frames the dynamic object with this sdkId, once | `focusObject` |
| `heatmapConfig` | object | `{ colorMap:'default', normalizationMethod:'minmax', gammaCorrection:0.55, … }` | Heatmap colors/normalization | `setHeatmapConfig` |
| `pointCloudConfig` | object | same as heatmap | Aggregation point colors/size/normalization | `setPointCloudConfig` |
| `captureScreen` | `{ enabled, fileName? }` | `{ enabled:false }` | Takes one screenshot | — |
| `hmdModelUrl` | string | — | Replaces head model glTF (advanced/demos) | — |

Viewer/dashboard-internal (don't set in embeds): `apiKey`/`projectToken` (SDK sets from `key`), `viewerMode`, `projectId`/`sceneId`/`versionId`, `queryParams`, `slicerQueryData`, `dynamicObjects`, `sceneConfig`, `sceneHeight`, `egoPreview`, `localScene`, `graphicsAPI`, `debug`, `performanceMonitor`, `iframeReady`.

### `camera`

| Field | Type | Default | Meaning |
|---|---|---|---|
| `cameraSensitivity` | number 0.1–20 (m/s) | `10` | How far keyboard moves, pans, zooms go |
| `cameraInitialization` | `{ position, target, fovDeg?, orthoHeight? }` | — | Opening view in viewer world space. Orbit/Fly use position, target, fovDeg; free top-down uses target, orthoHeight; HMD-following top-down only orthoHeight; First Person and Follow ignore it |
| `cameraBounds` | `{ enabled, min?, max? }` | Session replay: on (scene box) for a non-robot session with gaze in the default Follow Camera; off for a robot session, no gaze, or when the config / menu / camera API chose a camera. `{ enabled:false }` elsewhere | Keeps camera inside a box (First Person exempt). No `min`/`max` = scene box. Replaced whole on merge. An explicit `cameraBounds` (or `setCameraBounds` / `clearCameraBounds`) always wins over the automatic default. With bounds off, Orbit zooms through the pivot instead of stopping at it |
| `cameraControls` | `{ orbit?, fly?, topdown?, followCamera? }` | per mode | Per-mode tuning: orbit (`rotationSpeed`, `zoomSpeed`, `panSpeedMultiplier`, `minRadius`, `maxRadius`), fly (`moveSpeed`, `lookSpeed`), topdown (`moveSpeed`, `zoomSpeed`, `dragSpeed`, `blockX`, `blockZ`), followCamera (thresholds) |

### Renamed / removed (old embeds)

| Old | Now |
|---|---|
| top-level `cameraSensitivity` | `camera.cameraSensitivity` (old one dropped with an error) |
| top-level `initialCamera` | `camera.cameraInitialization` |
| top-level `cameraBounds` | `camera.cameraBounds` |
| `cameraSpeed` | removed; use `camera.cameraSensitivity` |
| `controlSettings` / `controlSettings.fps` | `camera.cameraControls` / `camera.cameraControls.fly` |

If a user's old config uses these, rewrite it and tell them why.

### `renderConfig`

| Field | Type | Default | Meaning |
|---|---|---|---|
| `ui` | boolean | `true` | Viewer's own UI (timeline, header, settings) |
| `autoplay` | boolean | `false` | Play once loaded |
| `loopSession` | boolean | `true` | Restart at the end |
| `darkMode` / `darkModeForWidgets` | boolean | `false` | Dark scene background / dark UI |
| `sceneVisible` | boolean | `true` | Scene geometry |
| `gridEnabled` | boolean | — | Floor grid |
| `legendEnabled` | boolean | `true` | Heatmap legend |
| `heatmapEnabled` | boolean | `false` | Aggregated heatmap (instead of point cubes) |
| `cloudPointsEnabled` / `cloudPointsSize` | boolean / 0–10 | `true` / per mode | Aggregation points and their size |
| `pointsAlwaysOnTop` | boolean | app widget only | Points drawn over geometry |
| `pathVisible` / `pathType` / `pathSize` | boolean / `'head' \| 'floor'` / 0–1 | — | Participant path (UI percent = value × 100) |
| `boundaryEnabled` | boolean | — | Play-area boundary |
| `spacesEnabled` | boolean | `false` | Saved spaces overlay |
| `avatarHeadEnabled` | boolean | `true` | Head model |
| `namePlatesEnabled` | boolean | `true` | Participant name plates (multiplayer) |
| `eventToastEnabled` | boolean | `false` | Event pop-ups |
| `controllerModalEnabled` | boolean | `true` | Controller-button overlay |
| `sensorHudEnabled` / `sensorHudWidgets` | boolean / string[] | `false` | Sensor readouts |
| `sceneVersionEnabled` | boolean | `true` | Scene version label |
| `fullscreen` / `fullscreenButtonEnabled` | boolean | `false` / off in session replay | Fullscreen and its button |
| `lightIntensity` | number (%) | — | Scene lighting |
| `ssaoEnabled` / `ssaoRadius` / `ssaoStrength` | boolean / number / 0–1 | `true` / `0.1` / `0.5` | Ambient occlusion |
| `sobelEnabled` / `sobelIntensity` | boolean / number | `false` / `1` | Edge darkening |
| `boundingBoxEnabled` / `axesHelperEnabled` | boolean | debug | Debug boxes and axes |
| `terrainLayer` / `buildingsMode` | string | — | Geo sessions: terrain layer, 3D buildings (`none`, `osm`, `photoreal`) |
| `maxFPS` / `resolutionFactor` / `distanceCulling` | number / number / `{ enabled, maxDistance }` | `120` / `1` / `{ true, 300 }` | Performance |
| `sliceClipY` | number | derived | Set `verticalSliceAmount` instead |
| `runQueryTimestamp` | number | — | Dashboard/configurator: re-runs the aggregation query |

### `pointCloudConfig` / `heatmapConfig`

| Field | Default | Values |
|---|---|---|
| `colorMap` | `default` | `default`, `inferno`, `jet`, `plasma`, `viridis`, `magma`, `cividis`, `turbo` |
| `normalizationMethod` | `minmax` | `minmax`, `percentile`, `logPercentile`, `log`, `cdf` |
| `gammaCorrection` | `0.55` | 0–1; higher brightens low-density areas |
| `percentileParams.min` / `.max` | `0.01` (heatmap `0`) / `0.99` | 0–1 clamps |
| `defaultPointSize`, `blendMode` (1 blend, 2 additive, 3 opaque), `tint` `[r,g,b]` | point cloud only | — |

## Customization quick map

| User says | Chain | Config |
|---|---|---|
| "Hide the UI / controls" | `hideUI()` | `renderConfig.ui: false` |
| "Autoplay" / "don't autoplay" | `enableAutoplay()` / `disableAutoplay()` | `renderConfig.autoplay` |
| "Loop" / "don't loop" | `enableLoop()` / `disableLoop()` | `renderConfig.loopSession` |
| "Dark mode" (+ "for the UI too") | `enableDarkMode()` (+ `enableDarkModeForWidgets()`) | `renderConfig.darkMode` (+ `darkModeForWidgets`) |
| "First-person / orbit / fly / follow / top-down camera" | `setCameraMode('firstPerson' \| 'orbit' \| 'fly' \| 'followCamera' \| 'topDown')` | `controlType` |
| "Elevation Clip 50%" | `updateElevationClip(0.5)` | `verticalSliceAmount: 0.5` |
| "Slower / faster camera" | `setCameraSensitivity(n)` | `camera.cameraSensitivity` |
| "Start from this view" | `setInitialCamera({ position, target })` | `camera.cameraInitialization` |
| "Keep the camera inside the scene" | `setCameraBounds()` | `camera.cameraBounds: { enabled: true }` |
| "Look at object X" | `focusObject('X')` or `frameObject('X')` | `lookAtObject` |
| "Show head path at 25%" | `showPath().setPathType('head').setPathSize(0.25)` | `renderConfig.pathVisible/pathType/pathSize` |
| "Floor grid" / "hide boundary" | `showGrid()` / `hideBoundary()` | `renderConfig.gridEnabled` / `boundaryEnabled` |
| "Heatmap, viridis" | `showHeatmap().setHeatmapConfig({ colorMap: 'viridis' })` | `renderConfig.heatmapEnabled`, `heatmapConfig.colorMap` |
| "Hide name plates" (multiplayer) | `hideNamePlates()` | `renderConfig.namePlatesEnabled: false` |
| "Pause and jump to 1:30" | `pausePlayback().seekPlayback(90000)` | `playback` |
| "Play at 2×" | `setPlaybackSpeed(2)` | `playback` |
| "Cheaper rendering" | `setMaxFPS(30).setResolutionFactor(0.75)` | `renderConfig.maxFPS/resolutionFactor` |
| "Fullscreen button" | `showFullscreenButton()` | `renderConfig.fullscreenButtonEnabled` |

Answer with a chain when the user is changing a live embed, a `config` object for the initial load.

## Troubleshooting

| Symptom | Likely cause / fix |
|---|---|
| `EmbeddableSessionReplay is not defined` | Script tag missing, blocked by CSP, or a wrong or stale version in the file name: the server answers `200 text/html` (not 404) and the console shows "Refused to execute script … MIME type ('text/html')". Check the current file name; allow `app.cognitive3d.com` in `script-src` and `replay.cognitive3d.com` in `frame-src` |
| Route returns 400 | Page didn't send `sessionIds` as a JSON array of 1–20 strings |
| Route returns 502 | Cognitive3D refused the mint: wrong Org Key, wrong project id, Org Key lacks permission (403), a bad body such as two subjects (400), or the project's token would be too large (400, see the rules of thumb). Run the curl from Step 1 |
| Viewer `error` 403 on a lobby | The page passed `lobbyId` with a JWT. Pass every player's session id instead |
| `ReferenceError: userMayViewSessions is not defined` | Intended. Write the authorization check |
| `error`: JWT expired / for another project | `expireInMinutes` too short with a string key, or wrong `projectId`. Use a key function |
| `keyExpired` event | A string key was refused. Use a key function or call `updateKey()` |
| Some lobby players missing | JWT lists only some session ids; list every player's session (max 20) |
| 60 s start timeout | Viewer never answered: wrong `viewerOrigin` when self-hosting, iframe blocked, or network |
| Config change ignored, error "unknown key" | Old field name (see "Renamed / removed") or a typo |
| Project session instead of scene | Only one of `sceneId` / `sceneVersion` given; `sceneVersion` is the version number, not its row id |

## Embed Configurator reference

Hosted at `https://replay.cognitive3d.com/embed/`. Sidebar sections:

1. **Authentication**: Credential tabs (Org Key / Project Key / JWT), environment, project. The configurator mints its own session-scoped JWT and re-mints when the picked session changes; a pasted participant/device JWT is used as is.
2. **Session Options**: scene, version, sample session(s), lobby.
3. **Rendering** and **Camera**: the `renderConfig` / `camera` fields above, applied to the live preview.
4. **Preview Config Code**: type any `updateConfig` object or chain and **Submit Config** to run it on the preview. Good for users to try chains before pasting them.
5. **Aggregation Data**: heatmap / point-cloud queries (needs an Org Key allowed to mint a Project Key).
6. **Compare** session type, with **Playback API** and **Compare API** panels: previews the `/compare` grid (clips from up to 16 sessions side by side). **Not supported by the Embed SDK yet**; see the note under "Low-level".

Footer buttons generate code with the form's values:

- **Example Code: Embed iframe**: three steps (install script with Download link, element, `initializeApp`) using the picked session ids.
- **Example Code: Generate JWT (backend)** / **Generate Project Key (backend)**: block 1 (module, or curl) + block 2 (route) in Express / Next.js / Fastify / Node.js tabs, plus the three JWT scopes.

When a user wants their exact values, point them at these buttons, or generate the same code here from their inputs.

## Low-level: raw URL and postMessage

For cases the SDK doesn't cover (non-browser hosts, a no-JS iframe for internal use, debugging). The SDK builds exactly these URLs and messages.

**URL formats** (`sessionIds` and `config` are `encodeURIComponent(JSON.stringify(...))`):

```
https://replay.cognitive3d.com/scene/{sceneId}?projectid={projectId}&version={versionNumber}&sessionIds={…}&config={…}
https://replay.cognitive3d.com/project/{projectId}?sessionIds={…}&config={…}
https://replay.cognitive3d.com/project/{projectId}/lobby/{lobbyId}?config={…}
```

Other query params: `apiTokenMode=true` (wait for a key by `postMessage`), `sessionId` (numeric deep link), `versionId`, `selectedSessionId` (viewer-written), `mode`, `debug`. A key in `config.apiKey` in the URL works but leaks into history, logs and shared links; only for internal use.

Static iframe: `<iframe src="{url}" width="100%" height="600" frameborder="0" allow="autoplay; fullscreen; xr-spatial-tracking"></iframe>`.

**Compare grid (not in the SDK):** `/compare?projectId={id}&sessionIds={…}&clipIds={…}` plays clips side by side, driven by `{ compare: … }` messages. The Embed SDK has no compare support, so don't invent `initializeApp` options or chain methods for it. If a user needs it, point them at the Embed Configurator's Compare session type and its Compare API panel, and suggest contacting Cognitive3D support for the message contract, rather than documenting it here.

**Parent → iframe**: `{ config: {...} }` replaces the config (`{ config: { apiKey } }` or `{ config: { projectToken } }` alone merges the key in); `{ jumpToTimestamp: ms }`; `{ roomData: {...} }`.

**Iframe → parent**: `{ iframeReady: true }`, `{ clientConfig }` (resolved config), `{ tokenRequired: true }`, `{ tokenRefreshRequired: true, status }`, `{ viewerError: { error } }` (403, load error, version mismatch), `{ eventList, sensorList }`, `{ roomError }`.

Always post to the exact viewer origin (never `'*'`) and check `event.source === iframe.contentWindow && event.origin === viewerOrigin` on receipt.
