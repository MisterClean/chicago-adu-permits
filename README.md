# Chicago ADU preapproval and building-permit bot

A small Rust command-line service that watches Chicago's [Additional Dwelling Unit Preapproval Applications](https://data.cityofchicago.org/Buildings/Additional-Dwelling-Unit-Preapproval-Applications/j4h8-ug9m/about_data) and [Building Permits](https://data.cityofchicago.org/Buildings/Building-Permits/ydr8-5enu/about_data). It announces newly qualifying preapprovals and newly issued building permits linked to them, with separately queued map replies.

Preapproval and permit issuance are separate events. A preapproval card says a building permit is still required. A permit card says the City issued a permit; it does not say construction is complete. One preapproval application may request multiple ADUs and receive more than one building permit.

## Start with publishing disabled

Requires Rust 1.88 or later and a C compiler for bundled SQLite. CI runs on Ubuntu 24.04 for pull requests and pushes to `main`. Build the release binary away from a memory-constrained server.

```sh
cargo build --release --locked
cp config.example.toml config.toml
./target/release/adu-bot --config config.toml ingest
./target/release/adu-bot --config config.toml ingest-permits
./target/release/adu-bot --config config.toml status --json
./target/release/adu-bot --config config.toml preview --application-id 955045
./target/release/adu-bot --config config.toml preview --application-id 955045 --image state/preview.jpg
./target/release/adu-bot --config config.toml publish --dry-run
```

The first complete scan of each source establishes its own baseline and suppresses historical announcements. An empty dry run immediately afterward is expected. Preview renders selected facts without queueing or posting them. Neither preview nor dry run requires Bluesky credentials. Previewing a nonapproved application is for template inspection only; the queue enforces eligibility.

See [permit announcements](docs/permit-announcements.md) for matching rules, review commands, map replies, and the rollout sequence.

Use a dedicated Bluesky account and a revocable **app password**. Configure the account DID and optionally its handle in `[bluesky]`. Supply the password through `BLUESKY_APP_PASSWORD` or a protected file, and optionally set `SOCRATA_APP_TOKEN`. The CLI does not automatically load `.env` files. The PDS advertised in authenticated session identity is used for record operations. Sessions are persisted privately with rotated access and refresh tokens. Run `adu-bot --config config.toml adapter check` to verify credentials without posting.

Publishing remains disabled until `publish_enabled = true` is explicitly configured. See the [authenticated acceptance gate](docs/operations.md#authenticated-release-gate) before enabling production.

## Announcement cards

Post text starts with “New ADU preapproved” and dynamically includes the positive `adu_applying_for` count proposed for the property, the type supported by the `conversion_unit` / `coach_house` flags (Conversion, Coach house, or both), and calendar days from `submission_date` to `action_date`. Timing is included only for `Pre-Certified` records with valid dates in chronological order; administrative adjustments may have a later action date and omit it. Missing or invalid details are omitted. The post ends with a linked “Data Portal Record.” For example:

```text
New ADU preapproved

2 ADUs proposed for the property.
Type: Conversion.

Preapproved 32 days after submission.

Data Portal Record
```

Application details and the building-permit distinction remain in the card and alt text. Every newly prepared post includes an application-rendered **3200 × 4000** portrait JPEG, detailed alt text, the project address, requested home count, ward, preapproval date, and a link to the single city record. The card headline uses plain language: **New coach house**, **ADU apartment(s)**, or **Coach house + apartments**. The current dataset has no project description or reliable floor designation, so the bot does not guess garden/basement or attic apartments. Unknown/invalid type flags use **Additional home(s)** on the card. All posts distinguish housing preapproval from a building permit.

Cards use bundled Big Shoulders Bold and Roboto, black/white, Chicago flag blue (`#41B6E6`), and star red (`#E4002B`), following the [Chicago typography](https://design.chicago.gov/typography/) and [color guidance](https://design.chicago.gov/basics/). The feed is labeled unofficial. The lower panel shows Google Street View requested by project address, keeping the entire photograph and Google's attribution visible. It is street-facing context, not a rendering of the proposed unit.

Set `GOOGLE_MAPS_API_KEY` or `[media].google_api_key_file` to a protected file containing the key. The CLI does not load `.env` automatically. Street View API access and billing must be enabled. Google's standard API returns up to 640 pixels per side; the card uses a 640 × 360 photo enlarged to its panel, while text renders at native resolution. Missing imagery, credentials, or upload errors stop that announcement instead of sending text alone.

The renderer selects the highest JPEG quality within [Bluesky's 2,000,000-byte / 4,000-pixel limits](https://github.com/bluesky-social/social-app/blob/main/src/lib/constants.ts). It uploads the image before freezing the post's blob reference, alt text and aspect ratio in the durable outbox. Retries reuse that frozen record; existing already-prepared version-1 records retain their original text-only payloads.

`preview --image PATH.jpg` writes the JPEG and sibling `PATH.alt.txt` without posting or authenticating to Bluesky. It requires Google credentials; ordinary text previews and `publish --dry-run` remain offline. New rendering dependencies are native Rust libraries; fonts are embedded in the binary.

## Ward scorecard replies

The scorecard worker is disabled by default. Once enabled, it queues replies to newly sent announcements only. Historical announcements need an explicit `scorecards enqueue APPLICATION_ID --reason TEXT`; queueing alone does not publish. Each reply has its own durable identity, frozen source snapshot, attempt history, and PDS reconciliation. A failed map or reply leaves the successful parent announcement intact.

The first image shows the application location in an oblique neighborhood map. The second outlines its ward and marks the currently preapproved applications in the April 1, 2026 onward cohort. The text reports requested ADUs, application count, rank among all 50 wards, citywide share, and an as-of date. Zero requested units remain zero; an unknown quantity blocks a scorecard rather than being guessed. Pins without usable City coordinates or outside their reported Cook County ward are omitted, with mapped coverage reported. Maps use City coordinates, a Cook County boundary, and OpenMapTiles/OpenStreetMap context. The [map preview](tools/map-preview/README.md) also keeps the dated design sample.

Rendering requires Node 22.12+ and either local Chrome with software WebGL or Cloudflare Browser Run. `[maps].backend` defaults to `local_chrome`; `cloudflare` moves WebGL off the host and caches clean ward basemaps for native marker composition. See [Cloudflare setup, limits, and diagnostic commands](docs/operations.md#cloudflare-map-renderer). Measure combined Rust/Node memory before production cutover. Set `[scorecards].renderer_dir` to the release's `map-renderer` directory on a deployed host, and `[scorecards].chrome_bin` if Chrome is not at `/usr/bin/google-chrome`. Run a source-backed local preview before enabling the separate schedule. See [operations](docs/operations.md#scorecard-activation-and-recovery) and [deployment](docs/deployment.md#scorecard-worker).

Building-permit cards lead with a green check and **ADU BUILDING PERMIT ISSUED**. Their map replies use the same neighborhood and ward renderer and visual design. The ward view shows all mapped, uniquely linked issued-permit sites in that ward, with marker numbers counting permits at each preapproved site and a red ring around the current site. The main publishing worker currently prepares those permit maps and therefore also needs the configured renderer backend and sufficient measured memory. A successful root is preserved when its map reply fails.

## Profile artwork

The [profile avatar](assets/profile/README.md) pairs a red Chicago star with a blue
coach house outline. Its SVG master and 1024 × 1024 PNG upload copy are generated
from the same paths with the existing Rust graphics libraries:

```sh
cargo run --locked --example generate_avatar
```

## Commands

`--config PATH` is accepted with every command. Omit it to use defaults, including `./state` and disabled publishing.

| Command | Purpose |
| --- | --- |
| `ingest` | Fetch and validate a complete source snapshot, then atomically promote it |
| `ingest-permits` | Fetch and validate issued permit candidates, then match them to current preapprovals |
| `run` | Ingest when due, then handle due deliveries if publishing is enabled |
| `publish --dry-run` | Render pending event evidence; no authentication, sends, or receipt changes |
| `publish` | Attempt due deliveries, subject to configuration and safety gates |
| `status --json` | Source freshness, baseline, changes, issues, event and delivery counts |
| `preview --application-id ID [--image PATH.jpg]` | Render current application facts and optionally a Street View card without queueing |
| `preview-permit --application-id ID --permit-number NUMBER [--image PATH.jpg]` | Render permit text and optionally its card plus two map images without posting |
| `permit-matches list` | Inspect confirmed and review-needed permit links |
| `permit-matches confirm ID NUMBER --reason TEXT` | Approve a proposed link for the normal delivery path |
| `permit-matches reject ID NUMBER --reason TEXT` | Reject a proposed link with an append-only review receipt |
| `render-maps --snapshot FILE --output-dir DIR` | Render a frozen public map pair without SQLite or posting |
| `render-ward --snapshot FILE --output PATH.jpg` | Compose current ward markers on a cached background without a browser |
| `warm-maps [--wards 26,27]` | Cache missing ward backgrounds, bounded by Cloudflare quota |
| `scorecards preview ID --output-dir DIR` | Render both source-backed maps, alt text, post text, and frozen evidence locally without posting |
| `scorecards run` | Prepare or reconcile and send one due scorecard reply when enabled |
| `scorecards run-prepared REPLY_ID --input-dir DIR` | Send one queued reply from reviewed preview files, using the production outbox without running Chrome there |
| `scorecards enqueue ID --reason TEXT` | Queue a reviewed historical sent announcement for a reply |
| `scorecards list` | Show reply state, attempts, last error, and sent URI |
| `scorecards inspect REPLY_ID` | Show parent and reply receipts, frozen evidence, payload, and attempt history |
| `scorecards retry REPLY_ID --reason TEXT` | Reconcile a held or failed reply using its existing identity |
| `queue list` | List decisions, including historical suppressions and holds |
| `queue inspect EVENT_KEY` | Inspect initial/current/approved evidence, frozen records, reviews, and receipts |
| `queue approve EVENT_KEY --reason TEXT` | Explicitly approve current qualifying evidence |
| `queue suppress EVENT_KEY --reason TEXT` | Prevent further new sends for that event |
| `queue retry EVENT_KEY --reason TEXT` | Reconcile an attempted delivery using its existing identity and payload |
| `backup DESTINATION` | SQLite-consistent backup with publishing paused in the backup |
| `adapter check` | Verify app-password authentication without posting; reports public DID/PDS only |
| `adapter resume --reason TEXT` | Clear account/database pause after operator checks |

A queue review never sends a post. Holds do not disappear when a source row or mapping changes. For work that has never been attempted, use `approve` to release a hold; use `retry` for attempted work. Retry never changes the frozen record or TID. Already sent deliveries are never re-created.

## Design

```text
Socrata allowlisted pages → SQLite staging → validated atomic promotion
                                           ├─ current applications + versions
                                           ├─ platform-independent events + reviews
                                           └─ per-platform/account delivery outbox
                                                          ↓
                                           deterministic renderer → Bluesky PDS
```

- Blocking HTTP, 100-row keyset pages, a 2 MiB decompressed response cap, before/after count and schema/revision checks. Partial scans never change the baseline or current state.
- Exact status classification, namespaced application IDs, stable first-preapproval event keys, and conservative review of adjustments, backfills, unknown prior states, and invalid/future dates.
- Full observed version history, including A → B → A and absence/reappearance. Polling cannot reconstruct transitions between scans.
- Immutable delivery records with persisted monotonic TIDs; guarded `putRecord` includes explicit `swapRecord: null`. Uncertain results are reconciled on the authoritative PDS before another send.
- Credentials are separate from the database. No names or personal mailing addresses enter the ingestion allowlist. Public project addresses and City-provided approximate coordinates support the announcements and optional map replies; no geocoding service is called by the worker.
- Deterministic templates generate text; no LLM, web server, queue server, or external post-generation service is needed.

`events` knows nothing about Bluesky. `publish::Publisher` separates platform formatting, remote identity reconciliation, and sending from shared queue rules. Adding Threads requires its own adapter and recovery research; it is not implemented. Record identity allocation also belongs to the adapter; other platforms need not use Bluesky TIDs.

See [architecture and policy](docs/architecture.md), [operations](docs/operations.md), and [validation and measured resources](docs/validation.md).

For automatic native releases, persistent-state isolation, Petit integration, and schema
upgrades, see [deployment](docs/deployment.md). Production can require existing state to
prevent an accidentally missing database from establishing a replacement baseline.

## Development

```sh
cargo fmt --check
cargo clippy --all-targets --all-features --locked -- -D warnings
cargo test --locked
cargo build --release --locked
```

Tests use synthetic data and local HTTP servers. They cover state/review policy, real SQLite rollback and process kills, lock exclusion, simulated disk exhaustion, HTTP failure/retry behavior, authentication rotation, UTF-8 facets, and backup integrity. Tests never contact a social account.

Source, migrations, synthetic tests, configuration examples, operating documentation, and documented public design samples belong in Git. State databases, backups, credentials, local configuration, logs, and build products are ignored. No research dumps, pasted handoff files, or machine-specific paths are required by the application.
