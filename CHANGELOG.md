# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/) and this project adheres to
[Semantic Versioning](https://semver.org/).

Entries prior to 2026-09-19 are back-filled from GitHub Release notes (RT #1484).

## [Unreleased]

## [3.9.1] - 2026-12-05

### Fixed

- `desk_inbox` and `desk_shipped` read an empty Desk result as an empty list, not "unparseable result": FastMCP sends an empty list as no content, so a quiet weekend no longer marks the inbox section partial. A flagged empty result is still an error (a2400).

## [3.9.0] - 2026-12-05

### Added

- `desk_inbox` and `desk_shipped` sweep collectors read the Ashigaru Desk's hosted MCP, so the weekend report's inbox and shipped sections work again now that Ashigaru keeps no GitHub record issues (a2383).

### Deprecated

- `ashigaru_issue` and `crunchtools_releases` read record issues Ashigaru no longer writes. They stay registered so a stored definition naming them still validates; they are removed in 4.0.0 (a2383).

### Changed

- ci.yml's `gate` job gains `id-token: write`, so sdlc's scott-rules check can ask the Ashigaru Desk whether Scott approved a fenced rule change (a2271).


### Fixed

- `.sdlc/bin/sdlc` is sdlc's current bootstrap again: cosign comes from Red Hat's hardened image on registry.access.redhat.com, never ghcr.io (a2130).

## [3.8.0] - 2026-11-24

### Changed
- Gatehouse triage gets `review_result`, so a PR whose review job died before posting anything is held instead of passing.
- Promote signs the image with the fleet cosign key (`sign: true`), because
  bootc hosts are moving to trust only signed `quay.io/crunchtools` images
  (crunchtools/rhel10-bootc-server#47). Needs the repo's `cosign-signing`
  environment to hold `COSIGN_PRIVATE_KEY` and `COSIGN_PASSWORD`.
- The container release runs constitution v1.51.0's `container-release.yml`
  (was v1.46.0) and grants it `issues: write`, so a failed weekly rebuild opens
  an issue instead of only emailing whoever last touched the cron line. A `v*`
  promote now also refuses an image whose `version` label names a different
  release of this repo; each release PR moves this image's label to the new
  version, so a release cut that way passes.

## [3.7.0] - 2026-11-14

### Added

- Four source-reader collectors for activity reports (spec 004):
  `gmail_search` (a plain Gmail query, no ownership filtering),
  `slack_search` (a paged `slack_search_messages` query with `{date}`
  templating and author names), `docs_search` (Google Docs modified in the
  window via `search_drive_files`) and `workboard_objectives` (objectives and
  key results). Flagged results keep metadata and withhold free text.
- `calendar_day` options `lookback_days` (past events as `past_meeting` /
  `past_all_day`) and `responses` (keep only accepted/tentative/needsAction
  as listed). Defaults leave the daily-briefing output unchanged.
- `jira_issues` option `probe_key`: a backend that cannot return a known
  issue makes the section `error` instead of "ok, 0 records".

### Security

- dnspython 2.9.1 → 2.9.2 (CVE-2026-128089, flagged by pip-audit).

## [3.6.1] - 2026-11-10

### Fixed

- The container installed its dependencies with `pip install .`, which reads
  only `pyproject.toml`'s floor-pins and resolves fresh at build time instead
  of installing the committed, Dependabot-maintained `uv.lock`. That let the
  shipped image carry a dependency set no test had ever run against — the same
  bug that took mcp-gemini down in production (`google-genai` 3.0.0 shipped
  vs. 2.34.0 CI actually tested; RT #1564). A new `lock` stage runs
  `uv export --frozen` to turn `uv.lock` into a requirements file, and both the
  locked requirements and the project itself install with `--no-deps` so pip
  cannot re-resolve anything the lock already decided.

## [3.6.0] - 2026-11-09

### Fixed

- **The gather callback's response had no size limit at all.** `client.post`
  read whatever answered on the alert URL whole into the process before
  `raise_for_status()` looked at it, so an SSO interstitial or a proxy error
  page on that URL was an unbounded read. The reply is now read in bounded
  pieces under a 1MB cap, measured before each chunk is copied in, because
  `aiter_bytes()` promises nothing about chunk size: one chunk can be the whole
  body. A token acknowledgement is a few JSON fields; anything page-sized
  answering there is not one.

- **A failed dispatch says which site answered, and with what.** It was
  `raise_for_status()`, whose exception names neither the URL nor the body — the
  shape that cost an afternoon on mcp-wordpress (RT #1596), where a Cloudflare
  challenge page read as a parse error. A failure now names the method, the
  full requested URL, the status, the content-type and a bounded body snippet,
  and a transport failure names the request too, since httpx's own message does
  not reliably carry it.

- **The named URL carries no credential.** The alert URL comes from
  configuration, so it can hold whatever an operator put in it — userinfo, or a
  signed query parameter. Naming it in an error is the point of the change, so
  userinfo is dropped and every query *value* is replaced rather than the URL
  being left out.

  The query, the fragment and the configured path segments all go, not a list
  of credential-shaped parameter names: the fleet's other clients redact by
  name because they build their URLs against a known API and so know which
  parameters are credentials. This one knows nothing about its URL beyond the
  segment it appends — a by-name list misses `api_key` and `client_secret`, and
  a webhook URL whose *path* is the credential is an ordinary pattern. What
  survives is the scheme, the host and the endpoint name, which is what makes a
  failed callback diagnosable.

- **`/alert` goes in the path.** It was concatenated onto the configured
  string, so it landed wherever that string happened to end: an alert URL with
  a query made the endpoint `?...=.../alert` and the request went to `/`,
  silently. It is now placed in the path, which also leaves a configured query
  string intact on the request.

### Added

- **The client says what it is**, on both outbound paths:
  `User-Agent: mcp-metsuke-crunchtools/<version> (+<repo url>)`, with the
  version read from installed package metadata so it cannot drift from
  `pyproject.toml`. httpx otherwise sends `python-httpx/<version>`, which is
  what bot protection answers with a challenge page instead of the API.

- The Trentina gateway transport **declares** its SSE event ceiling rather than
  inheriting fastmcp's default, so a fastmcp release that changes that default
  cannot change what this server accepts without a diff saying so. The body on
  that path is read inside fastmcp's own httpx2 client; the header and that cap
  are what this code owns there, and both are now pinned by a test.

### Changed

- The suite's callback tests ride an `httpx.MockTransport` rather than a fake
  standing in for `client.post`. A fake of a convenience method cannot see the
  header the client adds or the bounded read it performs — and a patch on a
  method the code no longer calls does not fail, it lets the test reach the
  real network.

- Constitution pin v1.31.0 → v1.36.0, which is where the machine check for all
  of the above lives (MCP Server profile 1.8.0, Layer 3).

## [3.5.1] - 2026-10-31

### Security

- Upgraded locked dependencies within their declared ranges to clear the
  advisories the fleet dependency audit found (authlib, certifi, dnspython, fastmcp, joserfc, opentelemetry-api, pyjwt).

## [3.5.0] - 2026-10-27

### Added

- `jira_issues` records carry `labels`, and a query can set
  `description: false` to skip the intake form, so the customer's free text
  can't get a whole result flagged. The daily briefing builds its HUM groups
  from labels.
- `jira_issues` records carry `updated`, Jira's last-update time, so the daily
  briefing can list triaged HUM requests by when they were last triaged.
- `nagios_health` reads scheduled downtime (mcp-nagios 0.8.0): each record
  carries `in_downtime`, the section's stats carry `planned_events` and
  `planned_objects` (problem events the roll-up set aside as planned) and
  `downtimes`, the week's downtime windows from
  `nagios_downtime_history_tool` with times local and the comment withheld
  when flagged. A failed downtime call marks the section partial and leaves
  the rest.

### Fixed

- A current problem in scheduled downtime no longer drops out of the
  `infra` section: the problems parser now accepts the ", in downtime"
  suffix, which it failed to match.
- The roll-up's checked total is read only from its header, so the
  planned-events line can no longer be taken for it.

## [3.4.0] - 2026-10-25

### Added

- Three sweep collectors for the weekend report, so its infrastructure,
  inbox and release sections arrive as complete records instead of being
  read by the gathering model through a judge that refuses them:
  `nagios_health` (current problems, the week's roll-up and what paged, one
  record per qualifying check with its status and history links encoded and
  times local), `ashigaru_issue` (an Ashigaru record issue found by label,
  every part parsed into items) and `crunchtools_releases` (the releases
  issue joined with what lotor runs, live/behind/not-deployed decided in
  code). A flagged result keeps its structure and withholds plugin output
  or contributor-written titles, as the other collectors do.
- `crunchtools_releases` reads a container's version from the first of
  `org.opencontainers.image.version` and `version` that is a version: images
  built from a branch carry "main" in the OCI label, which had made 13
  deployed MCP servers read as not deployed.

### Changed

- Container base images pinned to `quay.io/hummingbird/python:3.14*` instead of
  `latest`, which moved to Python 3.15.0 on 2026-10-20 (crunchtools/constitution#66).

## [3.3.0] - 2026-10-17

### Added
- Pull owners. A report whose `owner_agent` is in `METSUKE_PULL_OWNERS`
  (comma-separated) gets no callback. The scheduler and `trigger_report` open
  the run and sweep it if it has a sweep, then leave it `gathering` for the
  owner to find and complete with `save_output`. This is for a gatherer with
  no inbound listener, such as Josui Prime. `trigger_report` returns
  `dispatched: "pull"`, and a pull owner's report needs no alert URL or token.
- The scheduler also runs when only pull owners are configured.

## [3.2.0] - 2026-10-10

### Added
- The five tools that only read (`list_reports`, `get_spec`, `get_output`,
  `list_outputs`, `get_sweep`) publish `readOnlyHint: true`. A gateway uses it
  to decide whether an invalid optional argument may be dropped or must refuse
  the call (crunchtools/constitution#35).
- Tests pin every registered tool into `READ_ONLY` or `WRITES`, and check that
  no read-only tool inserts, updates or deletes a row or opens an HTTP client.

### Changed
- Inherits constitution v1.22.0; the workflow pins and the pre-commit hook rev
  (which sat on v1.6.0) move with it.

## [3.1.0] - 2026-10-03

### Changed
- On fastmcp 4 / mcp 2 (#27). The pins move to `fastmcp>=4.0,<5` and
  `mcp>=2.2,<3`, and Dependabot now skips the next majors instead.
- A tool called with invalid parameters now fails as a JSON-RPC "invalid
  params" error rather than an `is_error` tool result (fastmcp 4 behavior).
  Callers still get an error; only its shape changed.

### Fixed
- The sweep client also treats fastmcp 4's `httpx2` transport errors as a
  source being unavailable. Without it, a gateway timeout would have aborted
  the sweep instead of being recorded on the section.
- The FastMCP server advertised version 2.1.1; it now reports the package
  version from `__version__`.

### Changed

- Constitution is now a v1.18.0 manifest: it holds only what is specific to
  this repo; fleet and profile rules apply by reference.
- Constitution validation is pinned to the inherited release via
  `.github/workflows/constitution.yml`.
- Dependabot auto-merges GitHub Actions minor and patch updates.

## [3.0.0] - 2026-10-01

### Changed
- The gather callback sends the alert token as `Authorization: Bearer` to
  `<TRENTINA_ALERT_URL>/alert`, not in the URL path (Trentina #333). The URL
  is in every access log on the way, and httpx names it in the error text a
  failed callback carries.

**Upgrade:** breaking: needs Trentina 0.52.0 or later, which accepts only the
header. Deploy the two together.

## [2.2.0] - 2026-09-29

### Added
- `jira_issues` collector: runs up to six named JQL queries per sweep, with
  `{since}` substituted by the window start, and turns each issue into a record
  carrying its key, link, status, components, age, and — for issues filed by a
  web intake form — the form's contact fields and specs parsed out of the
  description. A failing query is recorded and the rest still run; a flagged
  result keeps only its non-text fields. Requires the sweep profile to grant
  the Jira backend `jira_search` (read-only).

## [2.1.1] - 2026-09-28

### Fixed
- `feed_entries` no longer marks the section partial when a category has no
  entries. The gateway returns an empty list as empty text, which was reported
  as "unparseable result (0 chars)".
- `feed_entries` anchors its lookback on the sweep window's start (or
  `since_days` ago, whichever is earlier) via `published_after`. A rolling
  `since_days` let a Monday-afternoon re-run drop Friday morning's entries.
- The container image's `version` label read 0.5.1; it now matches the release,
  and a test keeps the label, package, and `server.json` versions in sync.

## [2.1.0] - 2026-09-28

### Added
- `slack_waiting` option `first_name`: in group DMs and channels, a question or
  request that names the user ("Scott, can you review?") is an ask.

### Fixed
- Group DMs no longer treat any question as an ask of the user. Only an
  @-mention or a `first_name` address counts there; a question to the group
  ("isn't Aquasec on the west coast?") does not. One-to-one DMs are unchanged.
- `slack_is_ask` ignores quoted text (double-quoted spans and blockquote
  lines), so relaying someone else's question ("my PO was like \"Why does
  Scott want...?\"") is not an ask.

## [2.0.2] - 2026-09-28

### Fixed
- A channel @-mention that is not in a thread is now read from channel history
  (from the first such mention, 15 messages a page), not as a one-message
  thread. The user's later top-level reply in the channel, or a reply in the
  ask's own thread (`reply_users`), answers it. Before, a reply in an unthreaded
  channel was never seen, and each mention was listed separately.
- Every ask in a conversation is checked, not only the latest: an earlier ask
  stays open when only a later one got a reaction or thread reply. A later post
  by the user still answers every earlier ask, by design. For channel history, a record's `tail` starts at the ask
  rather than showing the channel's latest, possibly unrelated, messages.

## [2.0.1] - 2026-09-28

### Fixed
- `slack_is_ask` no longer treats a bare "feedback", "thoughts" or "review" as a
  request: a DM remark such as "feedback to you, emotions run high" was listed
  as an ask. Those words now count only as "your/any feedback|thoughts|input|review",
  or as an imperative "Review ..." opening a sentence (not "Review of X ...").

## [2.0.0] - 2026-09-28

### Changed (breaking)
Both changes alter `slack_waiting`'s default output for existing definitions.
- `slack_waiting` counts only direct asks: an @-mention, or a DM message that
  reads as a question or request (`slack_is_ask`). DM chatter ("nice!", "no
  worries") no longer opens a conversation, and chatter after the user's reply
  no longer reopens one (`dropped_no_ask`).
- A reaction from the user now answers an ask. The `acknowledged` state is gone.

### Added
- `gmail_waiting` options `lookback_days`, `min_age_hours` (`dropped_fresh`)
  and `priority_senders` (`priority: true` on matching records).

### Fixed
- Slack's system user is recognized as `USLACK` (Enterprise Grid) as well as
  `USLACKBOT`, or by its `slack` profile. Its notices are not asks, and it is
  no longer sent to `slack_get_user_info`, whose error marked the section
  `partial` on every run.

## [1.2.3] - 2026-09-27

### Fixed
- `gmail_waiting` drops threads whose last message came from the mailbox
  owner (`dropped_self`): the first live sweep listed the user's own sent
  reports, which carry no ownership analysis.

## [1.2.2] - 2026-09-27

### Fixed
- Slackbot (`USLACKBOT`) DMs such as channel-removal notices no longer count
  as asks waiting on the user; the first live sweep listed one.

## [1.2.1] - 2026-09-27

### Fixed
- Pin `fastmcp>=3.4,<4` and `mcp>=1.29,<2`. The container installs with plain
  pip rather than from `uv.lock`, so the 1.2.0 image resolved fastmcp 4.0.10 /
  mcp 2.2.0, where `mcp.shared.exceptions.McpError` no longer exists, and
  crash-looped on import. Rolled back to 1.1.0 within minutes; no data touched.
- CI's container check now imports the server inside the built image; it used
  to end in `|| true` and could not fail.

## [1.2.0] - 2026-09-27

### Added
- Sweep stage. A definition with `source_config.sweep` is gathered by Metsuke
  before the callback: fixed collector steps (`slack_waiting`, `gmail_waiting`,
  `calendar_day`, `feed_entries`) run sequentially through the Trentina gateway
  as a read-only `metsuke-sweep` profile, and their compact records are stored
  on the run. The callback carries `sweep_status`, and the gatherer reads
  records with the new `get_sweep_tool` instead of calling the sources itself.
  The daily-briefing test runs of 2026-09-27 showed why: a gathering LLM left
  to drive the sweep drifted every run, fired unbounded or refused calls, and
  tripped its MCP client's breaker (RT #1469, RT #1505).
- Reply-state logic in code: Slack threads and DMs are read up to a three-page
  cap (longer or partly unreadable ones are marked `unverified`), an ask the
  user already answered is dropped, and a reaction-only acknowledgement is kept.
  Email uses the backend's own ownership analysis.
- Results Trentina flags are stored as metadata only, text withheld.
- `TRENTINA_GATEWAY_URL`, `METSUKE_SWEEP_TOKEN` (+ `_FILE`),
  `METSUKE_SWEEP_TIMEOUT_SECONDS`.
- `report_outputs.sweep_status` and `sweep_data` columns (additive migration).

### Changed
- `trigger_report_tool` on a swept definition returns immediately with
  `dispatched: "after_sweep"`; the sweep and dispatch run in the background.
  The scheduler does the same for swept definitions, so one slow sweep never
  holds up other due reports.
- The sweep refuses to send its bearer token over plain HTTP to anything but an
  internal host (single-label service name, localhost, private IP).
- `upsert_definition_tool` rejects an invalid sweep spec at save time.

## [1.1.0] - 2026-09-26

### Added
- The gather callback carries the definition's `gather_prompt` and
  `source_config` (as a JSON string) alongside `report` and `run_id`, on both
  the scheduled and the manual path. The gatherer gets its instructions with
  the trigger instead of reading them back through `get_spec_tool`, where
  Trentina judges them as untrusted content; an instruction-heavy spec was
  refused by the L3 judge often enough to kill gathers (RT #1505).

## [1.0.0] - 2026-09-26

### Changed
- `save_output_tool` payload items are a typed `Finding` (`summary` required and
  non-blank; `source_url`, `section`, `theme`, `title`, `category`, `source_type`,
  `date`, `actors`, `outcome_ref` optional; unknown keys rejected). A bare
  `object` item schema led strict tool-calling models to save `[{}, {}]` as a
  "ready" report (RT #1505). Empty findings are now rejected. **Breaking:**
  payloads without a `summary`, or with keys outside that set, no longer save.
- Blank `run_id`, `gatherer_run_ref`, `window_start` and `window_end` mean
  "not given" instead of a lookup for a run named "".

## [0.5.0] - 2026-09-05

Run lifecycle (Spec 002): a report *run* is now a durable, addressable entity.
There is no `v0.4.0` tag; the release notes describe the bump as 0.4.0 → 0.5.0.

### Added
- **Guaranteed save** — a `gathering` row is written before the gather callback
  dispatches; a fire is never lost even if the gatherer never calls back.
- **Second-granularity identity** — each run gets a `run_id`
  (`<report>@<YYYYMMDDTHHMMSSZ>`), suffixed on same-second collisions.
- **Per-report concurrency lock** — a partial unique index
  (`WHERE status='gathering'`) refuses a second in-flight run per report, with a
  self-healing TTL (`METSUKE_RUN_LOCK_TTL_SECONDS`, default 1800s).
- New `report_outputs` columns: `run_id`, `trigger`, `finished_at`, `detail`.

### Changed
- `save_output` accepts `run_id` to complete an open run. Schema migrations
  auto-apply on startup and are safe on existing databases.

## [0.3.1] - 2026-08-30

### Fixed
- Hardened `next_fire_at` against invalid stored schedules/timezones so a legacy
  descriptive schedule can never crash `list_reports`. No API changes.

## [0.3.0] - 2026-08-30

Metsuke now owns its own schedule. A background daemon thread reads each
definition's cron schedule and fires the gather callback when a slot comes due —
POSTing `{"report": <name>}` to the Trentina alert endpoint, which HMAC-signs and
forwards it to the owning gatherer. This replaces the external systemd timer
entirely: firing is API-driven, all in Metsuke.

### Added
- New `trigger_report` tool for on-demand firing (tools 5 → 6).
- `report_definitions` gains `timezone` and `last_fired_at` (guarded migrations
  for existing DBs).
- Live cron `schedule` and IANA `timezone` validated on upsert.
- New environment variables: `TRENTINA_ALERT_URL`, `METSUKE_ALERT_TOKEN`
  (+ `_FILE`), `METSUKE_SCHEDULER_POLL_SECONDS` (default 60),
  `METSUKE_SCHEDULER_ENABLED` (defaults on when a callback is configured).

### Changed
- `list_reports` enriches each definition with `next_fire_at`.
- Scheduler runs only under `sse`/`streamable-http`, never `stdio`.
- Restart-safe: at most one fire per cron slot, no stale-slot replay.
- Spec `001-builtin-scheduler` supersedes the Scheduling non-goal in Spec 000.

## [0.2.0] - 2026-08-29

### Changed
- **Breaking rename** (safe pre-consumer): dropped the redundant `metsuke_`
  prefix from tool names — tools now surface as
  `mcp__trentina__metsuke__<tool>` (`list_reports_tool`, `get_spec_tool`,
  `upsert_definition_tool`, `save_output_tool`, `get_output_tool`).

## [0.1.0] - 2026-08-29

Initial release of mcp-metsuke-crunchtools — a stateful reports catalog MCP
server.

### Added
- Stores report **definitions** (name, gather_prompt, owner_agent, schedule,
  source_config) and their gathered **outputs** (payload with per-finding source
  URLs, status) in SQLite.
- Five tools across two categories — Definitions: `metsuke_list_reports`,
  `metsuke_get_spec`, `metsuke_upsert_definition`; Outputs:
  `metsuke_save_output`, `metsuke_get_output`.
- Distroless FIPS Hummingbird container, port 8009, three transports
  (stdio/sse/streamable-http). Surfaces through the Trentina gateway as
  `mcp__trentina__metsuke__*`.
