> **This repository is an unofficial fork.** Kirin is an unofficial fork based on the
> T3 Code source code. It is not affiliated with, endorsed by, or maintained by
> T3 Tools, Inc. The T3 Code name, wordmark, logos and application icons are
> trademarks of T3 Tools, Inc. The source code is used under the [MIT License](./LICENSE);
> see [NOTICE](./NOTICE), [TRADEMARK.md](./TRADEMARK.md) and the in-app
> **Settings → About → Legal → Open source licenses** page.

<h1 align="center">Kirin</h1>

<p align="center">A control plane for coding agents, on your machine.</p>

Kirin runs the coding agents you already have installed and gives them one
interface. Start a thread at your desk, then approve the next step from your
phone. One server serves every client, and each thread can work in its own git
worktree.

It drives Claude Code, Codex, Cursor, OpenCode, Grok Build, Antigravity, Kiro, Pi,
Muse Code, fx, and any [ACP](./docs/user/providers-acp.md) agent.

## Status

Early alpha, internal builds only. There are no public releases, app store
listings, install scripts, or hosted service for Kirin yet. Build from source.

## What you get

- **Your own subscriptions.** Kirin does not resell tokens; it drives the agents
  you are already signed in to.
- **Every agent in one place.** Change models mid-thread.
- **Desktop, web, and mobile.** One server, the same threads everywhere.
- **Git built in.** Per-thread worktrees, diff review, commit and push.
- **Local first.** Agents run on the machine that hosts the server.

## Build from source

Requirements: [Vite+](https://viteplus.dev/guide/) (`vp` installs the Node version
pinned in `package.json`), plus the platform packages listed below.

```bash
curl -fsSL https://vite.plus | bash
vp i
```

Verified on Linux (x86_64, Node 26.13.1 via `vp`, pnpm 12.14.0):

| Target                   | Command                                                 | Output                                |
| ------------------------ | ------------------------------------------------------- | ------------------------------------- |
| Server + bundled web app | `vp run --filter t3 build`                              | `apps/server/dist/bin.mjs`            |
| Run the server           | `node apps/server/dist/bin.mjs`                         | serves web + API                      |
| Web app only             | `vp run --filter @t3tools/web build`                    | `apps/web/dist`                       |
| Desktop JS bundle        | `vp run build:desktop:bundle`                           | `apps/desktop/dist-electron/boot.cjs` |
| Desktop app + installer  | `vp run build:desktop` then `vp run dist:desktop:linux` | requires the Linux packages below     |

### Linux packages for the desktop build

```bash
sudo apt-get install -y build-essential libsecret-1-dev pkg-config imagemagick \
  libgtk-3-0t64 libnss3 libasound2t64 libgbm1
```

Without `libsecret-1-dev` the desktop build stops at the browser-secret helper;
the server, web, and desktop JS bundles still build.

### Development

```bash
vp run dev          # server + web
vp run dev:desktop  # Electron
```

Agent working rules, ports, seeding, and per-package commands live in
[AGENTS.md](./AGENTS.md) and [docs/operations/00_development.md](./docs/operations/00_development.md).

## Documentation

Upstream documentation is kept under [`docs/`](./docs/README.md) because the code
is still largely the same. Treat install, store, and hosting instructions there as
**describing the upstream product, not Kirin** until they are rewritten.

## Contributing

This fork is not taking upstream contributions. Follow [AGENTS.md](./AGENTS.md)
for local development; the upstream review policy in
[CONTRIBUTING.md](./CONTRIBUTING.md) applies only to the T3 Code project.

## License and attribution

Source code: [MIT License](./LICENSE), copyright notice kept verbatim from the
upstream project. Third-party components and assets keep their own licenses; the
authoritative list ships in the app under **Settings → About → Legal → Open source
licenses** and is generated from
[`third-party-licenses.config.json`](./third-party-licenses.config.json).

Kirin's own branding replaces the upstream name, wordmark, logos and icons as that
work lands. Attribution and trademark terms: [NOTICE](./NOTICE) and
[TRADEMARK.md](./TRADEMARK.md).
