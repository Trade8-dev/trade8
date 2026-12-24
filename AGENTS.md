# AGENTS.md - Trade8 Operating Rules

> Binding for all AI agent work opened in the `trade8/` repo. Inherits the
> platform rules from the aggregation root `../AGENTS.md` (the canonical
> file); this file carries the shared digest below plus the trade8-specific
> facts and invariants. Nothing here loosens a platform rule.


## Identity and kind

- Domain unit: **vertical**. GitHub org: `Trade8-dev`.
- Group version: `VERSION` = `1.0.0`.
- Platform facade: `sentin8` git tag `sdk-v1.0.6`. Group facade: `trade8-sdk`,
  current tag `trade8-v1.0.2`.
- Registry: `catalog.json` (group root).

## Repository map

| Repo | Role |
|---|---|
| `trade8-sdk/` | Facade SDK workspace (`trade8::…` namespace) |
| `trade8-bars/` `trade8-feed/` `trade8-pnl/` `trade8-risk/` `trade8-router/` `trade8-desk/` | Service repos (`trade8:{bars,feed,pnl,risk,router,desk}` in `catalog.json`) |
| `trade8-etrader/` | Flutter app (carries `app-listing.json`) |
| `trade8-site/` | Public site |

## Build, run, and enroll

- Group make targets: `build` (`build-sdk` -> `build-services`), `test`,
  `test-openapi`, `clean`, `enroll`, `status`, `start`, `stop`.
- Compile only via make targets; stamped builds; group builds run
  `SQLX_OFFLINE=true`; regenerate caches with a repo's `sqlx-prepare`
  after SQL changes.
- Dependencies: `sentin8` git tag `sdk-v1.0.6`, `trade8` git tag
  `trade8-v1.0.2` - tags only.

## Registration contract

- Registry: `catalog.json` (group root). Per-service roles, scopes, and
  triggers are registered from the services' `--print-registration`
  fragments via `vertical init` + `vertical enroll` - see the group
  `DESIGN.md` for the declaring surfaces.

## Testing

- No e2e suite exists yet. When one lands it must be a `trade8-e2e`
  Playwright repo obeying the digest's UI-only rule.

## Group invariants

1. Market data flows feed -> bars -> consumers; nothing writes back into
   the feed path (one-way edges).
2. PnL and risk computations are pure consumers of trade/bar state - they
   never mutate trading state.
3. The desk surface composes the group via the `trade8` facade imports
   (`trade8::…`), never leaf-crate imports.

## Documentation map

- Group level: `README.md`, `DESIGN.md`, `BUSINESS.md`, `VERSION`,
  `catalog.json`; no CHANGELOG carried.
- Per service/app: `README.md` + `DESIGN.md` + `BUSINESS.md` (+ `PRODUCT.md`,
  `SECURITY.md` where carried), per `documents.md`.
- Design docs may reference planned surfaces (e.g. strategies layout) -
  treat prose about not-yet-existing dirs as target-state wording, not as
  a license to create them ad hoc.

<!-- AGENTS-DIGEST-START -->
## Platform Rules Digest

The binding rule set, restated compactly. This block is the embeddable
source of truth: every domain-unit group (`{group}/AGENTS.md` in each
vertical and extension repo) carries it verbatim - verified by
`scripts/check-agents-md.sh`. The sections below the digest expand these
rules; when the digest and a long section disagree, the long section wins
and the digest is repaired.

- **English only** in all communication and all written artifacts.
- **No em/en-dash** (U+2014/U+2013) in any repo artifact - use a spaced
  plain hyphen. Range and compound hyphens keep plain `-`.
- **No machine-absolute paths** (`/home/...`, `/Users/...`, drive letters)
  in any artifact - repo-relative or runtime-resolved references only;
  dependency pins by git tag, never local path deps or `[patch]` shims.
- **Scratch files only under `/tmp/`** (system temp, never tracked); never
  pipe raw output into the transcript - redirect to a `/tmp/` file, then
  read a small window.
- **Terminal discipline**: no `!` inside double quotes; check every
  command's result before continuing; chain defensively.
- **Design-first**: no implementation without a design-doc update + a
  `backlog.md` story + the service `README.md`/`DESIGN.md`/`BUSINESS.md`
  refresh, in the same change as the code. Comments reference `DESIGN.md`.
- **Documentation follows `documents.md`**: greenfield, reality over plans,
  no migrations/history/dates in docs, rustdoc standard for public items.
- **No service counts and no implementation-language names** in doc/site
  prose ("eleven services", "Rust service", "Built with Rust" badges are
  banned); literal make targets, file names, and code-fence hints are fine.
- **Target state only** - no phases, waves, transitional defaults, or
  partial ships.
- **SDK version discipline**: platform SDK is `1.0.x`; only the patch
  component changes without owner approval; pins propagate by git tag.
- **Event names**: `vertical:service:resource:operation`, colon-separated,
  no dots. Scope names follow the same shape.
- **Zero vertical references in the platform group**; verticals never touch
  the platform database; every cross-service edge rides one of the four
  planes (`acme`/`auth`/`sys`/`bus`), one-way, never on the request path.
- **Restarts/deploys only via the group Makefile wrappers** (Sentin8:Captain
  under the hood); no `pkill`/`kill`/direct CLI when a make target exists.
- **Compile only via make targets** (`make build` at group root, the
  service repo's `make build`); never run `cargo build/check/clippy`
  directly; a warning-emitting build is not acceptable.
- **No migration code** - greenfield; change the `CREATE TABLE` schema and
  structs, re-run init; `sqlx::query!` caches are committed per repo.
- **E2E is UI-only** through the browser + BFF proxy; no direct SQL, no
  direct backend calls, no auth bypass in tests.
- **Tenant isolation is mandatory**: RLS + `FORCE ROW LEVEL SECURITY` on
  every tenant table, `set_tenant_context` awaited on the same connection,
  explicit `env_id` filters, Shield (`sentin8-policy`) decides authorization
  from live-resolved roles, `scope` only pre-filters.
- **Persistence via Sentin8:DB / Sentin8:Storage only**; secrets as
  references; capped connection pools; each service its own schema, its own
  PostgreSQL role - cross-schema reads declared `cross_schema_grants`,
  never blanket.
- **Service data access order**: membus refresh → Bus event → owner HTTP
  API; never another service's tables; events self-contained in payload;
  triggers declared in `vertical-registry.json`, registered at enroll.
- **Domains derive from `SENTIN8_DOMAIN`** - nothing hardcoded; Sentin8:Proxy
  is the single ingress; post-quantum TLS exclusive via `sentin8-tls`.
- **Flutter**: one shared package (`sentin8/sentin8-flutter`); apps never
  call backends directly - always `Bff8ApiClient` through Sentin8:BFF.
- **Group repos**: services/apps are sibling child repos, facade SDKs are
  separate tag-pinned git repos; registration via `catalog.json` +
  `service-registration.json` + the binary's `--print-registration`, applied
  by `sentin8-cli vertical init` / `vertical enroll`.
<!-- AGENTS-DIGEST-END -->
