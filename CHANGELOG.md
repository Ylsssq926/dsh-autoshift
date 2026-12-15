# Changelog

All notable changes to this project are documented here. The format is based on
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project
adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.1.3] - 2026-12-15

### Changed

+- Image-bearing requests consult each catalog model's `inputModalities` and route only to models known to accept `image` input (unknown metadata is not excluded). Auto now advertises text+image input; when no vision-capable model exists the request fails with a clear message before any provider call.

## [0.1.2] - 2026-12-15

### Fixed

+- Client module registration id follows the renamed package (`dsh-autoshift`), so the in-conversation route receipt mounts again after the package rename.

## [0.1.1] - 2026-12-15

### Changed

- DSH `^0.3.0-rc.2` compatibility (engine requirement updated; package name `dsh-autoshift`).
- Subagent route policy is read live from `ctx.subagentModelSelection.allowedRoutes()`, with the legacy session-event path kept as fallback.
- Media-generation models (image/video/audio/embedding) are excluded from default auto-discovery; explicit `routes`/`preferences` and `includeMediaModels: true` opt in.
- Added `modelTiers` config to override name-pattern tier/economics by exact model id.

## [0.1.0] - 2026-11-15

### Added

- **Auto gear** in the DSH model selector: task-aware routing across the models
  you already configured, official or relay, with zero setup.
- **Name-pattern tiering** (economy / standard / flagship) that recognizes
  unfamiliar relay IDs, reasoning markers, and small open-weight models.
- **Six-role task classification** (engineering, creative, writing, research,
  architecture, everyday) shared between conversation routing and native
  subagent delegation.
- **Session pinning**: one route per session, recovered after context compaction
  and desktop restarts; no cross-model context mixing.
- **Route receipt**: a per-turn `Auto · model · tier · role` line rendered in the
  conversation, with fallback markers.
- **Three modes**: `economy`, `balanced` (default), `quality`.
- **Optional configuration**: light preferences, scope control, and full route
  profiles.
- **Eight-language UI labels** (zh, en, ja, ko, fr, es, de, ru) and bilingual
  documentation with rendered usage diagrams.
- Offline test suite and CI on Node 22 and 24.

### Guarantees

- Zero extra model calls: one request forwards to exactly one model; no router
  model, voting, warmup, or default retries.
- Fallback only before visible output and before the session is pinned.
- Stable locked identifiers for replay compatibility.

[0.1.0]: https://github.com/Ylsssq926/dsh-autoshift/releases/tag/v0.1.0
