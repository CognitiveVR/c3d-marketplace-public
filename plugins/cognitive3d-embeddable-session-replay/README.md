# cognitive3d-embeddable-session-replay Claude Code Plugin

A [Claude Code](https://docs.anthropic.com/en/docs/claude-code) plugin that helps you embed a [Cognitive3D](https://cognitive3d.com) Session Replay in your own website, customer portal or internal dashboard.

## What it does

Activates the `cognitive3d-embeddable-session-replay` skill, which takes Claude from nothing to a working embed, backend to frontend:

- **Token scenario** — picks the narrowest credential for what your viewers should see: specific sessions, a participant's own history, a shared device, a whole project for an internal dashboard, or local testing
- **Backend** — writes the module that mints a scoped embed token (`POST /v0/projects/{id}/srEmbedTokens`) or holds a read-only Project Key, plus the `GET /api/session-replay-token` route for Express, Next.js App Router, Fastify or plain Node, with curl to verify your key first
- **Frontend** — the versioned Embed SDK script, the `<c3d-session-replay>` element, and `initializeApp` with a key function that calls your route, so no key ever sits in page source
- **Runtime control** — `updateConfig` objects and chains ("hide the UI", "Elevation Clip 50%", "first-person camera", "pause and jump to 1:30"), events, playback and camera state, session switching, key refresh and `destroy()`
- **Framework patterns** — a React component, and the same load-once / initialize / destroy pattern for Vue, Svelte and Angular
- **Reference** — every SDK method, event, config field, renamed field, Embed Configurator section, and the low-level replay URL / `postMessage` protocol
- **Troubleshooting** — maps symptoms (400/403/502 from the route, `keyExpired`, start timeouts, CSP blocks) to causes

Safety rules are built in: your Organization Key stays on the server, tokens are scoped and short-lived, the route always needs your own authorization check, and Claude never echoes full keys or tokens back.

## Installation

### From the Cognitive3D Public Marketplace (Recommended)

```
/plugin marketplace add CognitiveVR/c3d-marketplace-public
/plugin install cognitive3d-embeddable-session-replay@c3d-marketplace-public
```

### Local (development)

```bash
claude --plugin-dir ./plugins/cognitive3d-embeddable-session-replay
```

## Usage

The skill activates automatically when you ask about embedding a session replay. You can also invoke it directly:

```
/cognitive3d-embeddable-session-replay
```

Example prompts:

> "Walk me through embedding session replay in our Next.js customer portal. Each customer should only see their own sessions."

> "Internal ops dashboard, everyone can see the whole project. What's the simplest secure setup?"

> "Give me an updateConfig chain that hides the UI, uses first-person camera, and pauses at 1:30."

> "Our old embed uses `cameraSpeed` and `thirdPerson`. What do I change?"

> "What does the `keyExpired` event mean and how do I handle it?"

## Prerequisites

- A Cognitive3D project with recorded sessions (a data-recording SDK integrated and a scene uploaded). The `cognitive3d-sdk-implementation` plugin in this marketplace covers that part.
- An **Organization Key** that may mint embed tokens: [Cognitive3D Dashboard](https://app.cognitive3d.com) → Organization Settings → Manage API Keys → Create API Key (Read-Write). Keep it in your backend's secret store, never in a browser or a repository.
- A backend you can add one route to. The skill writes it for Node.js frameworks and explains the same logic for Python, Go, Java or .NET.

The [Embed Configurator](https://replay.cognitive3d.com/embed/) is the quickest way to find your project, scene and session ids and to preview config changes before you paste them.

## Contributing

Found a config field that changed or an example that no longer works? Pull requests and issues are welcome.

## License

MIT
