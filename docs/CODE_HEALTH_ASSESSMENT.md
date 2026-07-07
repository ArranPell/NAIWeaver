# Code Health Assessment & Refactoring Proposal

**Date:** 2026-07-06
**Status:** Draft — for maintainer discussion, not yet actioned
**Scope:** Architecture review of `lib/` at v0.9.1+18 (~247 source files, ~94k lines)

This document records the findings of an architecture review and proposes a
sequence of internal-quality improvements. Nothing here changes user-facing
behavior. Each proposal includes its risks, because most of the value of this
document is in *not* breaking a working app.

---

## 1. Architectural Summary (as found)

NAIWeaver is a cross-platform Flutter app (Windows / Android / iOS / macOS /
Linux / web) serving as a frontend for NovelAI image generation.

- **State management:** Provider + `ChangeNotifier` throughout (this is the
  project standard per CONTRIBUTING.md). All notifiers are wired in a
  `MultiProvider` in `lib/main.dart`. Most are standalone; the central hub is
  `GenerationNotifier`, injected via `ChangeNotifierProxyProvider6` with six
  notifier dependencies.
- **Layout:** feature-first — `features/{name}/models|providers|services|widgets`
  with shared infrastructure in `core/` (NovelAI API client via Dio, ONNX
  Runtime ML pipeline, semantic theming via `VisionTokens`, l10n en/ja/zh,
  FFI FluidSynth jukebox).
- **Data flow (t2i):** prompt → wildcard expansion → style injection → payload
  assembly across notifiers → NovelAI V4.5 API → PNG saved with settings
  embedded as text chunks (round-trippable via drag-and-drop import).
- **Concurrency:** heavy work (PNG metadata, reference image resizing)
  correctly runs in isolates via `compute()`.
- **Documentation:** `ARCHITECTURE.md` is detailed and, spot-checked, accurate
  against the code. It is a genuine asset and should be updated alongside any
  structural change.

## 2. Findings

Ordered by impact. File references are to v0.9.1+18.

### F1. `GenerationNotifier` is a god object with UI coupling
`lib/features/generation/providers/generation_notifier.dart` (~1,660 lines)
owns generation settings, img2img, cascade generation, presets, tag
suggestions, and file export/share. It also imports UI-layer concerns:
`package:flutter/material.dart`, snackbar helpers, `file_picker`,
`share_plus`, and owns a `TextEditingController` (line ~293).

**Consequences:** the class cannot be unit-tested without a widget harness
(and currently has no tests); every new feature that touches generation grows
it further; it sits at Provider's practical arity ceiling
(`ChangeNotifierProxyProvider6`), so adding a seventh dependency forces an
awkward workaround.

Note: prior extractions (`preset_service.dart`, `character_manager.dart`,
`session_snapshot_service.dart`, `metadata_import_service.dart`) show the
project already has a working pattern for carving logic out of this class.

### F2. Coarse-grained rebuilds
One large notifier plus `context.watch<T>()` means any field change
re-notifies every listener. Combined with very large widget files
(`app_settings.dart` ~1,960 lines, `gallery_screen.dart` ~1,780 lines,
`main.dart` ~1,300 lines), a single keystroke can rebuild far more UI than
necessary. `Selector` / narrower `watch` targets are underused.

### F3. Thin test coverage on the core pipeline
29 test files against 247 source files. The existing tests are well-placed
(SSE parsing, pack export, prompt sanitization — the pure seams), but the
generation pipeline itself and `GenerationNotifier` are untested. Any
refactoring of F1/F2 without tests first is flying blind.

### F4. Stock analyzer configuration
`analysis_options.yaml` is the default `flutter_lints` include with no
strict language modes (`strict-casts`, `strict-raw-types`,
`strict-inference`) and no additional lint rules. Implicit `dynamic` can
leak through signatures unnoticed.

### F5. Temporal coupling in Photoshoot generation
Photoshoot snapshots the main editor's shared `TextEditingController`s,
overwrites them, runs `GenerationNotifier.generate()`, then restores the
snapshot. An exception or concurrent user action mid-flow can leave the
user's editor state corrupted. It works today, but it is a trap for future
contributors and a symptom of F1 (business logic reaching into UI
controllers).

## 3. Proposed Sequence

Each step is independently valuable and independently shippable. Stop after
any step and the codebase is still better off.

1. **Analyzer ratchet** — enable strict language modes and a modest set of
   additional lints; fix the fallout in mechanical, per-lint commits.
2. **Characterization tests** — lock in current behavior at the pure seams
   before refactoring: payload assembly, wildcard expansion + style
   injection, img2img request building, PNG metadata round-trip.
3. **Decompose `GenerationNotifier` / evict UI from providers** — continue
   the existing extraction pattern (small focused services), move
   presentation (snackbars, pickers, share sheets, controllers) into the
   widget layer, and narrow rebuild scope with `Selector`. Done in many
   small PRs, not one big one.

## 4. Risks

### General / process risks (apply to everything below)

- **Maintainer buy-in is a prerequisite, not a formality.** These are
  structural changes proposed by a new contributor. A large unsolicited
  refactor PR is likely to be rejected regardless of quality — it's hard to
  review and risky to merge. **Mitigation:** open a GitHub issue linking this
  document first; agree on scope; keep every PR small and single-purpose.
- **CONTRIBUTING.md constraints:** Provider + ChangeNotifier is the mandated
  pattern (so no Riverpod/flutter_hooks/bloc proposals), and PRs must pass
  `flutter analyze` with *no new issues* — which interacts directly with the
  analyzer ratchet below.
- **Limited CI safety net.** With thin test coverage, "flutter analyze passes"
  is the main automated gate. Manual testing docs exist
  (`docs/*_MANUAL_TEST.md`) — changed areas should be manually re-tested per
  those checklists.
- **Six platforms, one contributor machine.** Behavior differs across
  Windows/Android/iOS/macOS/Linux/web (file pickers, SAF, isolates on web,
  FFI availability). A change verified on Windows only is not verified.

### R1. Analyzer ratchet (Step 1)

- **Volume shock:** enabling `strict-casts`/`strict-raw-types` on ~94k lines
  may surface hundreds of diagnostics at once. If they can't all be fixed in
  one pass, the repo temporarily violates the "no new issues" rule.
  *Mitigation:* measure the count first (`flutter analyze` after the config
  change, before committing); enable modes one at a time; if fallout is
  large, propose per-directory `analyzer: exclude` carve-outs that shrink
  over time, and get maintainer sign-off on the approach before any PR.
- **Behavioral change disguised as type fixing:** replacing an implicit
  `dynamic` with a concrete type can change runtime behavior (e.g. JSON
  `num` vs `int` vs `double`, map value types from decoded JSON). Every fix
  in serialization code (`presets.dart`, `styles.dart`, pack import/export,
  PNG metadata) deserves extra scrutiny — these read files written by *older
  app versions*, so a stricter parse can break loading existing user data.
- **Generated code:** `lib/l10n/app_localizations*.dart` is generated; it
  must be excluded from new lint expectations, not hand-edited.

### R2. Characterization tests (Step 2)

- **Lowest-risk step by design** — tests only observe. The main risk is
  *enshrining bugs*: characterization tests assert current behavior,
  including current mistakes. When a test later fails, the question must be
  "did I break it or was it always wrong?", answered with the maintainer.
- **Hidden dependencies force refactors:** some seams (e.g. payload assembly)
  may currently require a `BuildContext` or live notifier to invoke. Resist
  restructuring code just to test it in this step — if a seam isn't testable
  without changes, note it and defer to Step 3.
- **File-system-touching tests** (presets, packs, PNG chunks) must use temp
  directories, never the developer's real `output/`/`presets.json` — several
  existing tests show the safe pattern.

### R3. Decomposing `GenerationNotifier` (Step 3)

- **Highest-risk step.** This class is the app's heart; regressions here
  break the core workflow for every user. It must land as a series of small
  PRs (one extraction each), each behavior-preserving, each manually tested
  against `docs/*_MANUAL_TEST.md`.
- **Listener-ordering and notification-timing changes:** splitting one
  notifier into several changes *when* and *how often* `notifyListeners()`
  fires. Widgets that implicitly relied on "everything updates together"
  (e.g. image viewer + settings panel + shelves) can desynchronize. Test
  interactively, not just with unit tests.
- **`ChangeNotifierProxyProvider` update semantics are subtle:** the `update`
  callback re-runs whenever any dependency notifies; state held in the
  proxied notifier must survive those calls. Rewiring the provider graph in
  `main.dart` can silently reset state if `update` recreates rather than
  mutates. Change the graph one edge at a time.
- **The Photoshoot snapshot hack (F5) depends on current structure:** it
  reaches into shared controllers that Step 3 wants to move. Fixing F5
  properly (pass an explicit prompt-override into `generate()` instead of
  mutating controllers) should be its own PR, coordinated with — not buried
  inside — the decomposition.
- **Rebuild-scope narrowing (`Selector`) can under-rebuild:** the inverse
  failure of F2. A too-narrow selector means the UI stops reflecting a state
  change. Prefer several small, obviously-correct selectors over clever ones.

## 5. What this document is not

- Not a critique of the project — for a fast-moving solo/community app, the
  feature-first structure, isolate usage, accurate ARCHITECTURE.md, and
  well-chosen existing tests are above average.
- Not a proposal to change the state-management approach, add dependencies,
  or restructure features. Everything above stays within existing project
  patterns.
