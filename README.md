Read-only PCF readiness assessment. No code, config, file or git changes.

DESIGN PRINCIPLE (every proposal must hold to it)
One codebase that runs unchanged locally, on the Windows VMs and on any hosted platform (PCF,
containers). No "if PCF" branches; behaviour is driven only by settings, in this order:
command-line flag > environment variable > .env file if present > built-in default.
- `crq ui` keeps working exactly as today for local and VM use (background, --stop, browser).
- A new foreground `crq serve` is the hosted entry point: binds host/port from flags or $PORT
  (default 127.0.0.1:8765), never opens a browser, writes no PID file, stops cleanly on SIGTERM.
  `crq ui` starts the same server underneath.
- History storage chosen by CHANGELENS_HISTORY_URL: empty = today's SQLite file; set = that
  database (Postgres/MySQL), or one taken from a bound PCF database service via a small adapter.
  When hosted with SQLite, the Console shows "History is temporary on this deployment and resets
  on restart".
- /health endpoint in every mode; logs to stdout with today's privacy rules; temp files in a
  configurable work folder (default work/); tzdata as a dependency.
- Deployment files that are inert locally and on the VMs: manifest.yml with ((vars)) placeholders
  (app_name, memory, instances, route, history_url, https_proxy, no_proxy), command
  "crq serve --host 0.0.0.0", http health check on /health, no credentials; vars-pcf.example.yml
  with the open platform questions as comments (foundation/org/space and apps domain, database
  service, outbound access to Remedy and proxy, pip mirror reachable from staging, SSO, router
  timeout); vars-pcf.yml git-ignored; Procfile; runtime.txt; .cfignore excluding .env, work/,
  .venv/, tests and history.db; requirements.txt generated from requirements.lock (mirror index
  first line, "." last line).
- Tests prove all three modes: local (SQLite, .env), VM (`crq ui`), hosted (`crq serve`, PORT,
  settings only from environment variables, no .env).

REPORT (quote config keys and file paths, not code)
1) How `crq ui` starts the server today: framework, host/port binding, $PORT support, browser
   opening, background/PID-file behaviour, --stop; what `crq serve` needs.
2) Every runtime write to disk (work/, history.db, caches, logs, pid files, saved reports) and
   what breaks if the disk is temporary and per instance.
3) How the history database is used (reads/writes, by which commands), size today, and the
   effort to support a database URL alongside SQLite (schema, SQL dialect differences, migrations).
4) How configuration and credentials are loaded and whether every setting can come from
   environment variables (describe from the loading code only; do not read the config files or
   .env). List each setting name that would be needed on PCF.
5) Outbound connections: Remedy host/port, TLS/CA bundle handling, proxy support.
6) Python version; dependencies with compiled parts or OS needs; tzdata; anything that would fail
   on the Cloud Foundry Python buildpack (Linux).
7) Anything that assumes Windows or a desktop (paths, browser, Playwright or other test-only
   packages at runtime, file locking).
8) Whether shared-mode behaviour (live Remedy data for every request, no cached responses) holds
   unchanged when hosted, and anything that would differ with 2+ instances.
9) A change list grouped REQUIRED / RECOMMENDED, each item with effort (S/M/L) and how it behaves
   locally, on the VMs and on PCF.
10) Risks and open questions for the platform team that the code can't answer.

Codes and counts only for any live data. Usual rules: no heredocs, python -c, python - or stdin;
do not read cr_core/config.py, cr_core/history/config.py or .env; never delete anything under
work/history/; delete any temporary files you create. Stop and report.