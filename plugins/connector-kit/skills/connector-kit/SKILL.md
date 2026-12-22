---
name: connector-kit
description: Build a data connector for Growth Nirvana with the Connector Kit (aria-kit) and the Growth Nirvana MCP tools. Use when someone wants to pull data from a source Growth Nirvana doesn't connect to yet ("build a connector for X", "get my X data into Growth Nirvana", "write a connector", "sync X's API to BigQuery"), or to fix, test, publish or roll back a connector they built.
---

# Connector Kit

A connector is a folder with two files. You write them, test them on this computer, then the
Growth Nirvana MCP tools upload, test, publish and run them on Growth Nirvana. Growth Nirvana
builds, schedules, sandboxes and loads it into the account's warehouse. You never deploy anything.

- `connector.yaml`: what it declares (streams, sign-in fields, the hosts it may reach, settings)
- `connector.py`: one generator function per stream, yielding one dict per row

## Before you start

1. **The Growth Nirvana MCP is connected at `https://mcp.growthnirvana.com/client/mcp`** (the builder
   tools live there; the directory connector `/claude/mcp` doesn't have them) and you know the account: call `list_my_accounts`;
   if there is more than one and the person didn't say which, ask. Pass that `account_id` on
   every tool call below. If the `kit_*` tools answer `connector_kit_off`, the Connector Kit isn't on
   for that account yet: tell the person to ask Growth Nirvana support to turn it on.
2. **Read the guide once:** `get_guide("connector_kit")`. It is the reference for every field and
   tool; this skill is the workflow.
3. **Install the Kit:** `pip install aria-kit` (Python 3.11+; a venv is fine).
4. **Read the source's API docs** before writing code: authentication, the list endpoints, paging,
   rate limits, and which field is each row's date and id. Don't guess field names: call the API
   (or read its examples) and look at a real response.

## Workflow

### 1. Write it locally

```bash
aria-kit init <slug> --slug <slug> --name "<Source Name>"
```

Edit `<slug>/connector.yaml` and `<slug>/connector.py`:

- **One stream per table** the person needs; name streams after the source's own objects.
- Every stream has `key_properties` (what makes a row unique). Give `date_column` when rows have
  a day: a run replaces exactly the days it read, so pick the field the API filters by.
- **`hosts`** lists every host the code calls, nothing else. A run can't reach anything else.
- **Sign-in:** `auth: {kind: none}` for a public API; otherwise `kind: password` with one field per
  secret (`secret: true`). Secrets come only from `ctx.secrets`. Never put a key in a file,
  in `config_schema`, or in chat.
- Use `ctx.http` for every call (it retries 429/5xx, honours `Retry-After`, and enforces `hosts`)
  and its paging helpers (`paginate_cursor`, `paginate_offset`, `paginate_pages`, `paginate_links`).
- Read `ctx.start_date` / `ctx.end_date` and ask the API only for that window.
- Pin types the inference can't see with `field("date" | "number" | ...)`.
- Import only public packages. Never import `aria_runner`, `aria_connector_sdk` or `singer_connector`.
- **Logo:** the source's own mark as `logo.png` (square PNG, ≤256 KiB). Find it on the source's
  site or press kit, or ask the person. Never a generic icon.

### 2. Check and run it here

```bash
aria-kit validate <slug>
<SLUG>_API_KEY=... aria-kit run <slug> --stream <name> --days 3 --max-rows 50 > /tmp/out.jsonl
```

The person sets the env var in their own terminal; don't ask them to paste a key into chat. Look at the
rows: ids filled, dates in range, numbers as numbers, no duplicate keys. Fix and rerun until
every stream is right. Run each stream at least once.

### 3. Upload and test on Growth Nirvana

Changes (create, put files, test, publish, rollback) answer with an **operation**
(`{id, kind, status, reason, result, ...}`). Most finish within the call; if `status` is still
`pending` or `running`, call `kit_get_operation(id)` every few seconds until it is `done` or `failed`.
One change per draft at a time: a `busy` answer names the operation to wait for.

1. `kit_create_draft(account_id, slug, display_name)` once (it starts from the Kit's starter files);
   then `kit_put_files(account_id, slug, files)` with every file: `connector.yaml`, `connector.py`, any
   other `.py` modules, `requirements.txt` if you used extra packages (`{name, content}`), and
   `logo.png` (`{name, content_base64}`). Then `kit_validate(account_id, slug)`: fix every problem it
   lists and put the files again. `kit_get_draft` shows the files, problems and versions.
2. If the connector signs in: `kit_request_credential(account_id, slug)` returns a `signInUrl`
   (shown once) and a `credentialId`. Give the link to the person; they type the key there, and it is
   sealed. Wait until they say done.
3. `kit_run_test(account_id, slug, days, max_rows, credential_id?)`, then `kit_get_test(account_id, id)`
   every 10 seconds until it is `done` or `failed` (a build plus one run: a few minutes). It runs
   in Growth Nirvana's sandbox, so it catches what your machine can't: a host missing from `hosts`
   (`requests.refused`), a package missing from `requirements.txt`. Read `reason`, `log` and the
   sample rows, fix, put files, test again. At most 20 test runs per draft a day.

### 4. Publish and connect

1. Show the person what will publish (streams, hosts, sign-in) and get their yes.
   `kit_publish(account_id, slug)`, then `kit_get_publish(account_id, id)` until `buildStatus` is
   done and the version is `live`.
2. Connect it like any source: `list_connection_sources` shows it (`custom: true`); `create_connection`
   with its connector key, then `start_sign_in` if it signs in (a link for the person), then
   `run_connection` once they've signed in and turned sync on. Check the run finished and the rows
   are in the dataset (`get_connection`, then query the table).

### Changing a live connector

Edit locally, validate, run, put files, test, publish again (a new version). Connections pick it up
on their next run. `kit_versions` lists versions; `kit_rollback(slug, version)` shows what would
change, and `kit_rollback(slug, version, confirm: true)` does it.

## Rules

- The person approves every publish, rollback and first run.
- Secrets travel only through sign-in links and env vars, never chat, files or logs.
- When a run fails, read its `reason` and log before changing code; fix the cause, then test again.
