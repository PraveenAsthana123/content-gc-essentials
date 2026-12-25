# content-gc-essentials

> Purpose: NOT DOCUMENTED in package.json. Add a one-line description.

> Generated from the repository code on 2026-12-24. Facts only; items marked NOT DOCUMENTED / NOT RUN were not found or not executed.

## At a glance

| Item | Status |
|---|---|
| Pages found | 0 |
| API routes found | 0 |
| Database | none detected |
| Local AI (Ollama) referenced in code | no |
| Tests present | NO TESTS FOUND |
| CI workflow | no |
| Dockerfile | no |
| Lockfile | NO LOCKFILE |
| Install + build (this audit) | NOT RUN (no package.json) |
| Tailwind in dependencies | no |

## Technology stack


Full table with runtime, CI and schema: [docs/TECH_STACK.md](docs/TECH_STACK.md).

## Architecture

Context and container views: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md). Role views (solution, enterprise, security, GRC, strategy): [docs/architecture/](docs/architecture/).

### Request flow

```mermaid
flowchart LR
  B[Browser] --> P[Next.js page] --> R[API route]
```

More: [docs/FLOWCHARTS.md](docs/FLOWCHARTS.md) and [docs/SEQUENCE_DIAGRAMS.md](docs/SEQUENCE_DIAGRAMS.md).

## Run it

```bash
npm install
```

Default URL: NOT DOCUMENTED (no -p in scripts)

## Configuration

Environment variable names read by the code (copy `.env.example`, fill values yourself; never commit secrets):

- `APPDATA`
- `ARCHFLAGS`
- `BEGINLIBPATH`
- `COLUMNS`
- `COMP_CWORD`
- `COMP_WORDS`
- `CURL_CA_BUNDLE`
- `DATACENTER`
- `DJANGO_SETTINGS_MODULE`
- `EDITOR`
- `ENSUREPIP_OPTIONS`
- `EVENT_NOKQUEUE`
- `FLASK_APP`
- `FLASK_DEBUG`
- `FORWARDED_ALLOW_IPS`
- `GAE_VM`
- `GUNICORN_PID`
- `HOME`
- `HTTP_HOST`
- `LANG`
- `LC_ALL`
- `LESS`
- `LINES`
- `LISTEN_FDS`
- `LISTEN_PID`
- `MSGPACK_PUREPYTHON`
- `PAGER`
- `PATH`
- `PATHEXT`
- `PEP517_BUILD_BACKEND`
- `PIP_CONFIG_FILE`
- `PIP_EXISTS_ACTION`
- `PIP_NO_INPUT`
- `PIP_REQ_TRACKER`
- `PORT`
- `PWD`
- `PYTHONPATH`
- `PYTHONSTARTUP`
- `PYTHONUSERBASE`
- `PYTHON_EGG_CACHE`
- `REQUESTS_CA_BUNDLE`
- `SCRIPT_NAME`
- `SENDFILE`
- `SERVER_SOFTWARE`
- `SETUPTOOLS_LAUNCHER`
- `SETUPTOOLS_SYS_PATH_TECHNIQUE`
- `SOURCE_DATE_EPOCH`
- `TERM`
- `TZ`
- `UNIXCONFDIR`
- `VISUAL`
- `WEB_CONCURRENCY`
- `WERKZEUG_DEBUG_PIN`
- `WERKZEUG_RUN_MAIN`
- `WERKZEUG_SERVER_FD`
- `XDG_CONFIG_HOME`
- `YOURAPPLICATION_SETTINGS`

## Pages


## API routes

None found.

## Known gaps

- No tests found.
- No lockfile: builds are not reproducible.
- No CI workflow.
- Security review, load test and accessibility audit: NOT RUN.

## License

Private repository. No licence granted.
