# DCC itch.io Skills

Two independently installable DCC-MCP Skills for safe itch.io asset acquisition
and preview-gated game publishing.

## Installation

Install the official `dccmcp` CLI, then add this repository as a pinned
marketplace source. The CLI places `dccmcp` on `PATH` and creates the
`dcc-mcp-cli` compatibility alias for existing automation.

Linux and macOS:

```bash
curl -fL https://raw.githubusercontent.com/dcc-mcp/dcc-mcp-cli/main/scripts/install-cli.sh -o install-cli.sh
cat install-cli.sh
sh ./install-cli.sh
```

Windows PowerShell:

```powershell
Invoke-WebRequest https://raw.githubusercontent.com/dcc-mcp/dcc-mcp-cli/main/scripts/install-cli.ps1 -OutFile .\install-cli.ps1
Get-Content -Raw .\install-cli.ps1
& .\install-cli.ps1
```

Open a new terminal after installation, then install both Skills:

```bash
dccmcp marketplace add-repo dcc-mcp/dcc-itchio --commit <full-40-character-commit>
dccmcp marketplace install dcc-itchio --reload
dccmcp marketplace list-installed
```

Use a full commit object ID from this repository's release history; the CLI
requires a pinned source for direct repository installs. The compatibility
alias `dcc-mcp-cli` accepts the same commands. No manual interpreter setup or
manual skill copy is needed for normal use.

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
