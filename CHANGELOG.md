# Changelog

Dated record of Hermes Agent upgrades applied to a single production
host. See [`README.md`](./README.md) for format and privacy policy.

---

### 2026-11-30 09:00 — Release Watcher: v0.23.4 and v0.23.5 both landed and are already installed (v0.23.3 → v0.23.5 on 11/28 19:44 EST); parked profile patch re-applied, CORS patch retired on purpose

**Status:** Digest only. No `hermes update` at this fire; no gateway or dashboard restart
performed.

**Monitor fire:** `latest=v0.23.3 installed=v0.23.3 behind=0` → `latest=v0.23.5
installed=v0.23.5 behind=0`.

**Releases in the window** (both patch rollups — curated notes still deferred to v0.24.0):
- **v0.23.4**, published 2026-11-24T08:17:06Z (tag commit `8fc03744473`): 1,122 non-merge
  commits across 1,316 files (+96,873 / −6,703), 229 merged PRs, 281 closed issues. Named in
  the body: `hermes gateway migrate --backends` to move an old dashboard/serve backend onto
  the gateway, `hermes plugins config` for editing plugin settings from the terminal,
  configurable skill index description length (`skills.index_desc_limit`), and managed-scope
  config now honored by the security and URL-safety reads (desktop/streaming work in the
  same window is out of scope for a headless host).
- **v0.23.5**, published 2026-11-28T03:20:13Z (tag commit `a428f5344f77`): 1,262 non-merge
  commits across 1,146 files (+57,989 / −5,346), 338 merged PRs, 92 closed issues. Named in
  the body: a bounded default-plugins preflight before the local gateway starts; new plugin
  API surfaces (turn origin, session creation, cron scheduling, gateway silence helpers);
  plugin work now bound to the right profile when a profile is renamed, moved or removed;
  `read_file` tailing with a negative offset and directory listing; `search_files` saying
  when a content search is the whole answer; idle gateway chats compacting in the background.

**Upgrade timeline:** receipt `update_20261129_004403…`, outcome **`partial`**, 11/29
00:44:03Z → 00:49:15Z (19:44–19:49 EST 11/28). Pre `caafe538` (0.23.3) → post `a428f534`
(0.23.5). The only failed step is `local_changes_stash` — "parked: 57e429ca (restore hit
conflicts)". Pull, deps, build (TUI + web UI) and restarts all succeeded; gateway restarted
19:45:45 EST and dashboard 19:49:09 EST; the fleet reports 0.23.5 `current`. A pre-update
backup was taken; `updates.pre_update_backup` is still configured `off`, so future runs are
unprotected by default.

**Verified this fire:** HEAD == `v0.23.5` tag commit (`git describe` clean), so `behind=0`
is correct by design. The working tree shows exactly one modification — the
`.hermes` → `default` normalization in `normalize_profile_name()` (7 insertions), byte-for-
byte the same hunk as in the parked stash. The stash's second hunk (the blanket
loopback-origin allow in `web_server_boundary.py`) is correctly **absent** and must stay
absent: v0.23.5 scopes origin acceptance through `is_trusted_local_origin()`, and the old
patch would re-open what upstream now deliberately rejects. `active_profile` is absent
(= default); the cron store heartbeat is fresh; all six profiles report a running gateway.

**Outstanding (Matt / maintenance window):**
1. `state.db` is **2.2 GB** — still `hermes doctor`'s single issue. `sessions.auto_prune`
   is `false`; `hermes sessions optimize-storage` needs a gateway-stopped window (the
   current on-disk index is on the older layout).
2. Stale `- messaging` entry in `platform_toolsets.cli` in root (`:624`), daily (`:645`) and
   reviewer (`:594`) — `messaging` is not a toolset; delete the lines to silence config
   validation.
3. Catalog plugin update pending: `homeassistant` (`610da681bc9d` → `f814c83d0709`) in
   default; `honcho` is current everywhere after the 11/28 refresh.
4. Five user-modified bundled skills kept by the updater (`blocked-page-recovery`,
   `hermes-agent`, `himalaya`, `microsoft-office`, `pdf`); `hermes-agent` remains the stale
   one (local 2.2.0 vs stock 3.3.0) — back up local-only scripts/templates before
   `hermes skills reset hermes-agent`.
5. Parked stash `57e429ca` and the older autostash entries are kept as safety copies; the
   untracked local draft `2026-11-28-v0.23.5.md` records the full 11/28 procedure (kept
   local — it names the host, which this public record must not).

---

### 2026-11-23 09:00 — Release Watcher: v0.23.2 and v0.23.3 both landed and are already installed (v0.23.1 → v0.23.2 on 11/17, → v0.23.3 on 11/20 06:57 EST); both local patches intact, `gh` credential repaired, storage/plugin chores outstanding

**Status:** Digest only. No `hermes update` run at this fire; no gateway or dashboard
restart performed.

**Monitor fire:** `latest=v0.23.1 installed=v0.23.1 behind=0` → `latest=v0.23.3
installed=v0.23.3 behind=0`.

**Releases in the window** (both stub-note rollups — curated notes still deferred to v0.24.0):
- **v0.23.2**, published 2026-11-16T20:59:18Z (tag commit `ae2a81ccc00e`): 7,918 non-merge
  commits across 5,211 files (+239,733 / −22,788), 1,989 merged PRs, 940 closed issues.
  Fleet-relevant items named in the body: durable subagents that survive a gateway
  restart/crash and can be continued on their own conversation; one prompt-cache clock per
  session; `hermes fallback check` (verified working here); `hermes update --force` to stop
  gateways at once instead of draining; per-job cron options (`wrap_response`, `--continuity`);
  new plugin APIs (`ctx.fork_session`, `ctx.redact_text()`, `ctx.register_idle_task`);
  compatibility shims across module moves. Security: GHSA-p22p-9ph6-gmrh /
  CVE-2026-130164 (High) — Bot Desktop `env` allowlisting when running inside a docker/ssh
  terminal backend (not our posture; landed harmlessly).
- **v0.23.3**, published 2026-11-20T00:34:38Z (tag commit `caafe5389ae5`): 1,657 non-merge
  commits across 3,948 files (+222,379 / −96,154), 370 merged PRs, 60 closed issues.
  Named in the body: prompt-cache lifecycle controller (warm through long tool runs, compact
  idle chats before the 1h cache expires, `prompt_caching.cache_ttl` default `auto` — Anthropic-only,
  no effect on ollama-cloud); compaction now archives the tool results it drops; proactive
  tool-result prune on by default; storage layer split behind a persistence interface with its
  SQLite backend (this is why both updates told us to rebuild the search index); a large batch
  of new plugin-catalog entries.

**Upgrade timeline** (`logs/update.log`): 11/17 attempts at 09:13 and 09:20 landed
`✓ Update complete! (v0.23.1 → v0.23.2)` at `:2561` (`ae2a81ccc0`), but the run itself was
later reported as "interrupted before it finished (last stage: build)". The 11/20 11:57:46
run resolved stable **v0.23.3** (`caafe5389ae5`), autostashed and **restored** both local
patches ("Local changes were restored on top of the updated codebase"), cleared 181 stale
`__pycache__` dirs, rebuilt TUI and web UI, restarted the paused gateway, logged
`✓ Update complete! (v0.23.2 → v0.23.3)` at `:2651` and `✓ Restarted hermes-dashboard` at
`:2660`. Profile configs migrated v53 → v54.

**Verified this fire:** HEAD == `v0.23.3` tag (`git describe` clean) so `behind=0` is correct
by design. `git status` shows exactly `M hermes_cli/profiles.py` + `M
hermes_cli/web_server_boundary.py`, anchors grep clean. `~/.hermes/active_profile` absent
(= default). Gateway PID 1326555 started 11/22 22:31 EST, i.e. running the 11/20 code;
dashboard ActiveEnter 11/20 12:03 EST (the updater's own restart). All 6 profiles report
`deepseek-v4.1-flash:1017`; `auxiliary.vision = inkling-2-small` in root + all 6 profile
configs. Cron ticking (jobs.json 09:01, executions.db 09:00). `hermes fallback check`: 6/6
nous-portal free fallbacks "ready (static)". **Dead-credential item from 11/16 is closed:**
`gh auth status` shows a valid token (BenkoMatt, full repo scopes) and `Work Log GitHub
Sync` last ran ok 11/22 22:00.

**Outstanding (Matt / maintenance window):**
1. `state.db` is **2.1 GB** — `hermes doctor`'s single issue. `sessions.auto_prune: false`
   (`config.yaml:561`, retention 90 d). `hermes sessions optimize-storage` (search index
   layout changed twice) wants a gateway-stopped window; `hermes doctor --fix` can flip
   auto_prune.
2. Stale toolset in `platform_toolsets.cli`: `- messaging` in root (`:624`), daily (`:628`)
   and reviewer (`:594`). `messaging` is no longer a toolset — config validation warns
   "unknown toolset 'messaging' — did you mean 'hermes-cli'?" and `toolsets.py` has no such
   key (there is deliberately no agent-callable `send_message`). Delete the line.
3. Catalog plugin updates pending in every profile: `honcho` (all 6) + `homeassistant`
   (default/daily/reviewer) → `hermes plugins update`.
4. Six user-modified bundled skills were kept by the updater. `hermes-agent` is the stale
   one: local v2.2.0 vs stock 3.3.0 (references restructured, 19 stock vs 12 local). Back up
   its local-only bits (`scripts/web-ui-check-ports.sh`, `scripts/web-ui-smoke-test-webui.sh`,
   `templates/web-ui-docker-compose.yml`) then `hermes skills reset hermes-agent`.
5. Four autostash entries older than 7 days (oldest 2026-06-22) — review/`git stash drop`.
6. `Skill store drift watch` (90bddc5ecd0f) still `delivery_failed` to `telegram:8849247251`
   (Telegram not enabled on this gateway) — repoint with `hermes cron edit … --deliver` or delete.

**Skill patch applied:** `hermes-release-research` 1.3.0 → 1.3.1 — replaced the 11/16
"dead `gh`" guidance with the verified-repaired status (and the `gh auth status` first step).

---

### 2026-11-16 09:00 — Release Watcher: v0.23.1 rollup landed and is already installed (11/10 11:12 EST, v0.23.0 → v0.23.1); update run finished code but was interrupted at the deps stage

**Status:** Digest only. No `hermes update` run at this fire. No gateway/dashboard
restart performed (a host reboot at 11/15 13:19 EST had already restarted both).

**Monitor fire:** `latest=v0.23.0 installed=v0.23.0 behind=0` → `latest=v0.23.1
installed=v0.23.1 behind=0`. Release v0.23.1 published 2026-11-10T01:42:15Z
(19:42 EST 11/09), author teknium1, tag commit `3b4215785882` (committed 11/09
16:24 PT). It is a patch rollup: **2,578 non-merge commits across 2,781 files
(+151,690 / −62,595), 618 merged PRs, 409 closed issues**, with curated notes
deferred to v0.24.0. The one headline fix — and the reason the tag exists — is
the plugin-catalog size cap raised **2 MiB → 16 MiB** (#151860, fixes #151856):
since the catalog went live on 11/09 the published `plugin-catalog.json` exceeded
the client cap, so every `hermes plugins install` silently fell back to the
catalog shipped with the release.

**The upgrade happened 2026-11-10.** Reflog:
`checkout: moving from 2bd378ed1b8d to 3b4215785882` at 11:12:27 EST. Run at
`logs/update.log:2409` (11:09:19) resolved `stable v0.23.1`, autostashed the two
local patches, cleared 165 stale `__pycache__` dirs, rebuilt TUI and web UI, and
logged `✓ Code updated!` (11:12). **The run then died at the deps stage** — the
next attempt (`:2453`, 11:21:47) reports "previous update … interrupted before it
finished (last stage: deps)" and itself failed at channel resolution with the
known `git ls-remote --tags` 60 s timeout (`:2459`), so the Python dependency
refresh was never completed by the updater. Verified this fire: repo venv
`pip check` → "No broken requirements found"; runtime imports resolve; `hermes
--version` reports `v0.23.1 (2026.9.24) · stable · local 3b4215785882` on both
the repo venv (py3.11.15) and the runtime shim (py3.14.9). No visible breakage,
but the deps stage should be re-run by a clean `hermes update` next window.

**Local patches survived.** `git status` shows exactly
`M hermes_cli/profiles.py` + `M hermes_cli/web_server_boundary.py`, both anchor
lines grep clean (`stripped == _get_default_hermes_home().name`,
`Loopback origins match the REST CORS posture`). Update log confirms
"Local changes were restored on top of the updated codebase" (not parked).

**Post-update chores — verified clean unless noted:** `~/.hermes/active_profile`
absent (= default); dashboard ExecStart keeps `--open-profile default`; rogue
user-level `hermes-gateway-daily` unit not found; cron ticker heartbeat fresh
(09:00:34); `hermes doctor` shows all 6 profiles on a running gateway at
`deepseek-v4.1-flash:1017`. Outstanding: `state.db` 2.0 GB (+41 MB WAL) —
`optimize-storage` still needs a gateway-stopped window.

**New this fire — dead GitHub credential:** `hermes doctor` flags `GITHUB_TOKEN`
in `/root/.hermes/.env` as expired/revoked, and `gh auth status` reports the
token in `/root/.config/gh/hosts.yml` invalid. Effects: every `gh` call 401s
(this watcher's `gh release list` falls back to the unauthenticated
`api.github.com` path), and **`Work Log GitHub Sync` cron exited 128 at 11/15
22:00** — almost certainly the same credential. Fix needs Matt:
`gh auth login -h github.com` (or drop `GITHUB_TOKEN` from `.env` entirely).

**Also spotted (unrelated to the release):** `Skill store drift watch`
(90bddc5ecd0f) ran fine at 08:15 but its result was not delivered — it targets
`telegram:8849247251` and the Telegram platform is not enabled on this gateway.
Repoint with `hermes cron edit 90bddc5ecd0f --deliver <target>`.

**Channel state:** HEAD == `v0.23.1` tag (`describe --tags` clean), so the
monitor's `behind=0` is correct by design; upstream `main` is +8,071 commits
(normal for the stable channel — this repo rolls up thousands of commits per
release). `rc.9-v0.23.2` was tagged 11/16, so the next stable patch is close;
take it via `hermes update` when it ships.

**Skill patch applied:** `hermes-release-research` 1.2.0 → 1.2.1 — documented
stable-channel behind semantics (HEAD==tag ⇒ behind 0; RC tags as the signal),
corrected the stale `--open-profile daily` post-update check to `default`, and
recorded the dead-`gh` fallback.

---

### 2026-11-09 09:00 — Release Watcher: v0.23.0 "The Hearth Release" landed and is already installed (11/06 09:22 EST, v0.22.7 → v0.23.0); both local patches auto-restored; post-update chores outstanding

**Status:** Digest only. No `hermes update` run at this fire — the upgrade
predates it by three days. No gateway/dashboard restart performed.

**Monitor fire:** `latest=v0.22.5 installed=v0.22.5 behind=0` →
`latest=v0.23.0 installed=v0.23.0 behind=0`. `gh release list` confirms
v0.23.0 as Latest (published 2026-11-05 21:32 UTC, tag commit `2bd378ed1b8`).

**The upgrade happened 2026-11-06 09:22:34 EDT** (reflog: `checkout: moving
from b200f5bc60e3 to 2bd378ed1b8d`). `/root/.hermes/logs/update.log:2389`:
`✓ Update complete! (v0.22.7 → v0.23.0) [detached @ 2bd378ed1b]`. The same log
records an earlier interrupted attempt on 11/04 (`last stage: build`) that the
11/06 run completed. Services: gateway `ActiveEnterTimestamp=Fri 2026-11-06
09:23:44 EST`, dashboard `09:34:35 EST`; both active at this fire.
`hermes doctor` shows all 6 profiles on a running gateway at
`deepseek-v4.1-flash:1017`.

**Local patches survived without intervention this time** — `git status`
shows exactly `M hermes_cli/profiles.py` and `M hermes_cli/web_server_boundary.py`,
and both anchor lines grep clean (`stripped == _get_default_hermes_home().name`,
`Loopback origins match the REST CORS posture`). The update-log
`local_changes_stash` step reported *restored*, not parked. Dashboard has
imported the patched boundary module since 11/06 09:34.

**Outstanding post-update chores (none blocking):**
1. **Storage** — `state.db` is 1.8 GB and the updater flagged the old search
   index layout (estimated ~60% reclaim). `hermes doctor` repeats it: enable
   `sessions.auto_prune` and run `hermes sessions optimize-storage` **offline
   (gateway stopped)**; a 1.8 GB-class WAL also needs `hermes doctor --fix`
   with the gateway down. Needs a Matt-approved restart window.
2. **Config drift** — `platform_toolsets.cli` still lists `messaging`, which
   v0.23.0 no longer ships as a built-in toolset; the update warned
   `unknown toolset 'messaging' — did you mean 'hermes-cli'?` Drop the entry
   (25 active / 2 paused cron jobs unaffected).
3. **Plugin updates** — the new catalog offers updates for `homeassistant`
   and `honcho` in the default profile; not applied (`hermes plugins update`).
4. **Stale autostashes** — 4 entries older than 7 days
   (20260622, 20260904, 20261005, 20261026); review with `git stash show -p`
   before dropping. stash@{0} is the 10/26 patch stash already re-applied by
   the 11/02 run.
5. **Dashboard unit advisory** — still lacks `RestartPreventExitStatus=78`.
   The suggested `hermes gateway install --system` repair rewrites the unit
   (would drop `--open-profile default`), so treat as low priority.
6. **Skill store** — bundled skills dropped 58 → 44 (Word/PowerPoint/Excel
   merged into `microsoft-office`; no stale office skills on disk here).
   `sync-skills.py --check` reports 128 differing files across profiles.
   Two live skills still name removed browser tools: `social-media/reddit-reading`
   (`browser_navigate` ×2) and `static-site-content-management`
   (`browser_navigate` + `browser_vision`) — v0.23.0 removed the ten
   `browser_*` tools in favour of `browser_exec`.

**Upstream drift:** 2,384 commits on `origin/main` since the v0.23.0 tag
(canary churn — 209 `feat(plugin-catalog)` bumps plus 138
`fix(gateway|cron|delegation|kanban|skills|providers|models)`). HEAD is
deliberately pinned at the tag, which is the intended stable posture.

**Addendum (same fire, independent re-verification after the entry above
was drafted):** the monitor script was re-run and re-parsed `latest=v0.23.0
installed=v0.23.0 behind=0`; `git describe --tags` = `v0.23.0`, HEAD =
`2bd378ed1b8`. Patch anchors re-confirmed at `hermes_cli/profiles.py:396`
and `hermes_cli/web_server_boundary.py:276`, with `git status` still showing
exactly those two modified files. `hermes-gateway` and `hermes-dashboard`
both `active` with `NRestarts=0` since 11/06 09:23:44 / 09:34:35 EST; all six
profile gateways report running. No second ticker: the user-level
`hermes-gateway-daily.service` is `not-found`/`inactive`, and the daily cron
store is being refreshed as a mirror of the global store (31 jobs global,
24 in the daily mirror, both mtime 09:02).

One correction to the line above: the update ran at **09:22 EST** — receipt
`update_20261106_142207_1378400_223fb63c084f4a348e220c5d8f4718a2.json` is
stamped in UTC (14:22:07Z), and DST ended 11/01.

**Cron repair performed this fire:** `Skill store drift watch`
(`90bddc5ecd0f`, created 11/05) had run four times without ever delivering —
it was created with a bare `deliver=telegram` while `platforms.telegram.
allowed_chats` is empty, so every run ended `delivery_failed` / "no delivery
target resolved". Re-pointed with `hermes -p default cron edit 90bddc5ecd0f
--deliver origin`, which resolved to the concrete origin chat
`telegram:8849247251` (read back from `jobs.json`). Next fire 11/10 08:15.
A manual run of `skill-drift-watch.sh` confirms there *was* something to
report: 128 differing files across profiles, plus two promote-by-hand
conflicts (`daily: email/tech-radar-digest`, `shared-skills:
byd-visual-watchdog-ops`).

Also noted, not touched: job `d87304842878` ("Restore Brave search backend
(Nov 1 reset)") sits in `blocked_config` and has never run.

---

### 2026-11-02 09:05 — Release Watcher: install caught up to v0.22.5 (10/26 night); the updater parked both local patches instead of restoring them — re-applied, CORS hunk re-ported to `web_server_boundary.py`

**Status:** Monitoring + patch recovery performed. No new release; no `hermes update` run.

**Monitor fire:** `latest=v0.22.5 installed=v0.22.2 behind=0` →
`latest=v0.22.5 installed=v0.22.5 behind=0`. Nothing shipped since v0.22.5
(10/23 01:28 EDT) — `gh release list` shows v0.22.5 as Latest, and
`HEAD..@{u}` is empty (HEAD is detached exactly at the tag, so `behind=0`
here is a pin, not a distance; the real check is HEAD == `bf0203a794a` =
the v0.22.5 tag commit, confirmed via `git describe --tags`).

**The upgrade happened 10/26 19:22 EDT** (reflog: `checkout: moving from
d923a5eb487a to bf0203a794a`). Receipt
`update_20261026_232212_4046194_ff6596b4c5034eb082f833df9921ed60.json`
records `outcome: "interrupted"`, `pre_update.version: 0.22.2`, and one step:

```
{"name": "local_changes_stash", "ok": false,
 "detail": "parked: 57c2e3394401f69308662653c28e8c36dd19f00b (restore hit conflicts)"}
```

So the 10/26 addendum's prediction landed exactly: the stale
`web_server_chat.py` hunks conflicted, the auto-stash **parked** the working
tree instead of restoring it, and the tree came out clean — meaning **both**
local fixes were absent from the running code from 10/26 19:22 until this run.
They were sitting intact in `stash@{0}`
(`hermes-update-autostash-20261026-232216`, 2 files, +20/−2, 4 patch markers).

**Action taken this run (patch recovery, per the 10/26 staging plan):**
1. `git apply --include=hermes_cli/profiles.py` of `stash@{0}` → the desktop
   `.hermes` normalization hunk is back at `hermes_cli/profiles.py:392`
   (`if stripped == _get_default_hermes_home().name: return "default"`).
2. `patch -p1 < patches/loopback-ws-origin-web_server_boundary.patch` → hunk #1
   at `web_server_boundary.py:214` (offset −5, as dry-run predicted). `.orig`
   backup removed; tree shows exactly the two intended modifications.
3. Verified: `py_compile` clean on both files; behaviour probe
   `normalize_profile_name('.hermes')` now returns `default` → `validate_profile_name`
   passes (**before today: `INVALID: '.hermes' is not a valid profile name`**).
   `git status --porcelain` = `M hermes_cli/profiles.py`, `M hermes_cli/web_server_boundary.py`.

**Restart debt (needs Matt — deliberately not done from a cron run):**
`hermes-dashboard.service` is active, PID 926294, up since 10/28 11:40 EDT,
serving `--host 100.115.26.73 --port 9119 --insecure --open-profile daily`
(Tailscale bind + flag intact). It imported the guard module **before** today's
patch, so the loopback WS-Origin acceptance is on disk but not in the live
process → one dashboard restart (not a gateway restart) is required to arm it.
Gateway PID 926443 (same 10/28 boot) is unaffected by either file.

**Severity assessment — no live breakage observed despite 7 days unpatched:**
- Desktop: the newest `profile_name='.hermes'` session (started 10/31 18:18,
  `source=desktop`, 99 messages) ran a context compaction on 10/31 23:38 with
  zero `does not exist` / `agent init failed` text in its transcript; the
  crash log (`profiles/daily/logs/tui_gateway_crash.log`) has not been written
  since 10/13. So the resolver path the desktop actually uses tolerated the
  unpatched tree — the fix stays re-applied as insurance, not because it was
  actively on fire.
- WS Origin: only bites when a remote dashboard + local Electron renderer pair
  presents `http://127.0.0.1:<port>` as Origin; nothing in the last 7 days shows
  that handshake failing.

**Doc fix:** `/root/.hermes/AGENTS.md` post-update check now greps
`web_server_boundary.py` for the loopback marker (the old `web_server_chat.py`
path false-alarms since the v0.22.3 refactor) and documents the
`parked (restore hit conflicts)` failure mode + the recovery commands.

**Housekeeping note:** `stash@{0}` was left in place (not dropped) — it is the
provenance copy for both hunks and costs nothing.

---

### 2026-10-26 09:00 — Release Watcher: v0.22.3/.4/.5 shipped since install; two same-day `hermes update` attempts failed `channel_unresolved` (missing release objects in the partial clone), now unblocked by a tag fetch

**Status:** Monitoring only. No upgrade performed (policy: updates need Matt).

**Monitor fire:** `latest=v0.22.2` → `latest=v0.22.5`, `installed=v0.22.2`.
`behind=0` is the script's stable-channel pin (HEAD is detached exactly at tag
`v0.22.2`; `HEAD..@{u}` is undefined), NOT a distance measurement. Real distance
`v0.22.2...v0.22.5` per GitHub compare: **3,291 commits ahead**.

**Releases:**
- **v0.22.3** (published 10/21 08:20 EDT; ~620 PRs, 2,911 non-merge commits,
  4,206 files, +360,278/−64,308). Relevant here: MCP `notifications/progress`
  streamed as live `tool.progress` events; plugin-declared OAuth clients;
  `hermes plugins update` offering every available update; `post_compaction`
  plugin hook; capabilities catalog; `sessions.auto_prune` back to **opt-in**
  with a one-time low-disk prompt (`/autoprune on|off|later|status`); big plugin
  catalog growth. Full curated notes are deferred to v0.23.0 by design.
- **v0.22.4** (10/21 14:49 EDT; 13 PRs). Small: plugin installs with no deps
  skip the consent prompt; approval-mode chip follows the active profile.
  Catalog: **bubblewrap** (bwrap terminal backend on Linux), Singularity,
  mcp-serve, agent-importers, inbox, workflow-record.
- **v0.22.5** (10/23 01:28 EDT; 81 PRs, 231 non-merge commits, 804 files,
  +35,212/−17,885, commit `bf0203a794a`). Relevant here: **pluggable delegation
  backends** (`delegation.backend`, per-backend settings under
  `delegation.backends.<name>`, per-task route fields incl. `service_tier`,
  switchable per session; the old built-in strategy becomes the bundled
  `plugins/delegation/default` backend); `hermes mcp serve` and the Singularity
  backend **leave core for plugins**; declared per-tool MCP costs +
  per-chat `spend_limit`; `hermes update` now **holds** a stable release it
  would refuse instead of offering it; **`hermes update` recovers paused
  gateways after a damaged `.git`**; dependency security bumps (Pillow 13).

**Critical operational finding — the install is currently update-blocked, and the
block is now cleared.** Two `hermes update` runs fired today (08:30 and 08:57 EDT)
and both ended `outcome: failed`, `stop_class: channel_unresolved`
(`/root/.hermes/logs/update_receipts/update_20261026_*.json`). `update.log`
lines 1961/1968 show the cause verbatim:

```
✗ Could not resolve the stable source channel: Command
['git','merge-base','--is-ancestor','bf0203a794a0…','d923a5eb487a…']
timed out after 10 seconds. No update was applied.
```

Diagnosis: this is the documented 10/15 timeout, but **deterministic rather than
a race**. The v0.22.5 tag commit did not exist in the checkout's object store
(`blob:none` partial clone, 720.70 MiB pack, 0 loose objects); probing an absent
object makes `merge-base --is-ancestor` walk the whole multi-pack store, which
cannot finish inside the hard 10 s cap. Every retry would have failed identically
until the release objects landed locally.

Unblocked at 09:01 EDT: the monitor's own tag refresh pulled v0.22.3/.4/.5
(`.git/FETCH_HEAD` 09:01). The same probe now answers in **0.03 s** (exit 1 =
"not an ancestor", i.e. not a downgrade). So the stable channel should resolve on
the next attempt. Do not report this as a corrupted repo — v0.22.5 ships the fix
for it ("an ancestry probe git never answered does not refuse the update" —
silence becomes an unknown relation decided by the GitHub comparison; plus the
tags-only refresh now gives up after 30 s, not 15 minutes). Chicken-and-egg: the
fix lives inside the release the failure was blocking, hence the manual unblock.

**Addendum 09:06 EDT (second watcher fire, same values) — the CORS patch will NOT
survive the update as-is: re-port is staged.** Verified by dry-running the local
working-tree diff against `origin/main` (`daec3cd4c6`) in scratch:
- `hermes_cli/profiles.py` hunk **applies** (succeeds at line 386, offset +3) —
  the desktop `.hermes` profile fix is still absent upstream and still portable.
- `hermes_cli/web_server_chat.py` **both hunks FAIL**. The v0.22.3-window
  refactor moved the WS Host/Origin guard out of that file:
  `_ws_host_origin_reason` is now a 6-line wrapper over
  `hermes_cli/web_server_boundary.ws_host_origin_reason` (new module, guard body
  at lines 197–223). The new body is byte-for-byte the old logic with **no
  loopback-Origin acceptance**, so the desktop-renderer fix is still required —
  it just has to land in the new module.
- Staged, dry-run-verified replacement patch:
  `/root/repos/Hermes-Update-Record/patches/loopback-ws-origin-web_server_boundary.patch`
  (1 hunk, `-p1`, no offset, applies + AST-parses against upstream). Apply it
  *after* `hermes update`, from `/usr/local/lib/hermes-agent`, then restart the
  dashboard so the old process stops serving the unpatched guard.
- Consequence for procedure: the updater's auto-stash restore will leave the old
  `web_server_chat.py` hunk unapplied (silently, or as a stash conflict). Budget
  for this instead of assuming "patches intact" — the AGENTS.md verification grep
  (`Loopback origins match the REST CORS posture` in `web_server_chat.py`) will
  now fail even when everything is correct, and must be pointed at
  `web_server_boundary.py`.

**Verified read-only this run:**
- Local source patches intact — `hermes_cli/profiles.py:391`
  (`stripped == _get_default_hermes_home().name`) and
  `hermes_cli/web_server_chat.py:198` (loopback CORS comment); `git status`
  shows exactly those two files modified. The updater auto-stash/restores them.
- No gateway restart debt: gateway PID 592796 (started 10/20 09:17) runs code
  `d923a5eb` = v0.22.2 = the tree on disk. (Contrast the 10/19 entry.)
- Dashboard is `hermes-dashboard.service` = **active/systemd**, PID 2279814, but
  the update plan classifies it `supervisor: manual-serve` / `restart_via:
  respawn-argv` with `code_sha: null`. That misclassification is exactly
  `fix(update): classify a systemd-owned serve/dashboard as systemd, not
  manual-serve` in v0.22.5, and until then it leaves a permanent
  `⚠ dashboard [daily] pid 2279814: manual restart still pending` line on every
  CLI invocation (`hermes_cli/update_serve_obligations.py:104`). Cosmetic today;
  verify it clears after the update.
- Disk: 79% used, **32 GiB free**; `state.db` 1.2 GB (+365 MB
  `state.db.recovered-1429` from 9/1). Above the new low-disk prompt thresholds
  (<2 GiB free, or <10% free with <20 GiB left), and `sessions.auto_prune: false`
  is explicitly pinned in config.yaml, so no auto-prune question can fire.
- `plugins.disabled: []` → the bundled `plugins/delegation/default` backend will
  load normally after the update; no isolation conflict.

**Skills identified for patching after any update:** `autonomous-ai-agents/hermes-agent`
(line 135 documents `hermes mcp serve`, which moves to a plugin),
`devops/security-audit/references/command-inventory.md`, and the delegation-tier
notes in `devops/hermes-environment-setup` +
`subagent-reliability/references/429-wave-playbook.md` (the
`tools/delegate_tool_config.py` per-spawn effort read is superseded by
`delegation.backend` routes, and an unknown `reasoning_effort` on a backend
route is now a tool error).

---

### 2026-10-19 09:12 — Release Watcher: v0.22.0/.1/.2 shipped Oct 13–15 and were installed by desktop-driven `hermes update` runs; current state verified (stable, 0 behind); monitor `behind` semantics patched for the tagged-release channel

**Status:** Monitoring only — no watcher-driven upgrade (policy unchanged; updates need Matt).

**Why the monitor fired:** the stored previous snapshot was still the garbled 10/12
capture (`latest=` empty / `unknown installed=v0.21.6 behind=0`). Current:
`latest=v0.22.2 installed=v0.22.2 behind=0`.

**Releases:**
- **v0.22.0 "The Threshold Release"** (published 10/13 23:21 EDT; ~24,200 commits,
  ~6,080 PRs, ~1.14M deletions since v0.21.0). Relevant here:
  - **Stable SemVer release channels are now the default** — we are on `stable`
    (`hermes --version` reports it + "Up to date"). `hermes update --set-channel
    main` remains for bleeding-edge; rollbacks are labelled and never auto.
  - **One gateway + one desktop backend per machine** — the supported topology;
    matches our multiplexed gateway (receipts confirm one gateway serving all
    7 profiles). No action.
  - **Memory providers moved into catalog plugins (incl. Honcho)** — auto-migrated
    with data intact; doctor: `honcho provider active`. Daily plugin-check receipts
    show a newer catalog pin for honcho (and homeassistant) → optional
    `hermes plugins update honcho` (Matt).
  - **`sessions.auto_prune` now defaults ON** (ended sessions idle 90d pruned at
    startup, VACUUM at 25% reclaimable, stale cron/kanban/subagent sessions
    closed) — **our config explicitly pins `auto_prune: false`; history stays
    protected.** Doctor's only real advisory: state.db 1.0 GB (1,982 sessions,
    142,505 messages) — bounded growth is a Matt decision; recommendation is to
    keep the archive (existing policy).
  - Retired idle/daily `session_reset` modes → ours is `mode: none` (doctor
    confirms); **`hermes sync` (Skill Sync) removed** — zero skill references
    (grep clean); bundled tirith scanner removed (built-in rules replace it); tool
    renames `todo→todo_list`, `cronjob→cronjob_manage`, `process→process_manage`
    (aliases kept — doctor still lists the old names).
  - **Cron:** self-healing schedules (a fire that never reached the model re-runs
    after 5/15/30 min; a slot skipped during a restart fires once; provider
    "retry-after" parks quietly) — directly addresses our documented ticker-stall
    misses; unpinned jobs follow the main model at fire time; quieter alerting
    (one alert/incident + `cron.failure_repeat_alert_hours`; `failure_deliver`
    reroute/mute); `--paused` and `--interpreter` job options; multiplexed
    per-profile env/secrets with positive-evidence delivery and secret redaction
    (matches 10/2 double-dispatch history).
  - **Kanban:** workers ride out provider trouble (failed turns retry in place;
    5xx/rate-limits requeue without burning retries — helpful with ollama-cloud);
    cards surface the worker's last output on failure and dispatch explains holds;
    new `kanban edit --title/--body/--priority`, `kanban create --body-file`,
    `kanban_schedule`, single workflow definition for columns.
  - **Delegation:** failed fan-out children surface at once; owner crash keeps
    finished child work; `delegation.fallback_providers` gives children their own
    provider chain; `child_timeout_seconds` measures inactivity.
  - **Security:** child processes no longer inherit adapter/dashboard secrets;
    sharper redaction (file reads/terminal mask .env secrets; `hermes config get`
    masks unless --raw; memory hand-offs scrubbed); owner-only files at rest
    (state.db 0600); zsh/dash pipe-to-shell and cloud-metadata fetches need
    approval; telemetry opt-in, default off. Codebase −34% (1.06M→698k lines),
    ~2.1k fewer fixed prompt tokens, ~19 tools lazy-load behind `tool_search`.
    Python 3.14 runtime (matches 3.14.7). Transient 503/529 provider failures
    retry in bounded visible cycles.
  - Not used here (skipped): onboarding/welcome free tier, hosted Connectors
    (stay off), one-click local models (CPU-only VPS), Bot Screen streaming,
    browser password fills, i18n catalog, MSIX/Store packaging, prompt caching
    (opt-in; ollama-cloud), webhooks/`cron_job` event routing (nothing configured).
- **v0.22.1** (10/14 19:59 EDT) — shipped from the wrong commit (unreleased
  gateway work leaked in; Store clients could stick "Connecting"). **Never pulled
  here** — receipts jump 0.22.0→0.22.2, so its known issue (0.22.1-gateway
  sessions not deletable in 0.22.2) does not apply.
- **v0.22.2** (10/15 04:21 EDT) — the 0.22.1 fix line: gateway starts again after
  a reboot despite PID recycling (relevant: systemd-supervised gateway on a
  rebooting VPS, #138594), long local-model turn fixes (N/A), httpx2/WhatsApp
  bridge/npm advisory bumps (now live), MS Store lane (N/A).

**Receipt timeline (desktop-driven; EDT):** 10/14 08:44 attempt from 0.21.7 fails
`channel_unresolved` (the documented stable-channel ancestry timeout) → 10/14
09:03 `--yes` retry lands 0.22.0 (e06df9c2) through apply/deps/build, then the
update process **dies during build** (detected+healed by the launcher's
early-recovery when retried 10/15 12:06 UTC) → 10/15 08:06 attempt fails
`channel_unresolved` again → 10/15 08:28–08:33 **success 0.22.0→0.22.2**
(d923a5eb, gateway+dashboard restarted) → routine success no-ops 10/16 08:17,
10/17 10:14, 10/18 20:49 (each re-stashes and restores the local patches cleanly;
10/18 also restarted the fleet onto current code). Note: `updates.pre_update_backup`
is `mode: off` — updates run WITHOUT pre-update snapshots; recovery rests on
autostash + early-recovery. Gateway was also systemd-stopped 07:32:50 and started
07:51:12 today (clean 14s drain, no update receipt — likely desktop/manual),
with overnight Telegram connect retries (5–8 attempts around 21:12, recovered)
and two async child-exit 255 warnings (02:06/02:48) — noise only.

**Post-update chore audit (all green, nothing re-applied):**
`/root/.hermes/active_profile` = `daily` through five update runs (the documented
reset trap appears retired by the new updater — Oct 6 consolidation plan
anticipated); both `.hermes`-basename patches intact (worktree dirty = exactly
profiles.py + web_server_chat.py); no rogue user-scope gateway unit; cron ticker
heartbeat fresh (09:01); 24 cron jobs (22 active/2 paused), all dispatched on
time; config auto-migrated (now v50) with no deprecated keys; doctor: no security
advisories, npm deps clean, honcho active, gateway + 6 profiles on glm-5.3-flash;
gh CLI token (BenkoMatt) AND `.env` GITHUB_TOKEN both accepted by api.github.com
(10/12 decision item 2 closed). One new v0.22-era warning to note: **"Stale
systemd unit detected: TimeoutStopSec=90s but drain_timeout=180s +
cron_drain_timeout=30s (expected >=210s)"** → fix is `hermes gateway install
--force` (restarts the gateway — Matt's call); risk is low (observed drain 14s).

**Found + fixed this run — monitor `behind` semantics patched:** this run's fetch
moved the stale `origin/main` ref (~2,139 commits past the v0.22.2 tag; per the
release notes that work ships in v0.23.0, not via updates), and the unpatched
script would have counted it as `behind` and false-alarmed every future run. New
logic: HEAD exactly on a tag (stable channel) → BEHIND=0 (the release delta is
carried by LATEST-vs-INSTALLED); canary/main installs keep the true
HEAD..origin/main count. Applied to the global script + daily mirror (diff
verified); verified output `latest=v0.22.2 installed=v0.22.2 behind=0`.

**Pending for Matt:**
1. `hermes gateway install --force` to regenerate the unit and clear the
   TimeoutStopSec staleness (restarts gateway; alternatively shorten drain
   timeouts — not recommended).
2. Optional: `hermes plugins update honcho` (newer catalog pin exists). The
   homeassistant pin also has an update but doctor reports its system dependency
   unmet — keep-or-remove decision.
3. Optional: refresh the `hermes-agent` skill against the bundled v0.22.2 stock
   copy (CLI surface changed: `hermes pm`, connectors, stable-channel flags,
   local models) — the stale-copy merge flagged since 9/28, now more relevant.

**Skills:** no release-driven skill changes required (renamed tools keep aliases;
nothing references removed `hermes sync`); carried items unchanged (4
user-modified bundled skills; hermes-agent skill merge above).

---

### 2026-10-12 09:20 — Release Watcher: v0.21.6 + v0.21.7 shipped (Oct 8 / Oct 12), monitor line garbled by dead gh token + update race, patches re-applied

**Status:** Monitoring. No manual upgrade performed; the Oct 8 v0.21.6 update
(desktop app) was external and is recorded here retroactively.

**Releases:**
- **v0.21.6** — published 2026-10-08 07:51 EDT. First release cut by the new
  stable release pipeline. Rolls up 8,867 non-merge commits since v0.21.5
  (2,106 PRs, 3,027 closed issues). Notable: dashboard auth hardening
  (4 Tenable findings — X-Forwarded-For rate-limit reset, unbounded audit-log
  writes, no body-size limit on /auth/, non-loopback login-code redirect),
  git filter hardening against untrusted repos' clean/smudge/process filters,
  email gateway display-name allowlist fix, unified Kanban workflow,
  summary-first `hermes status`, cron-store writability warnings, persistent
  shell fixes. Was **already installed Oct 8** (desktop app; gateway PID
  985051 + dashboard 986160 restarted 09:11–09:13 EDT that day).
- **v0.21.7** — published 2026-10-12 01:53 EDT. Rolls up 740 non-merge
  commits / 204 PRs since v0.21.6. Notable: **source installs now follow
  tagged releases by default** (`hermes update --set-channel main` to keep
  following every commit; channel switch also in desktop About ▸ Updates),
  reasoning survives `chat --resume` and gateway turns, update fetches use
  the GitHub token when set and report rate limits honestly.

**Why the monitor fired garbled (`latest=` empty, behind=791):** three
overlapping causes, all verified live:
1. **gh token for BenkoMatt is dead** (401 Bad credentials via
   /root/.config/gh/hosts.yml; the `GITHUB_TOKEN` PAT in /root/.hermes/.env
   is also 401). `gh release list` printed nothing → empty tag field.
   Impact: github skill API ops, BenkoMatt-private git-over-HTTPS pushes
   (Update Record/JLP use SSH and are unaffected — verified).
2. **Update race at 09:00 EDT:** the desktop app drove a `hermes update`
   while the monitor ran — update.lock stamped 09:00, autostash 09:01,
   fast-forward to 3f2abce7f4 09:04, mid-pull the monitor saw origin/main
   791 ahead → the transient `behind=791` line. Both numbers were noise;
   settled state: HEAD = 3f2abce7f4 = v0.21.7+144.g3f2abce.dirty, **behind
   origin/main = 0**.
3. `xargs` on gh's empty output returns "" not "unknown", so the 401 path
   printed a blank tag instead of check_failed (monitor hardening queued).

**Patches re-applied cleanly after the pull (verified 09:07):** both
`.hermes`-profile fixes are present in the working tree again —
profiles.py basename→default mapping (7 lines) and the WS loopback-origin
carve-out in _ws_host_origin_reason (15 lines, re-derived shape matching the
stash). stash@{0} (hermes-update-autostash-20261012-130108) is the sync's
own copy — redundant with the working tree, safe to drop (needs Matt).
Stash@{1..3} unreviewed. This is the first sync where autostash re-apply
worked without manual re-application.

**Restart debt (desktop-owned processes; needs Matt):** gateway PID 985051
started Oct 8 09:11 still serves the 25a71a74 snapshot — three update drops
since (8a33891, 25a71a7→10/8 was already in, 3f2abce) — today's pull of
`~144 commits to v0.21.7+` lives on disk, not in gateway memory. Dashboard
PID 986160 (Oct 8, desktop-launched) shows the "manual restart still
pending" banner for today's drop. Cron unaffected: ticker heartbeat fresh,
host gateway hosts all 7 profiles, 21 active jobs.

**Decisions needed from Matt:**
1. **Update channel:** stay on the new default (stable/v0.21.7 tags — stops
   the weekly behind-N churn; next roll-up ~144 commits pending as
   v0.21.8) or `hermes update --set-channel main` (current behavior).
2. **Re-auth gh** (`gh auth login`, interactive; Matt-side) + refresh
   `GITHUB_TOKEN` in /root/.hermes/.env, or all latest-release lookups and
   private-HTTPS pushes stay broken.
3. Dashboard relaunch to load today's code (desktop-side action).

**Skills:** 4 user-modified bundled skills (github, hermes-agent, himalaya,
pdf). No new drift this week. hermes-agent stale-copy merge into stock
v3.2.0 still pending (carried from 9/28). himalaya 10/5 fix intact.

*(Committed together with the 10/5 entry that was left uncommitted.)*

**Addendum 09:35 (same run, post-commit verifications):** after entry
817ee09 was committed, the update flow finished while the parallel
watcher run was still in flight — the launcher's dependency-sync tail
consumed the pending-update marker and **restarted both gateway
(PID 2967234, 09:06:08 EDT) and dashboard (PID 2969443, 09:08:28 EDT)
onto today's code**, so decision item 3 (dashboard relaunch) is
already obsolete. Verified working state: `hermes --version` =
v0.21.7+144 (upstream current, behind=0), both `.hermes`-profile
patches intact in the working tree, cron ticker heartbeat fresh
post-restart. **Decision item 1 resolved by the updater itself:** the
gateway unit was rewritten by the update and now carries
`RestartPreventExitStatus=78` (the action-queue item from 2026-09-28)
and launches via the updater-managed launcher — the install reports
`stable`, i.e. the new tagged-release default channel. The
watcher-side monitor fix (empty-gh guard + unauthenticated-API
fallback; first cut mis-ranked date tags via sort -V, fixed to
published-date/`head -1` semantics) is applied to
`/root/.hermes/scripts/hermes-release-check.sh` and its daily-profile
mirror — final output `latest=v0.21.7 installed=v0.21.7 behind=0`.

---

### 2026-10-05 09:15 — Release Watcher: quiet week (v0.21.5, behind=2), overnight autostash dropped the desktop-session patch; re-applied + himalaya drift re-fixed

**Status:** Monitoring + patch restoration. No upgrade performed.

**Why the watcher fired:** monitor flipped from last week's
`check_failed installed=unknown latest=v2026.9.24` to
`latest=v0.21.5 installed=v0.21.5 behind=0` — the 9/28 script fix confirmed
working. During this run HEAD fast-forwarded to `71574220`, 2 upstream
commits landed behind (plugins entry-point `hermes status` crash fix +
its test), and the monitor line self-corrected to `behind=0` after the
refetch. **Installed (gateway memory) vs code on disk:** gateway PID
1553935 started **2026-10-05 08:02 EDT** — the overnight/weekly 09:00
refresh finally restarted it, so gateway memory and disk now match
(71574220 = v0.21.5+7249). The "gateway restart debt" from 9/28 cleared
itself. No restart performed or needed this run.

**Found + fixed this run:**

1. **Overnight autostash dropped the desktop-session patch.** The
   (still-unidentified) daily sync autostashed local mods at 01:33 and
   left them stashed instead of re-applying → working tree clean but
   BOTH `.hermes`-profile fixes missing:
   - `normalize_profile_name()` `.hermes`→`default` basename mapping
     (AGENTS.md re-check requirement; upstream still lacks any native
     fix — grep of profiles.py/_install_repair/_launchers confirms).
   - WS loopback-origin allowance in `web_server_chat.py` (desktop
     renderer's `http://127.0.0.1:<port>` origin vs remote dashboard).
   **Action taken:** profiles.py hunk re-applied from stash@{0} verbatim
   (`git apply --check` passed, 7 insertions). The WS hunk did NOT
   apply — upstream 2026-10-03 `1cb25c3e33` refactored
   `_ws_host_origin_reason` (single `origin_mismatch` return, new
   `parsed is None` guard). Re-implemented the loopback-origin branch
   on the new shape: loopback origins return None (allowed) before the
   origin_mismatch return, only for http/https origins with a hostname,
   preserving the fail-closed path for malformed authorities. Compile
   check + repo tests pass.
   **Net risk:** none beyond the historical one — HEAD is v0.21.5+7249;
   the patch is current again. But the sync's autostash re-apply step is
   evidently broken (2nd occurrence after 9/28); every future sync can
   silently strand these fixes again. **Needs Matt:** identify the sync
   driver (was on the 9/28 action queue, still unknown) or accept a
   watcher-side post-sync patch-recheck.

2. **Himalaya skill re-drifted after the 9/28 restore.** Our copy again
   reversed `himalaya message move/copy` args (`move 42 "Archive"` vs
   CLI's `<TARGET> <ID>...`) plus a wrong `--dir` flag on attachment
   download (actual: `--downloads-dir`). `hermes skills reset himalaya
   --restore` prompted for confirmation and cancelled non-interactively;
   fixed manually with sed on the global copy + all 6 profile mirrors
   (verified: no reversed examples remain, `--downloads-dir` correct,
   mirrors byte-identical to the global fixed copy). Kept a
   timestamped `.bak-watcher-20261005` next to the file. Remaining diff
   vs stock is prose only ("target folder comes first" annotations).
   **Note himalaya skill is now effectively correct-but-user-modified;
   future drizzle from upstream will re-drift; the 9/28 root cause
   (upstream briefly shipped the wrong order?) unknown — treat the CLI
   --help as ground truth.**

3. **hermes-agent skill: stale copy retained deliberately.** Drift grew
   to 38 files (stock is now 1223-line v3.2.0 SKILL.md + new reference
   refs incl. `project-context-files.md`, `native-mcp.md`,
   `security-privacy.md`, `slash-commands.md`). Ours is v2.1.0 + 14
   Matt-specific reference docs that `--restore` would delete. NOT
   auto-restored. Needs a deliberate merge session: fold our 14
   reference docs into the stock v3.2.0 layout, then re-baseline.

**Releases:** none since v0.21.5 (v2026.9.24); v0.21.4/v0.21.5 were
rolling patch tags with curated notes deferred to v0.22.0.

**Relevant in the 2-behind commits (both now counted ahead after refetch):**
- `e473f5a9c9` fix(plugins): skip default-on checks for entry-point paths
  → fixes `hermes status` crashing on Windows when one pip-installed
  plugin's spec (module:attr) is misread as a plugin directory and
  hiding all other plugins on profiles that hadn't enabled it. Linux-
  safe (colon paths are legal), cosmetic for us unless entry-point
  plugins appear. No action.
- `9192728734` test(plugins): entry-point spec must not abort plugin
  status. No action.

**Unchanged action queue (carry from 9/28; still needs Matt):**
1. Identify the daily-update driver (unknown since 9/15) AND its broken
   autostash-reapply — wants a decision: find/stop/fix, or have the
   watcher re-apply patches post-sync each run.
2. `hermes gateway migrate --multiplex` (folds 6 profile gateways under
   the host multiplexer; aligns with per-profile start/stop in v0.21.5)
   — note `hermes -p default cron status` still shows host gateway
   serving ALL 7 profiles already (default, daily, research, reviewer,
   security, webdev, work); verify the migrate output actually changes
   anything before running it.
3. Stash@{0} (now empty of profiles.py hunk; WS loopback fix re-derived,
   not identical) — recommend dropping stash@{0} once the re-applied
   working-tree state is confirmed good (it is this run); stash@{1}
   (9/4 dashboard middleware session-token fallback) + stash@{2} (6/22
   empty) still unreviewed, still needs Matt.
4. Dashboard unit: add `RestartPreventExitStatus=78` (9/28 finding,
   unchanged).
5. hermes-agent skill deliberate merge (new this run).

---

### 2026-09-28 09:15 — Release Watcher: check_failed mystery solved — install format migrated, v0.21.4/v0.21.5 shipped, code now runs 4,108 canary commits ahead of v0.21.5

**Status:** Monitoring + diagnosis. No upgrade performed by the watcher (one
was executed upstream of it — see "Daily updates" below).

**Why the watcher fired:** monitor output flipped from
`latest=v0.21.3 installed=v0.21.3 behind=0` to
`check_failed installed=unknown latest=v2026.9.24`.

**What actually happened (verified):**

- **Releases:** v0.21.4 (v2026.9.21, 2026-09-21) and v0.21.5 (v2026.9.24,
  2026-09-24) shipped since v0.21.3. Both are "rolling-up" patch tags for
  downstream consumers; curated notes are deferred to v0.22.0. v0.21.4
  window: ~1,812 PRs. v0.21.5 window: ~460 PRs. (Notes fetched this run.)
- **Install format migrated 2026-09-25/26:** the update pipeline moved to a
  PM-managed ("bootstrap") layout — `/root/.hermes/installs/76f6e7e5145b5f39/`
  (env venv, tools store `/root/.hermes/tools/`, ffmpeg 9.0.1 present).
  `which hermes` now resolves to the env venv, whose workspace copy reports
  `Hermes Agent vunknown` (no stamp/no git) — the direct cause of
  `installed=unknown`. The real, blessed checkout remains
  `/usr/local/lib/hermes-agent` at `v0.21.5+4108.g105568c.dirty`
  (upstream `105568c1`) and the gateway runs from it (systemd unit
  ExecStart, PID 1260418, started 2026-09-26 16:32 EDT).
- **Head not behind — ahead:** HEAD is 4,108 commits AHEAD of the v0.21.5
  tag (canary-style daily fast-forwards continue; reflog: fast-forwards
  9/22, 9/23 ×2, 9/25 ×2, 9/26, 9/28 09:00). Driver still unidentified —
  no system timer, no user timer, no crontab entry runs updates. It
  predates this run and needs Matt's eyes (candidate: gateway housekeeping
  or a desktop-app-triggered sync).
- **`hermes update` CLI now warns** "pulled new code but did not restart
  running gateways (mixed sys.modules)" — cosmetic-but-real: the gateway
  has been running since 9/26 on the e295174 snapshot; today's 09:00
  fast-forward to 105568c is live on disk, not in the gateway's memory.
  Restarting is the fix; requires Matt's explicit go-ahead.
- **Post-update state:** `active_profile` had reset to default; restored
  to daily via `hermes profile use daily` this run (verified). Config
  format migrated v46 → v48 across all 6 profiles during the 9/28 update
  (no new settings required). Cron: single-store discipline intact —
  global store has 23 jobs (21 active / 2 paused), matching the pre-9/28
  baseline; ticker heartbeat fresh (59s); scheduler host = system gateway
  (PID 1260418). No daily-mirror double-dispatch observed (both 9/28 09:00
  executions sourced `builtin`).
- **Local patch still intact:** `.hermes`-basename profile fallback in
  `hermes_cli/profiles.py` (`normalize_profile_name`) survives — confirmed
  present post-fast-forwards (uncommitted, git status shows
  `M hermes_cli/profiles.py`).
- **Unapplied local patch surfaced (stash@{0}, 2026-09-04):** a dashboard
  `gated_auth_middleware` fallback accepting the desktop's
  `X-Hermes-Session-Token` header (fixes Electron-mediated file-download
  401s via saveGatewayFile → /api/fs/download). `X-Hermes-Session-Token`
  still exists upstream (`web_server.py:358`) but the middleware has no
  such fallback on current HEAD. Unreviewed upstream-side fix may exist;
  needs Matt's decision: apply, or drop. A second old autostash
  (stash@{1}, 2026-06-22) shows empty output to `git stash show`.
- **Watcher script fixed:** `/root/.hermes/scripts/hermes-release-check.sh`
  (and its daily-profile mirror) now (a) probes the blessed checkout venv
  first and the PM env venv second instead of trusting PATH, (b) computes
  `behind` from the checkout's git (the new version line never prints it),
  (c) reports the stable base semver (v0.21.5) instead of the growing
  canary suffix so weekly syncs don't re-fire it as noise. Post-fix output:
  `latest=v0.21.5 installed=v0.21.5 behind=0` (behind grew to 17 mid-run —
  all desktop/UX/gateway-restart fix commits; ~1,000 commits/day cadence).
- **Known-warning triage:** doctor's "install out of sync (ffmpeg)" is a
  false alarm — the ffmpeg 9.0.1 artifact lives in `/root/.hermes/tools/`
  (PM-managed) while the doctor check still scans the legacy layout;
  `ffmpeg` resolves in PATH and video_gen deps passed. doctor also wants
  the dashboard unit to carry `RestartPreventExitStatus=78` (exit-78
  permanent refusals currently crash-loop it) — one-line unit patch, next
  time a dashboard restart is approved. Two pre-existing doctor warnings
  unchanged (spotify/tts system deps; x_search missing XAI_API_KEY).

**Relevant highlights from the v0.21.4/v0.21.5 windows** (headless-VPS
lens): `--format stream-json` CLI output; `skills.auto_load` pinning;
gateway `decline` unauthorized-DM behavior; `mcp.discovery_concurrency`
cap; `session_search` after/before bounds + OR-relaxed retry; `hermes
sessions set-journal-mode`; host-wide gateway singleton lock + Desktop
attaching to the running backend; per-profile stop/start/restart under
the host multiplexer + `gateway.standalone` opt-out; webhook deliveries
mirrored into the target chat session; kanban design pass (two-column
ticket modal, markdown task text) plus a run of kanban fixes in the
canary window (aux-LLM key resolution, per-task skip events, PR
acceptance as the assignee profile, blocked-task surfacing); cron
multiplex fixes (satellite routing, routed manual runs, liveness naming
the ticking scheduler, DST-proof auto-resume); `attachments.storage`
config; `/goal` + queued prompts in the live dock; GPT-6 Sol/Terra/Luna
+ Claude Opus 5.5 catalogs; hot-path perf work (config loading, tool
registry, gateway message handling). Skipped as not applicable:
Desktop/TUI-only UX, voice, catalog plugins for platforms not in use.

**Breakage:** none observed. Dashboard reachable (flags intact incl.
`--open-profile daily`), Honcho connected, all 6 profiles healthy.

**Action queue for Matt (all require his go-ahead):**
1. Decide the daily-update driver (unknown since 9/15) — want it, or want
   it found and stopped?
2. A gateway + dashboard restart to load the 9/28 code (or fold into the
   next deliberate update).
3. `hermes gateway migrate --multiplex` — update output reports the
   profile gateways are still separate; multiplex folds them under the
   host gateway (aligns with per-profile start/stop in v0.21.5).
4. Stash@{0} middleware patch: apply or drop.
5. Dashboard unit: add `RestartPreventExitStatus=78`.
6. Old autostash stash@{1} (6/22): `git stash show -p` review, then drop.

---
### 2026-08-13 — Backfill entry: v0.18.2 → v0.20.0 upgrade history

**Status:** Retrospective reconstruction. The entries below were backfilled
on August 13, 2026, after discovering that four upgrades had been performed
without any changelog entries being recorded. Dates are approximate where
exact session records were unavailable (the state.db was locked during
reconstruction). Future upgrades will be logged in real time per the
post-update feature review procedure added to the `hermes-agent` skill.

#### v0.18.2 → v0.19.0 (~July 20–23, 2026)

**Release:** v0.19.0 (v2026.7.20) — "The Quicksilver Release"

**Context:** A Kanban card was created on July 16 titled "Upgrade Hermes
Agent v0.18.2 to latest - 247 commits behind." By July 23, a session
confirmed the upgrade was already complete ("Hermes was already upgraded
to v0.19.0. Task is outdated"). The exact upgrade date and procedure were
not recorded. The card was archived as stale.

**Known effects on this deployment:**
- The Projects feature (`hermes project`) was introduced in this release
  window (committed June 25, shipped in v0.19.0). Seven projects were
  created but never bound to Kanban boards.
- Board-to-project binding (`hermes project bind-board`) became available.
- The `--project` and `--workspace worktree` flags on `hermes kanban create`
  were available but never used on any card.
- The `kanban-orchestrator` skill (v3.0.0) did not document these features.

**Skills that should have been patched but weren't:**
- `kanban-orchestrator` — should have added `--project` + `--workspace worktree`
  guidance (patched August 13, 2026 as v3.1.0)
- `hermes-agent` — should have added a post-update feature review procedure
  (patched August 13, 2026)

**Breakage:** None recorded.

#### v0.19.0 → v0.19.1 (~July 30, 2026)

**Release:** v0.19.1 (v2026.7.30)

**Context:** Patch release. No session record of the upgrade was found.
Inferred from the August 6 session which references "Hermes updated from
v0.19.1 to v0.20.0" — meaning v0.19.1 was the prior version.

**Known effects on this deployment:**
- Bug fixes only. No new features relevant to this deployment identified.

**Breakage:** None recorded.

#### v0.19.1 → v0.20.0 (August 6, 2026)

**Release:** v0.20.0 (v2026.8.3) — "The Herald Release"

**Context:** Upgraded on August 6, 2026. This is the only upgrade with a
detailed session record (`@session:daily/20260806_152949_91ec9e`).

**Known effects on this deployment:**
- **Budget app crash (103,999 restart loops):** The update regenerated the
  shared Python venv from Hermes's `pyproject.toml`, wiping three packages
  the budget app depends on (`openpyxl`, `pdfplumber`, `httpx`). Uvicorn
  crashed on import, systemd restarted it, repeat.
  - **Fix:** Reinstalled missing packages, restarted service.
  - **Prevention:** Added `ExecStartPre=/root/budget-app/start.sh` — checks
    imports and auto-reinstalls from `requirements.txt` if Hermes wiped them.
  - **Documented in:** `hermes-environment-setup` skill →
    `references/post-update-venv-package-loss.md`
- **Daily vocab email missed at 3:30 PM:** The cron scheduler inside the
  dashboard process missed the tick, likely due to a dashboard restart
  earlier that morning resetting the cron ticker's internal state.
  - **Fix:** Manually triggered the job at 6:58 PM.
  - **Root cause:** Known cron ticker stall issue (documented in AGENTS.md).

**Major features in this release relevant to this deployment:**
- Grounded citations skill (research with verifiable sources)
- Outbound webhooks (signed lifecycle events to HTTP endpoints)
- CLI power commands (`!` shell mode, `/init`, `/diff`, `/context`, `/focus`)
- Redirect-mid-turn (course-correct without `/stop`)
- Self-healing tools (truncated output spills to file, patch detects
  already-applied edits, searches recover from no-match)
- Compression overhaul (proactive pruning, micro-compaction, guaranteed
  N-message tail, progress-aware timeouts)
- Smart approvals (`hermes approvals suggest`, consecutive-denial breaker)
- Tool-calling iteration limit raised 90 → 500

**Features NOT relevant to this headless VPS deployment:**
- Voice/TTS (streaming conversational voice, barge-in, wake words)
- Desktop app artifacts, plugin SDK, quick-entry
- A2A protocol (no other agents to talk to)
- Buzz/Nostr platform
- Various gateway platform parity features

**Skills that should have been patched but weren't:**
- `hermes-agent` — should have added post-update feature review procedure
  (patched August 13, 2026)
- `kanban-orchestrator` — should have documented `--project` + worktree
  (patched August 13, 2026 as v3.1.0)

**What was actually done right:**
- Venv package loss was diagnosed and fixed quickly
- Self-healing wrapper was added to prevent recurrence
- Both issues were documented in the `hermes-environment-setup` skill
- Memory entries were saved for both issues

---

### 2026-06-08 — v0.16.0 → v0.16.0+4 (pre-upgrade plan)

**Status:** Pre-upgrade analysis. The upgrade itself has not been run
yet; this entry exists so that the post-upgrade entry can be a short
verification record, not a fabrication.

**Upstream state:** 4 commits behind `NousResearch/hermes-agent` `main`.
3 distinct PRs.

**Scope (per `git log HEAD..@{u} --stat`):**

| File | +/- | Notes |
|---|---|---|
| `apps/desktop/electron/main.cjs` | +25 / -0 | Desktop app only |
| `plugins/observability/nemo_relay/README.md` | +13 / -17 | Plugin docs |
| `plugins/observability/nemo_relay/__init__.py` | +9 / -2 | Plugin code |
| `tests/plugins/test_nemo_relay_plugin.py` | +71 / -9 | Plugin tests |

Total: 4 files, +134 / -26 lines.

**PR-by-PR breakdown:**

- **`fix(desktop): stream the transcript while the window is backgrounded`
  (#42399)** — Touches `apps/desktop/electron/main.cjs`. Affects only
  the Electron desktop application. **Not relevant** to a headless
  VPS / TUI / gateway deployment.

- **`fix(nemo-relay): align adaptive config with tool_parallelism mode`**
  — Touches the optional `nemo-relay` observability plugin's
  adaptive configuration and its alignment with `tool_parallelism`.
  Relevant only if that plugin is enabled on the host; the upgrade
  is otherwise a no-op for plugin-disabled deployments.

- **Merge commits** — Two `Merge` commits (`#42331` and its parent)
  that bring the above fix into `main`. No code change of their own.

**Pre-upgrade analysis (what we expect):**

- No changes to the core agent loop, tool runtime, skills, gateway,
  or configuration schema in this patch set.
- No security or authentication-related changes.
- No dependency manifest changes (`pyproject.toml`, `requirements.txt`,
  etc. are untouched in the diff).
- For a headless deployment that does not use the `nemo-relay`
  observability plugin, the upgrade is functionally a no-op aside
  from a clean `git` history on the installed code.

**Procedure to be followed (post-upgrade entry will record actual results):**

1. Snapshot the installed package directory.
2. Run the upstream-supplied update command.
3. Verify the post-upgrade version string.
4. Smoke test: confirm the agent starts, the gateway is reachable,
   and one trivial tool call succeeds.
5. Update this changelog with the verified post-upgrade state.
6. Commit and push.

**Decision points (deferred to the post-upgrade entry):**

- Whether the nemo-relay observability plugin is actually in use on
  this host (relevant to whether the one code-bearing PR has any
  observable effect).
- Whether to keep the snapshot retained or rotate it after a clean
  smoke test.

---### 2026-09-14 — Release Watcher false positive: date-tag vs semver comparison

**Status:** No upgrade performed. Monitoring fix only.

**Event:** The `hermes-release-check.sh` monitor fired reporting
`latest=v2026.9.11 installed=v0.21.2 behind=813`. Investigation showed
v2026.9.11 and v0.21.2 are the **same release** (GitHub title:
"Hermes Agent v0.21.2 (v2026.9.11)", published 2026-09-11) — Hermes ships
each release under both a semver tag and a date tag. The script compared
the date tag against `hermes --version`'s semver, which would have
false-positived every weekly run.

**Fix:** Script now resolves the release title and, when it contains the
installed version string, reports the installed form as `latest`. Patched
both copies (`/root/.hermes/scripts/` and
`/root/.hermes/profiles/daily/scripts/`); verified both now output
`latest=v0.21.2 installed=v0.21.2 behind=813`.

**Also noted:** HEAD of the installed repo is `v2026.9.11-2-g31d0a2428e`
(two local commits after the release tag); gateway was restarted onto this
code 2026-09-11 16:41 EDT. The `behind=813` figure is hermes's cached count
of *unreleased* `main` commits (fresh fetch shows 937 on 2026-09-14) —
normal drift, not a new release.

---

### 2026-09-21 — Post-upgrade verification: v0.21.3 (v2026.9.14) confirmed installed and healthy

**Status:** Verification record. The upgrade itself was performed outside
any recorded session (no changelog entry was made at the time); this entry
records the verified current state instead of a fabricated procedure.

**Release:** v0.21.3 (v2026.9.14), published 2026-09-14 16:04 UTC. Patch
release rolling up ~338 PRs since v0.21.2, cut primarily to ship the
remote-gateway refresh-token coalescing fix (Desktop sessions revoked on
refresh bursts) and the state.db duplicate-writer-handle fix to Cloud/
release-tag consumers. Full curated notes for the window deferred to
v0.22.0 upstream.

**When it went live:** Repo fast-forwarded daily since 2026-09-15 10:00 EDT
(git reflog: daily `merge origin/main` fast-forwards 9/15 → 9/21, each
followed by gateway + dashboard restarts at varying times — driver not
identified; no cron job or system crontab entry performs updates). v0.21.3
code has therefore been live since on or before 2026-09-15.

**Verified 2026-09-21 ~09:00 EDT:**
- `hermes --version` → v0.21.3 (2026.9.14), upstream ea0c2b82; `Up to date`
- HEAD `ea0c2b820b` (2026-09-21), 0 commits behind origin/main; the
  v0.21.3..HEAD delta (≈4,926 non-merge commits) is already installed and
  running — the next release will be a restart-only event for this host
- `active_profile` had been reset to `default` by the update(s); restored
  to `daily` via `hermes profile use daily` this run; file verified
- Local `.hermes`-basename profile patch (`normalize_profile_name()`,
  hermes_cli/profiles.py ~line 183) — still present after the
  fast-forwards (upstream has not shipped its own fix)
- Rogue `hermes-gateway-daily.service` user unit: still disabled + dead;
  no ticker heartbeat revival
- Venv: openpyxl 3.1.5 / pdfplumber 0.11.10 / httpx 0.28.1 present;
  budget-app service active
- `hermes doctor`: no advisories, all DBs healthy in WAL mode,
  version files consistent (0.21.3)
- Cron: single-store discipline intact (0 job-ID overlap between global
  store and daily mirror fire locks)

**Breakage:** None observed.

---

### 2026-09-28 09:30 — Release Watcher addendum: update driver identified (desktop
app), updates #2–#3 fired mid-watch, himalaya skill doc restored to stock

**Status:** Monitoring addendum to the 09:15 entry. No gateway/dashboard restart
performed by the watcher.

**Update driver identified (closes the 9/15 open question):** the driver is
Matt's desktop app. Timeline this morning (gui.log + hermes-update.log + ps
ppid): desktop ws connects 08:31/08:44/08:53 → `hermes update` #1 spawned
09:00:04 as a CHILD of the dashboard process (PPID 1260454), 10 s after the
08:59:54 ws accept; update #2 spawned 09:11:46 right after Matt's 09:06:34
reconnect; update #3 fired 09:21 (while this watcher run was in progress).
The "unidentified daily fast-forwards" since 9/15 are desktop-triggered
updates (Matt or the desktop app's update affordance), not cron. The three
9/28 runs logged: v0.21.5+2945 → +4108 (09:00), +4108 → +4125 (09:11),
+4125 → +4126 [main @ 96aa40a49f] (09:21). Each run also re-triggers the
multiplex recommendation + RestartPreventExitStatus=78 warning in its tail.

**Watcher script:** the parallel 09:13 fix (probe repo venv first, git-derived
behind, base-semver reporting) is correct and verified in this run — output
`latest=v0.21.5 installed=v0.21.5 behind=0`. Mirrors identical in
/root/.hermes/scripts/ and profiles/daily/scripts/.

**himalaya skill doc restored to stock (by the watcher run):**
`hermes skills list-modified` showed 2 user-modified bundled skills after the
update code drop: `hermes-agent` (38-file drift; stock is version 3.2.0 vs
our stale 2.1.0 copy — resolved by the update's bundled-skill baseline) and
`himalaya` (1 file: our copy had `himalaya message move 42 "Archive"` — ID
before target — while the installed himalaya CLI takes `<TARGET> <ID>...`,
target first). The stale local doc was factually wrong and could make Caddy
construct backwards move/copy commands; restored with
`hermes skills reset himalaya --restore` (verified: list-modified now shows
no user-modified bundled skills).

**Cron liveness false-negative:** `hermes cron status` (repo venv CLI) says
"No scheduler is serving profile 'daily' — its cron jobs will NOT fire."
Contradicted by observed reality: ticker heartbeat/.tick.lock fresh within
the last minute, and 5 job outputs written 09:00–09:15 (this watcher job
itself fired at 09:13:45 from the post-fix monitor change). The new
liveness probe appears to miss the system-unit gateway's routing
registration (same signature as the update-flow's multiplex advice).
Do not act on the ✗ line by installing a second gateway — cron is ticking.

**Gateway restart debt (unchanged, needs Matt):** gateway PID 1260418 still
running the 9/26 e295174 snapshot — three update drops (105568c, e824425e,
96aa40a) live on disk, not in gateway memory. Dashboard DID restart (09:15:48,
new PID 1464529, ExecStart intact with --open-profile daily). Post-update
CLI still prints the mixed-sys.modules warning on every invocation.

---

### 2026-09-21 09:08 — Release Watcher: behind=0→2 race, desktop-only commits

**Status:** Monitoring note. No upgrade performed.

**Event:** The weekly watcher fired on `behind=0→2` at 09:01 EDT. Cause: a
race, not a release — upstream pushed 2 commits (`00e08cec30` fix(desktop)
Linux SIGTRAP crash diagnostics, `274bc7b8f6` docs(desktop)) at 09:00 EDT,
one minute before the run, right after the morning fast-forward + gateway
restart (08:53/08:55 EDT). `latest` is still v0.21.3 (matching installed);
the v0.21.3 tag has no GitHub release object (the release lives on the
date tag `v2026.9.14`, target `main`).

**Verified this run:** read-only fetch moved origin/main to `274bc7b8f6`
(HEAD stays at `ea0c2b82` until the next daily sync); both pending commits
are desktop/Electron-only — zero impact on this headless VPS. Re-checked
post-update state alongside the entry above: active_profile=daily,
dashboard `--open-profile daily` intact, `normalize_profile_name()` patch
intact, rogue `hermes-gateway-daily.service` absent, ticker heartbeat
fresh, `hermes -p default cron status` reports the host gateway (PID
2222314) as scheduler host under the new host-topology reporting.

---
