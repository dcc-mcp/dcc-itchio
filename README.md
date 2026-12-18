# DCC itch.io Skills

Two independently installable DCC-MCP Skills for safe itch.io asset acquisition
and preview-gated game publishing.

## Installation

Install the official `dccmcp` CLI, then install the two Skills from their
pinned marketplace catalog entries. The installer also creates a
`dcc-mcp-cli` compatibility alias for existing automation.

The CLI does not require a Python or DCC-MCP Core installation for everyday
use; see [Runtime requirements](#runtime-requirements) for the versions the
Skills target.

Linux and macOS:

```bash
curl -fL https://raw.githubusercontent.com/dcc-mcp/dcc-mcp-cli/main/scripts/install-cli.sh -o install-cli.sh
cat install-cli.sh
sh ./install-cli.sh
```

The Unix installer places `dccmcp` in `~/.local/bin` and does not change
`PATH`. Add that directory to your shell profile so `dccmcp` is available in
future sessions, then open a new terminal:

```bash
export PATH="$HOME/.local/bin:$PATH"
```

Windows PowerShell:

```powershell
Invoke-WebRequest https://raw.githubusercontent.com/dcc-mcp/dcc-mcp-cli/main/scripts/install-cli.ps1 -OutFile .\install-cli.ps1
Get-Content -Raw .\install-cli.ps1
& .\install-cli.ps1
```

Installing from the catalog needs `git` on `PATH`. Confirm it is available
before continuing:

```bash
git --version
```

Open a new terminal after installation. The two Skills are separate catalog
entries — `dcc-asset-itchio` and `dcc-game-itchio-publish` — so install each
one explicitly with `--reload`, which asks running adapters to re-scan their
skill paths:

```bash
dccmcp marketplace install dcc-asset-itchio --reload
dccmcp marketplace install dcc-game-itchio-publish --reload
```

These commands resolve the pinned commit recorded in the official
marketplace catalog, so no manual interpreter setup or manual skill copy is
needed for normal use. The compatibility alias `dcc-mcp-cli` accepts the same
commands.

To confirm an adapter has actually loaded a Skill, use `load-skill` for each
Skill the adapter did not auto-load; it prints the Skill's registered tools:

```bash
dccmcp load-skill itchio-assets --dcc-type <dcc> --instance-id <id>
dccmcp load-skill itchio-publish --dcc-type <dcc> --instance-id <id>
```

`dccmcp marketplace list-installed` lists locally installed packages, but it
does not show whether an adapter has loaded a Skill, so it is not an
activation check.

![Asset discovery, verification, and delivery workflow](docs/images/dcc-itchio-showcase.webp)

Illustration generated for this repository; it contains no third-party logos,
copied marketplace thumbnails, or product UI.

## Skills

### `itchio-assets`

- Browse only itch.io's official game-assets RSS feed.
- List and inspect asset projects with direct download-key ownership on the
  authenticated account through the official Butler daemon API.
- Download one exact owned upload without running installers or downloaded code.
- Require explicit license evidence before any download, then return a validated
  DCC-MCP `AssetDescriptor` with hashes and attribution.

License text and the HTTPS source URL are supplied by the caller. The Skill
checks their presence and format but does not fetch the URL or verify that the
terms apply to the selected upload; review the source and terms independently.

This Skill does not buy assets, scrape project pages, infer a license from price
or ownership, or import downloaded content into a DCC application.
Version 0.1 fails closed for bundle-only ownership.

### `itchio-publish`

- List projects owned by the authenticated creator account.
- Inspect Butler channels and their head/pending build states.
- Create a hash-bound preview receipt for a prepared game build.
- Revalidate the source tree, license provenance, Butler binary, channel parent,
  and preview result before an authenticated `butler push`.

Publishing consumes `license-provenance.json` produced by the marketplace
`game-release-package` Skill. Core's asynchronous job cancellation terminates
the local Butler process only; it is not a remote build rollback.

## Runtime requirements

- DCC-MCP Core 0.22.2 or newer, as declared by both Skills
- Python 3.7 or newer for production scripts
- itch.io Butler 15.29.0 or newer for asset operations, or 15.30.0 or newer
  for publishing
- `ITCHIO_API_KEY` or `BUTLER_API_KEY` in the local environment for
  authenticated API operations; publishing can also use credentials created by
  `butler login` for Butler commands

The API key is never accepted as a tool argument, written to a receipt, placed
on a command line, or returned in tool output. The asset Skill passes it to an
ephemeral, isolated Butler daemon over JSON-RPC and removes that daemon's local
state after the request.

Python 3.7 compatibility is an explicit production contract. The CLI is the
standard installation path; this repository's Python 3.7 syntax check remains
in CI and must not be removed.

## Development

```powershell
python -m pip install "dcc-mcp-core>=0.22.2" "pytest>=7.4,<9" "PyYAML>=6" "ruff>=0.9" Pillow
python scripts/validate_skills.py
python -m pytest -q
ruff check .
```

All network and Butler unit tests use fixtures or fake processes. CI never
performs a real upload or download.

## License

MIT

## PyPI status: not published

This repository is an **agent skill pack**, not a distributable Python package.
It contains no importable module under `src/` — the deliverable is the set of
markdown skill definitions under `skill/`, which agents load from the repository
or the skill marketplace rather than via `pip install`.

It is therefore intentionally **not published to PyPI**, and no release
workflow exists for that purpose. Tracked in [PIP-3630][pip3630].

[pip3630]: https://monica.woa.com/issues/01a0d880-e0c8-7ee2-8f7c-ccc783e279dc
