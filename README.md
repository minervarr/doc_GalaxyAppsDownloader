# Galaxy Apps Downloader (desktop CLI)

A friendly Python CLI for downloading APK files straight from Samsung's Galaxy
Store servers. It is a desktop port of the Android app in [`old/`](old/), which
is kept untouched for reference.

- Guided wizard when you just run `galaxyapps`
- App presets with real names (`My Files`, `Samsung Internet`, …), so you do not
  have to memorise `com.sec.android.app.*`
- Device-model picker with a saved list
- Remembers the last device, SDK level, and download folder
- Live progress, speed, and ETA
- Resumable downloads (`.part` files), overwrite, or keep-both modes
- Download history
- Scriptable commands with `--json` and `--quiet`
- Works with plain Python; install `rich` for nicer tables and progress bars

## Install with uv

```bash
# Run from the repository (no global install)
uv run galaxyapps

# Optional: nicer tables and progress bars
uv run --extra rich galaxyapps

# Install globally as `galaxyapps` and `gad`
uv tool install . --with rich
```

Without `rich`, everything still works with a plain ANSI progress bar.

## Quick start

```bash
# Guided wizard
galaxyapps

# Download a preset app
galaxyapps download "My Files"

# Download by package name
galaxyapps download com.sec.android.app.myfiles -m SM-G970F -s 29

# Look up metadata without downloading
galaxyapps info "Samsung Internet"

# List every Android-version build available for a device
galaxyapps info Clock -m SM-S918B --all-versions

# Download all of them (deduplicated by version code)
galaxyapps download Clock -m SM-S918B --all-versions -y

# See bundled apps
galaxyapps apps
galaxyapps apps notes

# Manage device models
galaxyapps models list
galaxyapps models add SM-G991B
galaxyapps models remove SM-G991B
galaxyapps models reset

# Settings
galaxyapps config show
galaxyapps config set download_dir ~/APKs
galaxyapps config set api.csc DBT
galaxyapps config path
galaxyapps config reset

# Past downloads
galaxyapps history
galaxyapps history --clear
```

### Scripting

```bash
galaxyapps download com.sec.android.app.sbrowser -m SM-G970F -s 29 -y --json
galaxyapps info com.sec.android.app.sbrowser --json
galaxyapps apps --json
galaxyapps history --json
```

`--json` writes one JSON document to stdout and suppresses human output.
Errors still go to stderr, and the process exits non-zero.

## Download behaviour

- Files are named `package-versionCode.apk`.
- If you omit `--sdk`, the CLI starts at 34 and probes a few levels until
  Samsung returns a build, then tells you which level it used.
- `--all-versions` (alias `--all-sdks`) scans SDK levels 19–37 and downloads
  every distinct version Samsung still serves. Filenames already include the
  version code, so the versions sit side by side.

### All Android versions for one device

Samsung serves a different build for each Android SDK level, and older builds
remain downloadable. For example, `Clock` on `SM-S918B` currently yields five
distinct APKs:

```text
SDK  Version     Version code  Size
33   12.2.15.12  1221512100    27.9 MB
34   12.3.30.38  1233038100    31.5 MB
35   12.4.10.10  1241010100    35.9 MB
36   12.5.60.27  1256027100    57.6 MB
37   12.6.05.23  1260523100    58.8 MB
```

```bash
galaxyapps info Clock -m SM-S918B --all-versions
galaxyapps download Clock -m SM-S918B --all-versions -y -o ~/Downloads/Clock
```

Scanning takes one request per SDK level. Results are de-duplicated by version
code, so if several SDK levels serve the same build it is downloaded once.
- Existing files are skipped by default.
- `--overwrite` replaces an existing APK.
- `--rename` keeps both files (`name (1).apk`).
- `--resume` continues a `.part` file with an HTTP `Range` request.
- Interrupted downloads keep the `.part` file. Re-run with `--resume`.
- A local partial file is verified against Samsung's reported size before it is
  renamed to the final `.apk`.

## Configuration

Settings live in a JSON file:

| Platform | Location |
| --- | --- |
| Linux | `$XDG_CONFIG_HOME/galaxyapps/config.json` (usually `~/.config/galaxyapps/`) |
| macOS | `~/Library/Application Support/galaxyapps/config.json` |
| Windows | `%APPDATA%\galaxyapps\config.json` |

Override the location with `GALAXYAPPS_CONFIG_DIR` (or `GAD_CONFIG_DIR`).

```json
{
  "download_dir": "/home/you/Downloads",
  "last_device_model": "SM-G970F",
  "last_sdk_version": 34,
  "saved_models": ["SM-G970F", "SM-A515F"],
  "api": {
    "mcc": "425",
    "mnc": "01",
    "csc": "ILO",
    "system_id": "1608665720954",
    "caller_id": "com.sec.android.app.samsungapps",
    "abi_type": "64",
    "extuk": "0191d6627f38685f"
  }
}
```

The `api` values mirror the original Android app. Change `csc`, `mcc`, `mnc`,
or `abi_type` if a package is not available for the default profile. Use
`galaxyapps config set api.csc DBT` and similar.

Download history is stored next to the config as `history.json` (last 500
entries).

## How it works

The CLI calls Samsung's stub endpoint:

```text
https://vas.samsungapps.com/stub/stubDownload.as
```

It sends the package name, device model, Android SDK level, and the device
profile parameters, then parses the XML response for the APK version, size,
product name, and download URL. The APK itself is streamed from Samsung's CDN.

Compared with the Android app, the CLI:

- parses XML with `xml.etree.ElementTree` instead of regexes
- uses the `productName` and `contentSize` fields the app ignored
- keeps the API profile configurable instead of hardcoded
- adds resume, history, presets, and machine-readable output

## Development

```bash
# Install the project and optional rich extra into a local venv
uv sync --extra rich

# Run the CLI
uv run galaxyapps --help

# Unit tests (no network required; one test runs a local HTTP server)
uv run python -m unittest discover -s tests -v
```

Layout:

```text
galaxyapps/
├── api.py          # URL building, XML parsing, network lookup
├── cli.py          # argparse commands and the wizard
├── config.py       # JSON config and history
├── download.py     # streaming download, resume, collisions
├── presets.py      # verified app + device lists
├── ui.py           # rich/plain output and progress
└── validation.py   # model, SDK, and package validation
tests/
```

The preset packages in `presets.py` were checked against the live API with an
`SM-G970F` / SDK 29 profile. Samsung can remove or change packages at any time;
`galaxyapps apps` only claims what was verified, and you can always pass a
package name directly.

## Limitations

- Only packages Samsung actually serves for the selected device/SDK are
  available. A `resultCode` of `0` means "no download for this profile".
- Samsung's download URLs can expire. The CLI fetches a fresh URL on every run.
- The Android app's `old/` directory is reference material, not used at runtime.
- Downloading Samsung APKs may be subject to Samsung's terms of service. Use it
  for apps you are entitled to install.
