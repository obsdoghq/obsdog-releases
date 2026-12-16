# ObsDog downloads

ObsDog is a local-first knowledge tool for people and AI: search Markdown,
preserve revision history, and record which retrieved knowledge was useful.

This repository distributes official binaries and installation documentation.
It does **not** contain the proprietary application source code.

[Send feedback](https://github.com/obsdoghq/obsdog-releases/issues/new/choose) ·
[Feedback privacy guide](FEEDBACK.md) ·
[AI-client setup](https://github.com/obsdoghq/skills/blob/main/docs/SETUP.md) ·
[Structural Care and recovery](guides/structural-care.md) ·
[Local availability and maintenance](guides/local-maintenance.md) ·
[Storage and backup](guides/storage-and-backup.md)

Internal implementation is tracked in Project draft tickets, not duplicate Issues
or TODO checklists. Public issues remain feedback intake. Follow the feedback
privacy guide; private release and operations plans remain separate.

## Quick Start — CLI + AI plugin

On Apple silicon macOS or Linux x64 with Codex or Claude Code already installed,
run the first-party installer at `https://obsdog.ai/install.sh`. It pins and
checksum-verifies the public [agent setup helper](scripts/setup-agent.sh),
which installs/reuses the CLI and then installs the plugin for **one** chosen
client. A missing CLI uses Homebrew on macOS or the standalone installer on
Linux. For Codex:

```sh
curl -fsSL https://obsdog.ai/install.sh | sh -s -- --client codex
obsdog version
obsdog document list
```

For Claude Code, change the final flag to `--client claude`. To inspect the
entry before execution, download and read it first:

```sh
curl -fsSLo obsdog-agent-install.sh https://obsdog.ai/install.sh
less obsdog-agent-install.sh
sh obsdog-agent-install.sh --client codex
```

The entry pins the immutable
[helper source](https://github.com/obsdoghq/obsdog-releases/blob/dd4bd7f3e5dbd220ffbbaf6b976eb2587075c1b7/scripts/setup-agent.sh)
and its SHA-256; append `--dry-run` to preview actions. It needs network access to
the release downloads/Homebrew/plugin marketplace during installation, but local Personal use
needs no account or connection. An empty list is normal. In a **fresh agent
session**, invoke ObsDog `find` to check that the skill loads. The helper does
not create sample knowledge, sign in, sync, upload, or edit global instructions.
If either half fails, it reports the failed stage; rerun after fixing that stage.
The installer sends no success telemetry. Public website command-copy counts
require diagnostics consent and represent interest, not completed installs.

CLI-only use needs no plugin; use either method below. Installing the
[plugin](https://github.com/obsdoghq/skills) by itself does **not** install the
CLI. The [setup guide](https://github.com/obsdoghq/skills/blob/main/docs/SETUP.md)
covers optional proactive agent instructions without overwriting global files.

## Linux x64 support

v0.2.20 is the first public Linux release. Linux x86_64 uses the
`linux_amd64` standalone archive and needs no Homebrew. Each supported platform
has its own SPDX SBOM; the shared checksum manifest covers both archives and
all release metadata. Earlier releases, including v0.2.19, are macOS-only.

The read-only **Verify published Linux installation** workflow runs on a
GitHub-hosted Linux runner after publication. It downloads the exact public
installer and checksum manifest without authentication, verifies a fresh
install in a temporary profile, and checks local knowledge and the public
updater. A separate temporary profile verifies an update from the specified
previous stable release, unchanged document/block identities and recorded events,
and the exact retained original executable. It neither builds nor publishes
binaries. Run it with the current and previous stable release versions; pass an
explicit earlier version when checking a historical upgrade path.

Local Personal use and stdio MCP need no account or GUI. Cloud login/sync uses
an unlocked Linux Secret Service keyring over D-Bus by default. v0.2.21 adds an
explicit, independently keyed encrypted-file choice when that service is absent;
see [Linux cloud login](guides/linux-cloud-login.md). No automatic or plaintext
credential fallback is enabled.

## CLI free beta — Apple silicon macOS and Linux x64

No account or GitHub login is required for local use. Choose **one** installation
method: Homebrew on macOS, or the standalone installer on either platform.

### Homebrew — Apple silicon macOS

```sh
brew install obsdoghq/tap/obsdog
obsdog version
```

The [official tap](https://github.com/obsdoghq/homebrew-tap) installs the exact
checksum-pinned CLI binary and its license notices. Check `obsdog version` after
installation or upgrade. If Homebrew requests trust,
review and approve this formula only; whole-tap trust is unnecessary.

### Standalone installer

v0.2.44 [improves local failure diagnostics](releases/v0.2.44.md) for
retrieval, capture, document updates and writer contention.

v0.2.43 [fixes a block-order conflict during first history download](releases/v0.2.43.md).
Keep your existing profile and connection, update, then retry `sync pull`.

v0.2.42 connects your account first and authorizes each Space separately.
See the [headless cloud login and recovery guide](guides/linux-cloud-login.md).
Login alone does not synchronize or change your local knowledge.

v0.2.41 [repairs full-history download for larger retained histories](releases/v0.2.41.md).

v0.2.40 [aligns search activity counts and result stages](releases/v0.2.40.md).
Other recorded declarations remain visible as uncounted; missing eligibility
evidence stays unknown. Restart your dashboard after upgrading.

v0.2.39 [makes readiness, storage and backup coverage explicit](releases/v0.2.39.md).
Read the [storage and backup guide](guides/storage-and-backup.md) for physical
measurements, compressed bytes and optional private draft preservation.

v0.2.38 [makes accepted work and correction recovery explicit](releases/v0.2.38.md).
Read, mutation, search observation and Care receipt outcomes are independent.
A failed correction retains private local intent and reports target-only retry
instructions. Commands share a default 60s cancellation deadline; current
inventory excludes settled redirects. Doctor identifies stale release caches,
and owned dashboards support authenticated restart. See the
[acceptance and recovery guide](guides/accepted-work.md).

v0.2.37 [supports bounded activity retention and complete recovery](releases/v0.2.37.md).
A Space explicitly enabled for the new policy keeps current knowledge, retains
older versions only within seven days and the latest ten including current,
and preserves small daily aggregates after raw activity details expire.
Verified recovery checkpoints and subsequent updates preserve original identities
and unresolved local work. Installing this version does not activate a policy.
See [history retention and recovery](guides/history-retention.md).

v0.2.36 [separates knowledge access from observation persistence](releases/v0.2.36.md).
Ordinary access no longer runs snapshot cleanup. Inspect exact next-read targets,
writer phase/owner diagnostics and draft metadata, retire temporary documents
without a sink, and preview/apply explicit compaction. Complete bounded structural
diagnostics connect IDs, ordinals and previews; exact-head parent repair preserves
content and order. Move/update have read-only previews. Local MCP failures carry
structured errors without a default normal result. Read the
[availability and maintenance guide](guides/local-maintenance.md).

v0.2.35 [adds explicit structural Care and contention diagnostics](releases/v0.2.35.md).
Retire sections, insert headings, reparent subtrees and transfer disjoint roots
with exact history. Use read-only checks, separate writer readiness and current
capabilities; [the guide](guides/structural-care.md) covers both existing schema12
and fresh schema13 without automatic migration.

v0.2.34 [adds import recovery drafts, split previews and explicit title headings](releases/v0.2.34.md).
It also rejects misplaced search flags and reports writer admission failures and
separate runtime capabilities. Existing sessions need a reconnect to load updated
guidance; a plugin update does not install the CLI or replace a running server.

v0.2.33 [shares snapshot membership and reuses learned sample derivation](releases/v0.2.33.md).
Existing schema12 libraries stay supported without migration; fresh libraries
use13. Read the [optional backup-first transition](guides/local-schema-migration.md)
before changing a library. Sharing does not shrink existing files or guarantee
faster commands.
The [v0.2.32 current-text reuse and connected batches](releases/v0.2.32.md) remain included.
The [v0.2.31 atomic authoring commands](releases/v0.2.31.md) remain included.
The [v0.2.30 cold recovery correction](releases/v0.2.30.md) remains included for retention-enabled Spaces,
including existing built-in labels and original partial history. Current links
remain usable, original observations keep their identities, and expired full
bodies are explicitly unavailable.
See the [history and recovery guide](guides/history-retention.md).

Download the installer and checksum manifest from the same immutable release,
inspect them, then install:

```sh
curl -fL --proto '=https' -o obsdog-install.sh https://github.com/obsdoghq/obsdog-releases/releases/download/v0.2.44/install.sh
curl -fL --proto '=https' -o obsdog-checksums.txt https://github.com/obsdoghq/obsdog-releases/releases/download/v0.2.44/checksums.txt
if command -v sha256sum >/dev/null 2>&1; then
  sha256sum obsdog-install.sh
else
  shasum -a 256 obsdog-install.sh
fi
# Compare that hash with the install.sh entry in obsdog-checksums.txt.
less obsdog-install.sh
sh obsdog-install.sh --dry-run
sh obsdog-install.sh
export PATH="$HOME/.local/bin:$PATH"
obsdog version
obsdog --help
obsdog --licenses
```

The installer selects the OS/CPU, then verifies the binary archive checksum and version before replacing
only `~/.local/bin/obsdog`. It does not modify project files or knowledge data.
An optional `--install-dir /absolute/path` selects another standalone location.
SHA-256 verifies integrity against the release manifest; it is not an Apple
notarization ticket or an independent publisher signature.

The release includes the binary license, third-party notices, SPDX inventory,
source revision identifier, and checksum manifest. These terminal CLI archives
are not the notarized macOS desktop application. Intel macOS, Linux ARM64,
Windows and a public macOS app download are not offered by this release. v0.2.0 removes
project initialization and path-based Space selection. It retains explicit AI authorship, history-preserving Personal
adoption and current hosted OAuth compatibility. It adds revision-bound source
declarations, authoring reviews and source/temporal filters. Connected care writes
require server v0.1.26 and compatible active clients; keep recoverable backups.
v0.1.15 corrects v0.1.14's rejection of normal newline-terminated block replacement
files without weakening the single-block or current-revision guards. v0.1.16
derives fading, revision-bound usage activation from real observations and adds
bounded same-query adaptive ranking, with `--ranking lexical` as the baseline.
No source or history is deleted; no unobserved note is rated bad. Use
`obsdog memory show --format json` to inspect the evidence and policy.
Installing it does not upload data or merge libraries automatically.

v0.2.1 fixes current lexical scoring: retained historical snapshots and incoming
trace chunks no longer distort current scores. Snapshot selection is independent
of timestamp ordering, and equivalent reindexing retains deterministic ordering.
The `lexical/current-v1` baseline preserves source history and recorded evidence;
it does not claim an independently demonstrated hit-rate improvement.

## What to do after installation

v0.2.28 [clarifies feedback rubrics and import collision diagnostics](releases/v0.2.28.md).
Use `obsdog feedback add --help` for the allowed values and exact opened/used-hit
requirements. A refused import identifies source-path, current-content-hash or
both matches; inspect the existing document before choosing an update, a
confirmed unrelated source file or an intentional fork.

v0.2.27 [fixes existing-history transfer from current libraries and exact-plan
retry](releases/v0.2.27.md). It preserves schema 12 and existing history.
Installation does not start a transfer or change your selected Space.

v0.2.26 [receives compatible remote MCP evidence and document maintenance
history](releases/v0.2.26.md). It preserves schema 12. Pause older writers before
receiving this profile into a shared local library; its compatibility fence
refuses writers that cannot preserve those records. Installation does not
prepare a Space, enable sync or grant remote permissions.

v0.2.25 [recovers verified original ancestry during sync pull](releases/v0.2.25.md)
when historical retrieval revisions are missing on a receiving device. It
preserves schema 12 and pending work. Retained retrieval history does not
replace current content.

v0.2.24 [adds bounded sync-page recovery, identifier navigation hints and prior
standalone executable retention](releases/v0.2.24.md). Schema 12, recorded
evidence and ranking remain unchanged; installation does not migrate a library.

v0.2.23 [repairs sync receipt ordering, OAuth credential coherence and history
transport diagnostics](releases/v0.2.23.md), with bounded label-review diagnostics
and exact-time Care activity ordering. It preserves v0.2.22's schema 12;
already-transitioned libraries need no repeat migration. Schema-11 libraries
still require the separate backup-first transition below.

v0.2.22 [adds shared historical storage and local dashboard facts](releases/v0.2.22.md).
New libraries use schema 12. **Existing schema-11 libraries need the separate,
backup-first transition tool**; installing the CLI does not migrate them, and
normal commands refuse unsupported schemas before writable initialization.
Read the [exact 11 → 12 migration guide](guides/local-schema-migration.md)
before replacing a runtime used by an existing library. Pause only its writers,
keep private consistent backups, reconnect its MCPs and restart its dashboard.
This read-oriented beta retains write/WAL costs; it is not a guarantee of faster
writes, smaller temporary WAL files or improved retrieval quality.

v0.2.21 [adds explicit encrypted credential storage for Linux without a keyring](releases/v0.2.21.md).
The OS store remains the default; separately provision the key and approve cloud
login only if you choose that backend. Schema 11, local knowledge, search and
history are unchanged. Installing does not sign in or upload data.

v0.2.20 [adds Linux x64 binaries and the matching agent setup path](releases/v0.2.20.md).
It uses the same product code and schema 11 as v0.2.19, with no additional
schema migration, ranking change or cloud-sync opt-in. Homebrew installations
update with `brew upgrade obsdoghq/tap/obsdog`; standalone installations use
`obsdog update`. Restart owned dashboards and reconnect existing MCP sessions
after upgrading. Review the [agent update checklist](https://github.com/obsdoghq/skills/blob/main/docs/SETUP.md#updating-cli-and-agent-guidance),
including the ObsDog section of AGENTS.md / CLAUDE.md; never overwrite unrelated instructions.

v0.2.19 [exposes running-viewer identity and safely reclaims unobserved derived
snapshots](releases/v0.2.19.md). Use `obsdog dashboard status` after upgrading.
Reconnect existing MCP sessions before using the migrated library; passive
dashboard reads do not migrate it. Schema 11 does not support old-writer
downgrades. This changes neither ranking weights nor cloud-sync permission.
Read the [local schema migration guide](guides/local-schema-migration.md)
before opening an old library with the new CLI. Its inspectable, offline
helper defaults to a metadata-only check and requires explicit application.
Legacy v0.2.18 does not refuse future schemas; disconnect its MCP sessions.

v0.2.18 [adapts Graph scale to the map and viewport](releases/v0.2.18.md):
bounded node/click sizes, representative titles and reversible zoom/Fit retain
every loaded document, including dense and independent maps.

v0.2.17 [shows all loaded documents together](releases/v0.2.17.md), including
independent notes, in the shared hosted/offline Graph. Circular focus emphasizes
direct neighbors without hiding the rest of the map. Explicitly opened dashboard
deep links work while cross-site API access remains blocked. Restart running
dashboard and MCP processes after updating.

v0.2.16 [introduced the shared visual system](releases/v0.2.16.md); v0.2.17
replaces its component-at-a-time navigation with the full map.

v0.2.15 [adds a one-time local Graph reveal and optional read-only search,
recovery and Git-source diagnostics](releases/v0.2.15.md). It does not change
the graph layout or default search ranking.

v0.2.14 [shows whether old labels apply to the current revision, lists
recorded source checks for follow-up, and adds a guarded section append to
existing documents](releases/v0.2.14.md). Connected append requires the
server's exact-Space capability; installing this CLI does not enable sync.

v0.2.13 [distinguishes legacy newline normalization from structural damage,
clarifies retired duplicate groups and adds bounded Korean no-hit
hints](releases/v0.2.13.md). New zero-hit traces record an explicit frozen
candidate count; older missing counts remain unknown.

v0.2.12 [guards structural edits, separates diagnostic search from observed
retrieval and organizes dense local Graphs](releases/v0.2.12.md). `doctor`
detects old Markdown layout mismatches but does not repair them.

v0.2.11 [adds retrieval-run listing, same-query re-hit checks and bounded
adjacent-topic hints](releases/v0.2.11.md). A hint is navigation, not proof of
an exact answer or a recorded use.

v0.2.10 [adds conditional document correction and duplicate supersession](releases/v0.2.10.md).
For a connected Space, use a compatible server and recheck exact-Space care
capability before these actions. After upgrading, restart running `obsdog mcp`
and `obsdog dashboard serve` processes; reconnect agent sessions as needed.

v0.2.8 [prevents accidental duplicate imports and hides deprecated knowledge in
new searches by default](releases/v0.2.8.md). `document import` is create-only;
`--fork` is an explicit separate copy, not an update. Use `obsdog doctor` to
inspect exact duplicate candidates and `--include-deprecated` for hidden but
still-active knowledge. Superseded retired blocks remain absent; inspect their
exact document ID/history instead. See [hide versus retire](guides/knowledge-care.md#hide-or-retire-a-duplicate).

v0.2.7 [detects an old dashboard left running after a CLI upgrade](releases/v0.2.7.md).
Stop and rerun `obsdog dashboard serve` after upgrading, then refresh the
browser; refreshing alone cannot replace the server. The dashboard shows this
instruction if it sees that its executable was replaced. It does not terminate
another process automatically.

v0.2.6 adds [recent activity, device-local time display and quiet update
notices](releases/v0.2.6.md). Daily trend buckets remain UTC. The update check
never uploads knowledge and can be disabled. Read [dashboard details](guides/local-dashboard.md).

v0.2.5 keeps returned-only searches in the event history but excludes them from
the bounded Living-memory scoring input. A library with many unopened results
can still project its observed opens and evaluations; overflow from potentially
scoring events still falls back explicitly to lexical search. This patch does
not delete knowledge, change the scoring weights or prove a retrieval gain.
See [release notes](releases/v0.2.5.md).

v0.2.4 adds [bounded AI care](guides/ai-care.md): checked updates, splits,
extraction/merge and conditional recovery with exact history and attributable
outcomes. Connected structural care needs server v0.1.29+, compatible active
writers and explicit preparation of the existing connection. It does not enable
sync or run automatic maintenance. See [release notes](releases/v0.2.4.md).

v0.2.3 adds [frozen search pages](guides/search-pages.md), explicit first-page-use
samples, relative document links, separate comment proposals and compact observed
memory summaries. [Release notes](releases/v0.2.3.md) explain the boundaries.

v0.2.2 adds Unicode-normalized, whitespace-insensitive substring search, typed
`care source` checks, `document list` and an [offline dashboard](guides/local-dashboard.md).
The dashboard shows Top 1/3/10 utilization with samples/coverage, activity trends,
useful ratings, edits and restructuring. Unobserved use is unknown, not failure;
updates are activity, not proven improvement. See [release notes](releases/v0.2.2.md).

Use the same Personal knowledge from any directory, with no setup required:

```sh
obsdog document import --file README.md
obsdog document list
obsdog search "installation"
obsdog dashboard serve
```

Knowledge lives under `~/.obsdog`. Commands default to Personal; select another
existing library with `--space <space-id>`. A missing explicit ID fails visibly
rather than writing elsewhere. If multiple existing libraries make the default
ambiguous, use `obsdog space default --set <space-id>`. `init`, `--path` and
`--source-path` are removed, without compatibility aliases. The current directory
and old project bindings do not select a Space. The Wiki uses
`http://127.0.0.1:47777` by default. Use `obsdog <command> --help` for options.
Local usage is not metered and does not require network access.

For Homebrew installations, use `brew update` then
`brew upgrade obsdoghq/tap/obsdog`. For standalone installations:

```sh
obsdog update --check
obsdog update
```

The public binary uses this repository's releases for updates without a token.
Development (`odev`) and package-manager installations are not overwritten.
Users of the earlier private CLI should run this installer once to adopt the
public update channel. Installation does not migrate or discard Space data.

The v0.2.8 source package passed local race/vet, installer integrity, archive
decoder, SPDX and checksum checks. Anonymous published installation (including
paths with spaces), v0.1.8-to-v0.2.8 update, retained synthetic knowledge and
agent attribution also passed. Homebrew validation is recorded in the
[official tap](https://github.com/obsdoghq/homebrew-tap#maintainers).
v0.1.7 is a superseded packaging candidate;
its unchanged archive is retained for audit and is not recommended.

Use `command -v obsdog` to confirm which installation owns the command. Do not
install both methods onto your PATH unintentionally. `brew uninstall obsdog`
removes the Homebrew package, not your `~/.obsdog` knowledge or project bindings.

AI callers should use `--actor-type agent --actor your-agent` on `document import`,
`block update`, `search`, `search open` and `search use`, and the separate `--evaluator-type agent
--evaluator your-agent` flags on `feedback add`. JSON output alone does not
identify the caller as an agent. In project instructions, name an exact Space ID
when that project needs a different boundary, and pass it explicitly on every
command; do not infer it from a working directory. Use ObsDog skills/plugin
v0.3.5 or newer for task-entry recall, authorized selective capture and bounded
care guidance. See [v0.2.4 release notes](releases/v0.2.4.md) and
[the source-aware care guide](guides/knowledge-care.md) for the exact JSON and
safe AI workflow. Source checks are not task usefulness; unknown notes are not
silently verified. [Living memory](guides/living-memory.md) explains observed
connections, decay and the bounded ranking adjustment. No background worker,
automatic factual inference or deletion is enabled. Performance improvement is
an evaluation question, not a claim established by shipping this policy.

## Optional hosted Personal beta

Guarded cloud signup is open for controlled beta testing at
[ObsDog App](https://app.obsdog.ai). Limits are one Personal Space,
three active device sessions, 500 MiB retained cloud data and 10,000 new sync
operations per UTC month, initially up to 100 hosted accounts. History and sync
copies count toward cloud storage; these are not quotas on local files.
There is no checkout, hosted AI credit, or automatic paid conversion.

Local and hosted libraries must have the same Space identity to synchronize.
Signing in does not backfill an older offline library. If both Personal libraries
already contain data, use the advanced `sync adopt-preview` / `sync adopt`
workflow only after reviewing whole-Space upload, private backups and the plan.
It preserves historical evidence and keeps the original read-only; verify
readback before `space activate-adopted`. This is private managed sync, not
end-to-end encryption. See `obsdog sync --help` for the exact available commands.

Fresh-account and independent-network acceptance are still in progress; this
is not a general-availability announcement. Existing users can continue even
when new signup capacity is paused. New organizations, a public TestFlight
link and an App Store release are not part of this download. The current status
is documented at [ObsDog](https://obsdog.ai) and [Docs](https://docs.obsdog.ai).

## Feedback and security

Use the [guided feedback forms](https://github.com/obsdoghq/obsdog-releases/issues/new/choose)
for bugs, first-use experiences or ideas. Read [the safety guide](FEEDBACK.md)
before posting; never attach documents, tokens, unredacted logs or personal data.
For a security concern or account-specific support, email
[support](mailto:jh145478@gmail.com) rather than posting publicly.

Hosted use is covered by the [Terms](https://obsdog.ai/terms/) and
[Privacy Policy](https://obsdog.ai/privacy/). Keep recoverable backups during
beta. A public download does not promise a service-level agreement.

## Documentation checks

Before publishing changes, run `python3 -m unittest discover -s tests` and
`python3 scripts/check_public_content.py`. These checks flag common accidental
internal details without printing matched values. They supplement review and
do not certify historical commits, remote release metadata or binary contents.
