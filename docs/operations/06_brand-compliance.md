# Brand compliance audit

State of the Kirin rebrand before anything is distributed. Run the checks below
after each rebranding change; the list is the gate, not a one-time report.

Last audited: 2026-11-29, `main` after the identity, env, copy, and README batches.

## Done

| Area                                                                                   | State                                                 |
| -------------------------------------------------------------------------------------- | ----------------------------------------------------- |
| App display name, product name, Linux desktop entry, `appId`, artifact names           | `Kirin` / `com.waswuz.kirin` / `Kirin-*`              |
| Mobile `appName`, `slug`, schemes, iOS bundle id, Android package                      | `Kirin*`, `kirin[-dev                                 | -preview]`, `com.waswuz.kirin[.dev | .preview]` |
| Electron protocol schemes, CORS allowlist, app-link regex                              | `kirin://`, `kirin-dev://`                            |
| Env prefix                                                                             | `KIRIN_*`                                             |
| Data directory                                                                         | `~/.kirin` (no migration from `~/.t3`)                |
| User-facing copy in web, desktop, mobile, shared client runtime, server messages       | `Kirin` (was `T3 Code`)                               |
| i18n catalogs                                                                          | regenerated, `vp run i18n:check` passes               |
| Lint allowance for the product name                                                    | `Kirin` added to `PROPER_NOUNS`                       |
| README                                                                                 | rewritten; no upstream download/store/community links |
| Unofficial-fork notice, MIT notice, third-party notice pointer                         | `NOTICE`, README banner, in-app licenses page         |
| Product URLs (`homepage`, `DESKTOP_DOWNLOAD_URL`, `MOBILE_APP_URL`, `HOSTED_APP_HOST`) | `https://kirin.waswuz.com`                            |

## Remaining

| Area                             | What is left                                                                                                                                                                                                                                                                         | Blocks distribution?                                                   |
| -------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------- |
| Icons and logos                  | `assets/**` still ships T3 artwork; Icon Composer sources use the T3 vector mark. `apps/web/public` icons are copied from them.                                                                                                                                                      | Yes                                                                    |
| Package names                    | `@t3tools/*` (4 681 files) and the `t3` npm package name                                                                                                                                                                                                                             | No, but user-visible in errors and docs                                |
| CLI name                         | binary `t3`, `t3 service`, systemd unit `t3code.service`, `/etc/t3code/`, `~/.kirin/bin/t3`                                                                                                                                                                                          | Yes for shipped docs; rename needs the CI workflows in the same change |
| CI workflows                     | `.github/workflows/*` still uses `T3CODE_*`, `--filter t3`, `--filter=@t3tools/...`, `apps/server/dist-exe/t3` (10 files)                                                                                                                                                            | Blocks the rename; needs a token with `workflow` scope                 |
| Relay / Clerk / hosted web       | `KIRIN_RELAY_URL`, `relyingParty: clerk.t3.codes`, `app.t3.codes`, `T3 Connect`, `T3 Chat`, `T3 Account`                                                                                                                                                                             | Yes: the app points at T3 infrastructure                               |
| Legal documents                  | mobile legal links and the privacy description still point at T3 policies; no waswuz privacy/terms exist yet                                                                                                                                                                         | Yes                                                                    |
| Marketing site                   | `apps/marketing` is the upstream site, including T3 privacy/security/terms text                                                                                                                                                                                                      | Yes                                                                    |
| Translations                     | new copy has English text in the 10 non-English locales                                                                                                                                                                                                                              | No                                                                     |
| Native and packaging identifiers | module prefixes `t3-*`, D-Bus `com.t3tools.SnapShot`, `com.t3tools.T3Code.KdeCapture.desktop`, GNOME extension ids, `t3code-backend-recovery`, preview partitions `persist:t3code-preview-`, telemetry `serviceName: t3code-desktop`, AUR `t3code-bin`, `installer.nsh` legacy names | No (internal), but they leak in diagnostics and packages               |
| `docs/`                          | install/store/hosting pages still describe the upstream product; README marks them as upstream-only                                                                                                                                                                                  | Yes for published docs                                                 |
| Pre-existing test failures       | `evals/mcp-tool-use/run.test.ts`, `apps/desktop/src/wsl/DesktopWslEnvironment.test.ts` (1 case) fail on upstream `main` too                                                                                                                                                          | Not brand-related                                                      |

## Checks

```bash
# No upstream brand left in shipped app copy
git grep -n 'T3 Code' -- 'apps/*/src' 'apps/*/app.config.ts' 'packages/' ':!*test*' ':!*translations*'

# No upstream env prefix left
git grep -l 'T3CODE_'

# No upstream data dir left in code
git grep -n '/\.t3["/]' -- 'apps' 'packages' 'scripts'

# Every remaining upstream domain, grouped by area
git grep -l 't3\.codes' -- 'apps' 'packages' 'scripts' 'docs'

# Package scope rename progress
git grep -c '@t3tools/'
```

## Gate before any public build

1. `git grep` checks above return nothing for shipped surfaces (icons included).
2. A build made from a clean clone carries the Kirin name, icon, and legal links,
   and `Settings → About → Legal` shows our policy text, not T3's.
3. `LICENSE` still carries the upstream MIT notice, and `NOTICE` plus the in-app
   licenses page are present in the built app.
4. Relay/Clerk/hosted-web decision recorded in #6, with `TODO(#6)` markers removed.
5. Store listing, package metadata, and CLI name consistently say Kirin, with no
   implication of affiliation.
