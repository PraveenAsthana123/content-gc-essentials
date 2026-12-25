# Security architecture

> Derived from this repository by static inspection on 2026-12-24. Heuristic, needs human triage. Nothing here is a certification, audit result or measured value; unknowns say NOT DOCUMENTED / NOT ASSESSED.

## Static findings

| Control | Finding |
|---|---|
| Authentication/session code present | False |
| Route guard middleware | False |
| Role/permission terms in code | True |
| Parameterised SQL seen ($1) | False |
| SQL built from template strings | False |
| Input validation library | True |
| Security headers configured | False |
| eval/dangerouslySetInnerHTML | True |
| Possible hardcoded secret | True |
| Personal-data columns in migrations | none seen |

## OWASP Top 10 (2021) coverage

All ten categories: NOT TESTED (no DAST/pen test run). Rows above are code heuristics only.

## Secrets

Environment variable names: APPDATA, ARCHFLAGS, BEGINLIBPATH, COLUMNS, COMP_CWORD, COMP_WORDS, CURL_CA_BUNDLE, DATACENTER, DJANGO_SETTINGS_MODULE, EDITOR, ENSUREPIP_OPTIONS, EVENT_NOKQUEUE, FLASK_APP, FLASK_DEBUG, FORWARDED_ALLOW_IPS, GAE_VM, GUNICORN_PID, HOME, HTTP_HOST, LANG, LC_ALL, LESS, LINES, LISTEN_FDS, LISTEN_PID, MSGPACK_PUREPYTHON, PAGER, PATH, PATHEXT, PEP517_BUILD_BACKEND, PIP_CONFIG_FILE, PIP_EXISTS_ACTION, PIP_NO_INPUT, PIP_REQ_TRACKER, PORT, PWD, PYTHONPATH, PYTHONSTARTUP, PYTHONUSERBASE, PYTHON_EGG_CACHE, REQUESTS_CA_BUNDLE, SCRIPT_NAME, SENDFILE, SERVER_SOFTWARE, SETUPTOOLS_LAUNCHER, SETUPTOOLS_SYS_PATH_TECHNIQUE, SOURCE_DATE_EPOCH, TERM, TZ, UNIXCONFDIR, VISUAL, WEB_CONCURRENCY, WERKZEUG_DEBUG_PIN, WERKZEUG_RUN_MAIN, WERKZEUG_SERVER_FD, XDG_CONFIG_HOME, YOURAPPLICATION_SETTINGS. Values must never be committed.

## Open security work

- No security headers in next.config
- No auth/session code found
- No middleware route guard found
- Possible hardcoded secret (triage)
