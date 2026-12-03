# Grok Imagine Downloader

[![Python 3.8+](https://img.shields.io/badge/Python-3.8%2B-3978a8?style=flat)](pyproject.toml) ![macOS | Windows](https://img.shields.io/badge/Platform-macOS%20%7C%20Windows-30363d?style=flat) [![Offline checks](https://img.shields.io/github/actions/workflow/status/syy674998887/grok-imagine-downloader/tests.yml?branch=main&label=Tests&style=flat)](https://github.com/syy674998887/grok-imagine-downloader/actions/workflows/tests.yml) [![MIT License](https://img.shields.io/github/license/syy674998887/grok-imagine-downloader?label=License&color=2e8555&style=flat)](LICENSE)

English | [简体中文](README.zh-CN.md)

A lightweight command-line tool that downloads your Grok Imagine media and saves available prompts and generation settings in `metadata.json`. It uses Python's standard library and the system `curl` on macOS and Windows.

This is an unofficial tool using Grok's web endpoints. The available assets, response formats, and authentication requirements can change.

## Features

- Paginate through the Imagine asset listing and download generated videos, images, and uploaded references.
- Download concurrently, retry failed transfers and rate-limited asset-list pages, and check file sizes when the API provides them.
- Skip files already present with the expected size, so you can rerun the command after an interruption.
- Write a UTF-8 `metadata.json` index and preserve generation metadata for valid local files.
- Look up missing generation settings, including prompts, in source conversations by default.

## Scope

The download scope is the assets returned for your account by `/rest/assets` with `workspaceKind=WORKSPACE_KIND_IMAGINE_ALL`. The tool follows pagination, skips entries marked deleted, and downloads the listed generated media and uploaded references.

- This asset listing is not a precise export of Saved or Liked posts. It does not guarantee access to every historical asset, variant, HD version, or step in a video extension chain. Deleted or unlisted assets cannot be newly retrieved by this tool.
- Source-conversation lookups require a complete local generated file with both a conversation ID and a response ID. Prompt availability depends on what Grok saved in that conversation.
- The project focuses on local downloads and metadata. It does not provide a gallery UI, generate media, modify or delete cloud content, or automate browser sign-in.

## Requirements

- [uv](https://docs.astral.sh/uv/) **or** Python 3.8+.
- `curl` available on your `PATH`.
- A signed-in Grok account and an exported cookie file in Netscape format.

With uv, `.python-version` selects Python 3.13. The project has no third-party Python dependencies.

## Setup

1. Open <https://grok.com/imagine/saved> in your signed-in browser.
2. Use a cookie export tool you trust to export cookies for `grok.com` in Netscape format.
3. Save them as `grok.com_cookies.txt` beside `main.py`, or use `--cookies` to choose another path.

The cookie file contains login credentials. Keep it private and remove the exported copy when you no longer need it.

The script tries to construct a User-Agent from the local Chrome version on macOS and Windows, and prints it at startup. If detection fails, you use another browser, or authentication fails, pass the exporting browser's exact User-Agent with `--ua`. You can obtain it by running `navigator.userAgent` in that browser's developer console.

## Usage

Run these commands from the project directory:

~~~bash
uv run main.py
uv run main.py --no-prompts
uv run main.py --help
~~~

| Command option | Behavior |
| --- | --- |
| No options, or `--prompts` | Download media, look up missing generation settings for eligible files, and write `metadata.json`. |
| `--no-prompts` | Skip source-conversation lookups. Prompts and settings from the asset list or local cache are still saved. |

Every run downloads missing or incomplete media, skips complete local files, and updates `metadata.json`.

Without uv, use `python3 main.py` on macOS or `python main.py` on Windows with the same options. Some help and status messages are currently in Chinese.

### Options

| Option | Default | Description |
| --- | --- | --- |
| `--cookies PATH` | `grok.com_cookies.txt` in the project directory | Netscape cookie file. |
| `--dest PATH` | `output/` in the project directory | Destination directory. |
| `--ua TEXT` | Detected local Chrome User-Agent | User-Agent of the browser that exported the cookies. |
| `--workers N` | `6` | Positive number of concurrent media downloads. |
| `--prompts` / `--no-prompts` | `--prompts` | Control source-conversation lookups when both the asset list and the local cache lack generation metadata. |

The default paths are relative to the script, not the current working directory. Custom paths support `~`.

~~~bash
uv run main.py --cookies "/path/to/grok.com_cookies.txt" --dest "/path/to/archive" --workers 3
uv run main.py --ua "YOUR_BROWSER_USER_AGENT"
~~~

## Output

~~~text
output/
├── video/          Generated videos
├── image/          Generated images
├── uploads/        Uploaded reference media
└── metadata.json   Index of complete local files
~~~

Files use `YYYYMMDD-HHMMSS_<asset-ID-prefix>.<extension>`, with the asset's creation time in UTC. The downloader reuses indexed filenames. For a new file, the ID prefix starts at eight characters. If another asset in the local index or current listing already uses that name, the downloader extends the prefix and adds a numeric suffix if the full ID still collides. In the timestamp and ID, characters other than letters, digits, `_`, and `-` become `_`.

The downloader uses the mapped extension for a recognized MIME type. For other types, it keeps the source filename's extension if it has 1–10 alphanumeric characters or underscores after the dot. Missing or invalid extensions fall back to `.bin`.

Each metadata record contains:

| Fields | Meaning |
| --- | --- |
| `file` | Relative path, using `/` on every platform. |
| `id`, `mime`, `created` | Asset ID, MIME type, and creation timestamp. |
| `size`, `w`, `h` | API-reported byte size, width, and height when available. |
| `genType`, `prompt`, `model`, `aspectRatio`, `duration`, `resolution` | Generation metadata, when available. |

Previously indexed assets that are no longer listed by Grok are retained in metadata when their local files still pass the stored size check. Cached generation metadata is reused on later runs while its file remains eligible for indexing; records for missing or incomplete files are not retained. Prompts are stored as plain text in `metadata.json`; keep this in mind when sharing your archive.

If migrating from a version that used `~/Downloads/grok-imagine`, move that directory to `output/` beside the script, or keep using it with `--dest`.

## Prompt lookup

When both the asset list and the local cache lack generation settings, the script looks up the originating user message through the source conversation's `response-node` and `load-responses` endpoints by default.

- Only complete local generated files with source conversation/response IDs and no generation metadata from either the asset list or the local cache are eligible. Files with any generation metadata are skipped even if their prompt is missing. Uploaded references are excluded.
- Lookups are grouped by conversation, with up to two read requests per conversation and at most three conversations processed concurrently.
- HTTP 401, 403, or 429 stops further lookups without retrying those requests. Requests already in flight may finish. Downloaded files and generation metadata already found are retained.
- Deleted or inaccessible conversations, or changes to Grok's response format, can leave generation metadata unavailable.

## Reliability and limitations

- Downloads go to a `.part` file and are renamed after a successful transfer and size check. A file gets up to three attempts for transient failures or an incomplete transfer. HTTP 401, 403, or 404 marks that file as failed and the other downloads continue. Rerunning skips complete files and restarts incomplete transfers from the beginning.
- Each media transfer has a one-hour limit per attempt. It also stops if its speed stays below 1 KiB/s for 60 seconds.
- Validation compares byte counts, not hashes. If the API reports no size or zero, the script only checks that the file is nonempty; it cannot verify completeness.
- Duplicate asset IDs are skipped within a listing; identical content under different IDs is not deduplicated. Entries without an asset ID, MIME type, creation time, or storage key are skipped with a warning.
- Ctrl+C stops new requests and retries. The command waits for in-flight requests to finish or stop, then exits with status 130. If downloading has started, it cleans up unfinished `.part` files from those transfers and writes `metadata.json` for complete files before exiting. Forcibly ending the process can interrupt cleanup.
- Media download failures and an incomplete asset listing produce exit status 1. Prompt lookup failures can leave a successful media archive with incomplete generation metadata.
- Each asset-list page gets up to six attempts on transient failures. Retry delays grow from 5 to 120 seconds and honor a longer `Retry-After`. After a 429, the downloader also pauses between subsequent pages. If a page has an invalid format, a token repeats, or retries run out, the downloader archives the assets already listed and reports the incomplete listing. Rerun later to complete the archive.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| HTTP 401 / 403 | Re-export cookies and check `--ua`. If Chrome was recently updated, restart it before exporting. Access controls can also reject a request. |
| HTTP 429 | Asset-list pages are retried automatically. If a run still reports an incomplete listing, allow time before rerunning; assets already listed are kept. Reduce `--workers` if media requests are being limited. Prompt lookup concurrency is separately capped at three. |
| HTTP 000 or a curl error | Check connectivity, curl availability, and proxy settings. Set `HTTPS_PROXY` explicitly if your connection requires a proxy. |
| Cannot read metadata.json | Restore or back up the existing file before rebuilding it. The script checks the file before contacting Grok and stops rather than overwriting an unreadable or invalid metadata file. |
| Cookie path contains `=` | curl reads an argument containing `=` as cookie data rather than a file name. Move or rename the cookie file or its folder. |
| Missing prompts | Check that the local file is complete and its source conversation is accessible. If you used `--no-prompts`, rerun `uv run main.py` to enable lookups. |
| `?` characters in redirected Windows console output | Set `PYTHONUTF8=1` before running. Metadata is always written as UTF-8. |

Proxy examples (replace the port with your local proxy's port):

~~~bash
# macOS
export HTTPS_PROXY="http://127.0.0.1:7890"
uv run main.py
~~~

~~~powershell
# Windows PowerShell
$env:HTTPS_PROXY = "http://127.0.0.1:7890"
$env:PYTHONUTF8 = "1"
uv run main.py
~~~

## Development

`main.py` is the entry point; `download.py` contains the implementation.

The current project version is **0.1.0**. Offline tests cover downloader behavior with simulated responses; they do not establish current Grok compatibility or complete account coverage.

Run the offline regression tests without Grok credentials:

~~~bash
uv run python -B -m unittest discover -s tests -v
~~~

GitHub Actions runs these offline checks on Windows and macOS with Python 3.13,
plus a Python 3.8 compatibility job. It does not access Grok or require account cookies.

Before publishing, review the staged files. The repository ignores the default `output/` directory, legacy `downloads/` and manifest caches, `*.part`, and `*cookie*.txt`; custom destinations and cookie filenames may need additional ignore rules. Do not commit login cookies or private media.

## License

[MIT](LICENSE).
