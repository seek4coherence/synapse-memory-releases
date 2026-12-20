# Synapse Memory 1.0.3 | Manual Windows x64 installation

**Advanced installation for Windows x64.** Choose one installation method. The standard installer includes Python, all dependencies, the local model and a desktop launcher. This ZIP uses a separately installed Python and a command-line launcher. Both use the same engine, memory limit and $30 Unlimited license. They use separate data folders. Do not install both against the same database.

The ZIP includes native Windows x64 modules for CPython 3.12. You do not need Cython or a compiler to use it. Read TERMS.txt and PRIVACY.txt before installing. Use a fresh install root for this build. Older source ZIPs and compiled ZIPs use different file lists and cannot update each other in place.

## Clean-machine install (Windows 11 x64, PowerShell)

### 1. Prepare Windows

Install the [Microsoft Visual C++ x64 runtime](https://aka.ms/vs/17/release/vc_redist.x64.exe) if missing. This prerequisite may require administrator approval. Install [64-bit CPython 3.12](https://www.python.org/downloads/release/python-31210/) with **pip** and the **Python Launcher**. Use the Windows 64-bit installer. Keep Python installed while using Synapse. Open a new PowerShell window. No execution policy changes are required.

You need internet access to PyPI, its wheel CDN and the embedding model hosts during setup. The locked Windows package uses sqlite-vec without the optional HNSW accelerator.

### 2. Verify and install the ZIP

Download the ZIP and matching .sha256 file from [GitHub Releases](https://github.com/seek4coherence/synapse-memory-releases/releases/tag/v1.0.3) into one folder. Leave the ZIP intact. During installation, read the agreement, type `I AGREE` and press Enter to accept. Any other response cancels setup before dependencies or data are installed. Open PowerShell in that folder. Compare the checksum with the one provided by the maintainer through a trusted channel. The sidecar detects file corruption but does not authenticate the publisher.

```powershell
$ErrorActionPreference = 'Stop'
$Python = py -3.12 -c "import struct, sys; assert struct.calcsize('P') == 8; print(sys.executable)"
if ($LASTEXITCODE -ne 0 -or !$Python) { throw '64-bit Python 3.12 required' }
$Zip = (Resolve-Path '.\synapse-memory-1.0.3-windows-x64.zip').Path
$Expected = ((Get-Content -LiteralPath "$Zip.sha256" -Raw).Trim() -split '\s+')[0]
if ($Expected -notmatch '^[0-9a-fA-F]{64}$' -or (Get-FileHash -LiteralPath $Zip -Algorithm SHA256).Hash -ne $Expected) {
    throw 'Checksum mismatch. Stop here.'
}
$Expanded = Join-Path $env:TEMP ('synapse-bootstrap-' + [guid]::NewGuid())
Expand-Archive -LiteralPath $Zip -DestinationPath $Expanded -ErrorAction Stop
$Root = Join-Path $env:LOCALAPPDATA 'SynapseMemory\v1'
$Db = Join-Path $env:USERPROFILE '.synapse-memory-release\memory.db'
& $Python -E -s "$Expanded\release_manager.py" install --archive $Zip --sha256 $Expected --root $Root --db $Db
if ($LASTEXITCODE -ne 0) { throw 'Synapse install failed' }
```

The manager creates an isolated virtual environment, verifies wheel hashes and checks the installation. Use a fresh root and a separate database outside it. Do not reuse an existing database from a different installation. If this manual installation already exists, see the update section below.

### 3. Initialize and open Memory Explorer

Run the following before the first MCP connection. The dry run initializes the database and loads the default embedding model without rewriting existing embeddings. Keep this Windows profile and its model cache for offline use. If the model download fails, restore connectivity and repeat this step. The default cache under Windows TEMP can be cleared by disk cleanup.

```powershell
$Launcher = Join-Path $env:LOCALAPPDATA 'SynapseMemory\v1\synapse.py'
py -3.12 -E -s $Launcher status
py -3.12 -E -s $Launcher serve migrate-embeddings --dry-run
if ($LASTEXITCODE -ne 0) { throw 'Model or database initialization failed' }
py -3.12 -E -s $Launcher license status
py -3.12 -E -s $Launcher explorer
```

Expect version 1.0.3, channel production, Free 0/50 and a ready semantic engine. Allow model loading to finish. Verify List and Graph switch views. Close Explorer with Ctrl+C in the terminal. To reopen from a new terminal, run `py -3.12 -E -s "$env:LOCALAPPDATA\SynapseMemory\v1\synapse.py" explorer`. For a busy port add `--port 8766`. Keep the unauthenticated interface on loopback.

### 4. Connect your AI client

Generate the local stdio configuration in PowerShell. Copy the paths into your client, merging with existing entries. Leave the server transport on stdio.

```powershell
$Python = py -3.12 -c "import sys; print(sys.executable)"
$Launcher = Join-Path $env:LOCALAPPDATA 'SynapseMemory\v1\synapse.py'
@{mcpServers=@{'synapse-memory'=@{command=$Python;args=@('-E','-s',$Launcher,'serve')}}} | ConvertTo-Json -Depth 5
```

Reconnect the client. Ask it to use the memory tool for stats, save a distinctive test fact and recall it. Refresh Explorer to confirm it sees the same record. Keep project and model settings consistent. The launcher pins the database chosen at install.

### 5. Check Free and Unlimited

Free shares 50 active user memories across all projects in this database. The 50th active save opens the offer. The next save is blocked and the draft stays open. Deleting or superseding an active record frees space. Unlimited costs $30 once. Enter a Gumroad license key only in the local masked dialog or at the hidden prompt from `py -3.12 -E -s $Launcher license activate`. Never put a key in commands, chat or logs. Retry the draft after activation. The receipt under the Windows profile in .synapse-memory-release works offline and cannot detect later revocation. No purchase is needed for Free.

## User-initiated update and recovery

1. In PowerShell, run `py -3.12 -E -s $Launcher check`. Close Explorer, close/disable every MCP client that owns this server and stop any other tool using the DB. The manager refuses to switch while installed commands hold a runtime lock. It never kills or restarts them.
2. Use the version offered by the check command, for example `py -3.12 -E -s $Launcher update 1.0.4` if 1.0.4 is available. For a verified local archive use `py -3.12 -E -s $Launcher update-local --archive $Zip --sha256 $Expected`. The update must be newer and use the same channel and binding. Neither command changes the DB or receipt contents. Dependencies are installed in a new version slot, smoke runs on a temporary DB, then SQLite's backup API snapshots the configured DB including committed WAL changes. The backup is checked and its path is recorded before the launcher pointer is replaced atomically. Any schema upgrade occurs on the **next user-initiated runtime launch**. Allow space for an additional environment, a database snapshot and temporary files. Keep snapshots private; they contain your memory data.
3. Run `status` and record the new version and backup path. Start MCP and Explorer yourself; check data and quota status before doing new writes. Old versions and backups are retained. Unfinished scratch folders or unselected version slots after a power loss are not selected on retry; use a fresh retry, not a manual move or merge of environments. A failed download, hash check, dependency install, smoke or snapshot does not select the new release.
4. **Do not point old code at a database the new code may have migrated.** If startup or verification fails after selection, stop all clients. Preserve the current DB **with** its sidecars and keep the backup and both version slots. Copy the checked pre-update backup (standalone DB, no copied sidecars) to a new, empty recovery directory. Verify the prior version with that **copy** using the prior verified ZIP in a separate install root and the recovery DB as `--db`; reuse the same Windows profile only if its activation binding is the same. Manually point your client at the recovery launcher only after validation. Keep the original DB and sidecars untouched for diagnosis/export; the pre-update snapshot lacks writes made after it. If there is no snapshot or clients accessed the DB outside the supported launcher, stop and investigate before trying recovery. There is no automatic rollback or uninstall/data-removal command.



For help or commercial use, contact support@businessedgeanalytics.com. Do not send license keys or database contents.
