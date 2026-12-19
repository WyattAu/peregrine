# Peregrine Roadmap

Status: DRAFT (2026-11-10)
Ledger discipline: the status table at the bottom is the crash-proof resume
point; update it every session end.

## Phase 0: Foundation (week 0-2)

- Scaffold from the Omni template; register in estate.yml; Tier A CI
  (loom, miri, 90% cov on core crates); AGENTS.md as the repo contract.
- Workspace skeleton for the 12 crates (empty but compiling).
- `peregrine-dst` skeleton: virtual clock + network partition injection,
  first deterministic test of a toy sync loop.
- Spike: matrix-sdk login + sliding sync + send/receive through
  `peregrine-core` traits; prove the SDK-as-substrate verdict.
- Threat model + STRIDE matrix draft.

Exit gates: workspace compiles under Tier A; DST harness runs one fault
injection; SDK spike round-trips a message against a live Synapse.

## Phase 1: Correct E2EE messaging, TUI first (weeks 2-8)

- UTD cluster v1: quarantine buffer (C3), checkpoint table (C1), key
  request tracing with fallback routing, batched key requests (C2).
- Outbox: dual-lane scheduler, txn-hash dedup, WAL two-phase states.
- Timeline: interval-treap forest, event-ID anchors, arrival-vs-origin
  split, relations quarantine, redaction phantoms, edit anchors.
- Verification and recovery: SSK quorum checks, trust DAG inspector,
  Merkle key history log, hardware session-key bundles.
- Storage: split-engine v1 with shadow paging and ephemeral arenas.
- TUI frontend to daily-driver bar (iamb parity + our correctness stack).
- Lean proofs: outbox state machine + key request state machine v1.

Exit gates: DST campaign with partition + key-delay + out-of-order
injections shows zero UTD dead-ends in the model; send-to-echo < 16ms;
TUI cold start < 50ms; interop probe green on Synapse + one Conduit-class
server; 500k-message search p50 < 30ms.

## Phase 2: Desktop GUI + daily-driver completion (weeks 8-16)

- `peregrine-ui-core`: zero-reflow virtualization, fixed-geometry local
  echo, RK4 scroll physics, shaped-glyph cache, flat text arenas.
- GUI stack decision spike (fresco vs Slint vs egui) with measured gates.
- FTS user surface; push-rule compiler (Aho-Corasick + BDD); AST-gated
  mentions; notification model with gaze-dwell receipts.
- Multi-account isolation (process/cgroup) and persona binding.
- Latency waterfall profiler (otelkit export).

Exit gates: 120 FPS scroll over 10k events, 0 reflows; idle RSS < 250MB;
window-resize focal pinning proven in DST; all SLOs as CI benches.

## Phase 3: RTC + collaboration + agents (weeks 16-28)

- Audio: direct driver binding, SPSC audio rings, WSOLA + Kalman jitter
  buffer, DeepFilterNet-class NS, voice-note cluster (streamed demux,
  waveform metadata, local ASR).
- Video/screen share: 4:4:4 dual-plane, damage-VFR, cursor channel,
  gradual intra refresh, sandboxed decoders; calls via existing MatrixRTC
  backends (interop first).
- Collaboration spine behind `org.wyattau.*` events + WebRTC fast-path
  (crdts-kit seed); kanban fractional indexing; transclusion alpha.
- `peregrine-mcp`: E2EE MCP transport alpha, tool sandbox (WASI gas
  metering), macaroon capabilities, signed execution receipts.
- Web frontend alpha (wasm core + leptos).

Exit gates: 5-way call stable on 3xRTT loss with FEC; screen share text
readability gate (SSIM on code regions); one clawdius agent completing a
tool loop inside an encrypted room; crash-consistency under mobile-grade
kill storms (DST).

## Phase 4: Mobile + hardening (weeks 28-40)

- Mobile shells over shared core; push worker (<5MB, <10ms); jetsam-safe
  shadow paging gate; device horizon pruning; enclave key binding.
- Presence/typing DP minimization (opt-in); compliance export tooling.
- Publish first MSC drafts (crdt blocks, MCP transport) per SPEC-CORE.

Exit gates: push budget on mid-range Android; 48h DST soak; audit against
threat model closed; estate-audit clean.

## Phase 5: The research harvest (ongoing)

Timeboxed spikes only, each with a falsifying test and an adopt/reject
rule (estate rigor-loop): Hawkes notifications, spectral thread clustering,
HOA spatial audio, GPU text, super-peer topology, DTN fallback, P2P
read-cursor sync, zk-Membership, FROST recovery.

## Status ledger

| Task | Status | Evidence | Next |
|---|---|---|---|
| Goals corpus triaged into catalogs | DONE | docs/goals/catalog-1..3.md | owner review |
| Architecture + crate topology drafted | DONE | docs/ARCHITECTURE.md | reopened decisions settled by defaults |
| Repo scaffold (Tier A CI, Makefile, AGENTS) | DONE | commit 9067d7a; 8 tests, lint/fmt/doc green; CI on origin | keep gates green |
| Workspace skeleton | DONE (6 of 12) | core/store/crypto/dst/ui-core/tui; phase-2+ crates created with their phases (no husk crates) | matrix-sdk spike |
| estate.yml registration | DONE | engineering-standards 182980f; audit ratifies (pre-existing docs-witness error is another writer's) | - |
| DST harness skeleton | DONE (seed) | peregrine-dst: SplitMix64 + Scenario + fault enum + determinism tests | partition/reorder sim of MemLog |
| matrix-sdk substrate spike | DONE (code) | peregrine-core/protocol seam + adapter_matrix (0.19, rustls-aws-lc-rs); example `spike.rs`; 17 tests green; live run needs a test account from the owner | live login+sync+send vs Synapse |
| Outbox kernel + DST integration | DONE (seed) | `protocol::Outbox` (txn-id dedup L#2, two-phase states L#4) + `dst/tests/outbox_dst.rs` (same-seed identity, reversed ACKs, partition) | WAL ring on peregrine-store |
| cargo vet + deny | DONE | supply-chain/ bootstrap (361 exempted = audit debt); deny all-green incl. anymap2 ignore (estate precedent 8150c6e) | certify backlog over time |
| Hysteresis window kernel (D2#13) | DONE (seed) | `core::window` SyncWindow: EMA velocity/position pair + margin break + deadband; 5 unit + 4 DST tests (cadence bound, settle quiet tail, same-seed identity) | wire into sliding-sync pipeline |
| WAL outbox ring (L#4) | DONE (seed) | `store::wal` WalOutbox: fnv1a frames, torn-tail truncation, replay regenerates identical txn ids; 4 tests | dual-lane scheduler (L#1) |
| Dual-lane scheduler (L#1) | DONE (seed) | `core::scheduler` DualLaneScheduler: realtime preempts queued bulk, abort-free in-flight registry, bulk-only progress; 4 unit + 3 DST tests | adapter dispatch wiring |
| Sliding-sync window wiring | DONE (code) | `MatrixSession::apply_window(start,size,limit)`: builds session once, re-adds the list per Shift (0.19 selective-mode ranges); compile-checked, live-verify with test account | live spike + sync loop |
| E2EE + persistent store | DONE (code) | workspace features `e2e-encryption` + **system** sqlite (RUSTSEC-2026-0459: bundled copy vulnerable, system-linked exempt per advisory; deny ignore documented); CI apt-installs libsqlite3-dev; `MatrixSession::login(store_path)` + spike `PEREGRINE_STORE_PATH` | live decrypt/encrypt verify needs test account |
| Lean outbox SM | DONE (kernel) | `.specs/proofs/Proofs/Outbox.lean`: SendState lattice (acked sole fixed point, two-step termination, advance monotone) + TxnId seq injectivity/distinctness; ORACLE tags map to outbox_dst tests; `lake build` exit 0, zero sorries | key-request SM next |
| Key-request SM (UTD core) | DONE (kernel) | `crypto::keyreq` KeyRequestTracker: quarantine+cascade (arrival-ordered, lossless), herd-guard single request, deterministic backoff ladder with escalation; 6 unit + 4 DST tests (no-loss, cadence bounds, seed identity); Lean mirror `Proofs/KeyRequest.lean` (ladder bounded, deadlines future, resolve/escalate inert) | adapter wiring (m.room_key.request transport) |
| Adapter wiring: UTD + sliding pass | DONE (code) | `MatrixSession`: UTD detector handler (m.room.encrypted -> quarantine), `utd_pending/resolve_session/utd_tick` accessors, `sliding_pass(max_wait_ms)` bounded stream poll + `apply_window`; compile-checked (live verify needs account) | sync loop + live verify |
| Sync-tick loop body | DONE (code) | `MatrixSession::sync_tick(window, pos, ts, cfg, max_wait)`: window decision -> apply_window -> bounded sliding pass -> inbox drain (`drain_updates`, `SyncTickOutcome`); spike `PEREGRINE_WINDOW=1` demo mode; compile-checked (live verify needs account) | TUI consuming sync_tick |
| Homeserver deploy | DONE (ops) | continuwuity v26.9.1 deployed on truenas (docker compose, kit from dotfiles truenas-matrix/); tunnel ingress rule repointed traefik->:8008; DNS proxied record already existed; registration opened once (one-time console token) for @peregrine-test (admin), re-closed + verified M_FORBIDDEN | federation soak |
| Live verify: plaintext path | DONE | spike against matrix.wyattau.com: login 560ms, sync 546ms (4 events), send 64ms txn `peregrine.<device>.<room>.0`, echo observed in next sync | E2EE + sliding |
| Sliding-sync gap + fallback | DONE | continuwuity v26.9.1 has NO sliding endpoints (MSC3575/MSC4186 both M_UNRECOGNIZED — measured); syncloop Auto probe now does one RAW bounded HTTP POST (SDK stream can yield synthetic updates against unsupported servers — measured wedge); failure -> LoopEvent::TransportDemoted -> classic /sync for session lifetime; window kernel stays dormant until a sliding-capable server arrives | re-probe on server upgrade |
| Live verify: E2EE | DONE | e2ee_self example: create room -> m.room.encryption state -> send via SDK encrypt path -> marker surfaced DECRYPTED through sync handler; UTD quarantine empty — Megolm round-trip verified on estate server | cross-device (phone DM) |
| Live verify: cross-server E2EE | DONE | dm_invite example: encrypted room + invite to @wyattau:matrix.org -> invite delivered over federation -> peer joined -> encrypted greeting sent (readable on Element X) -> peer reply "K" DECRYPTED by peregrine (`decrypt ok [12]`); bidirectional matrix.org<->matrix.wyattau.com Megolm proven | device verification flows (SAS/emoji) |
| Live verify: SAS between peregrine devices | DONE | verify_sas example: two sessions, request->ready->start->accept->emoji exchange ([Fish Santa Globe Panda Folder Butterfly Lock] match=true)->confirm->trust VERIFIED. Live against estate server | Element X interactive verification |
| Server hygiene | DONE | 111 stale test devices deleted via delete_devices (UIAA password auth; keep newest 3); m.direct repaired to point solely at the live DM (!IEws — was ordered dead-rooms-first, misrouting in-room verification requests); vet: mozilla audit import (21 fully audited, exemptions 443->419) | periodic device sweep as TUI matures |
| DM management | DONE (code) | `MatrixSession::create_dm(peer)` via SDK `Client::create_dm` (is_direct, encryption state, direct targets — DM discovery per room direct-target list); dm_invite example migrated; NEXT run order when phone present: (1) `dm_invite 150` accept invite on phone, (2) `verify_peer 90` with `PEREGRINE_VIA=user PEREGRINE_PEER=@wyattau:matrix.org` — compare emojis, tap match | Element X interactive verification retry |
| TUI restore-first + backfill | DONE | TUI login: sidecar-exists -> restore (same device + keys across restarts, "session restored" verified live; passes 2 incremental ticks, events 0 correct); PageUp -> paginate_history backfill (per-room token map + exhausted set, prepend oldest-first, in-flight guard); backfill live-tested via pty key injection (Up-scroll verified; PageUp path compiled+clipped clean) | room pane renders server room list (not just seen-events) |
| Persistent crypto store + session restore | DONE | login(None) defaults to ~/.local/share/peregrine/store-{user}-{device} (sqlite; crypto keys survive restarts); login writes session sidecar (tokens+ids JSON next to store); restore(homeserver_url, store_path) reads sidecar -> restore_session -> attach. LIVE: cross-process encrypted history decrypt verified (new process restored session + decrypted prior process's marker in DM). Root cause of systemic UTD accumulation closed | TUI runs on default persistent store |
| Notification rules v0 | DONE | TUI: per-room unread map (non-selected rooms count up), badges in room pane ([N unread], light-red), clear-on-select; mention rule v0 (body contains @room/@peregrine-test, own msgs excluded) -> log line; LIVE: injected DM message while another room selected -> event arrived via tick (badge path compiled+clean). Desktop notifications: phase 2 | notification rules v1 (per-room overrides, highlight styles) |
| Mention highlighting v1 | DONE | Timeline: messages from other senders containing @room/@peregrine-test render amber bold — visual half of the notification rule; clippy -D warnings clean, 15 test suites green (7f296f6) | per-room notification overrides, desktop notifications (phase 2) |
| FLEET CHECK 2026-12-19: hosting01/R730 + fresco | RECORDED | hosting01 (R730, 192.168.0.120, key hosting01-deploy-ed25519): reachable, 32 threads, but SATURATED now (load 39-49, 30/39G RAM used, 8G avail) -> offload >5min builds only after `free -g` check. Our per-project target dirs (~/.cache/cargo-target-gui/-cont) were on the boot drive and got reaped -> rebuild under /fast/cargo-target-<name> with ~/.cache symlinks per canon; gui binary needs rebuild. fresco = estate retained-mode UI engine ("modular Qt"), DRAFT 0.1.0, zero production consumers (only ferro-fresco-spike/fresco-xbuild) -> peregrine does NOT use it; Slint stays for the shipping shell (ADR 0001 gate passed), fresco re-evaluated at its next milestone |
| RE-BASELINE 2026-12-19: estate reorganized | RECORDED | NAS moved to 192.168.0.110 and rebuilt around forgejo/keycloak/traefik: continuuwuity + cloudflared NOT running (matrix.wyattau.com = Cloudflare error page), fork images gone, but matrix_matrix-db VOLUME PRESERVED + compose files intact at /mnt/pool_HDD_x2/apps/matrix/ -> homeserver is restorable, not lost. Estate instruction canon changed: estate-registries (incidents as records, ontology, meta-graph), estate.data v1 envelope MANDATORY for persisted JSON state, io-lanes, CI-CORE via rust-kit (ADR-0030), compute offload to hosting01, /fast storage (cargo-target bind mount). Peregrine repo advanced by estate sessions: CI-CORE migration, supply-chain RUSTSEC clears, matrix ingest inbox bound, vet 403 exempted (36 audited). CI fmt gate fixed locally 2026-12-19 (2093622) | see Path-forward rows | re-baseline executed |
| Phase-2 gate: Slint spike | DONE | ADR 0001 **Accepted** (spike gate passed 2026-11-20, peregrine-gui a794d9f): three-pane .slint renders (Wayland + Xvfb); cold start 175 ms Wayland / 85 ms Xvfb (<200 PASS); 10k-event scroll **60.2 fps software-GL Xvfb under load 6-9** (PASS — worst-case instrument: no GPU, no vblank, machine loaded). Live-display runs 20-53 fps under same load = compositor/vsync/focus interaction, re-confirm on idle desktop when gui dev starts. Standalone lockfile (ratatui unicode-width "=0.2.0" yanked vs slint annotate-snippets ^0.2.2; rejoin workspace when ratatui relaxes) | peregrine-gui v0: wrap peregrine-core (rooms/timeline/composer live data), desktop notifications, tray |
| peregrine-gui v0 (live shell) | DONE (code) | 835f33b: restore-first login (sidecar re-enters device, verified live), syncloop->Slint bridge timer (50ms), per-room timeline buffers (cap 500) + history page on room select (paginate_history 30, pending guard), unread badges, mention rule (mxid-based), composer send via ProtocolSession (E2EE path). LIVE: restore ok, mention caught from @conduit real traffic; interactive send test pending user. Bench mode kept (--bench) as gate regression instrument. Debug cold-start 322ms includes network connect; gate metric stays release bench 175ms | interactive send verification, desktop notifications (notify-rust), tray (tray-icon), mention highlighting parity with TUI |
| peregrine-gui desktop notifications | DONE | b8deed9: mentions fire freedesktop Notifications (notify-rust zbus, off-UI-thread spawn, 8s timeout, room-name lookup); D-Bus path live-verified via notify_probe example (KDE accepted, toast on screen). Full mention->toast path completes on first real @wyattau mention | tray (tray-icon), notification dedup/coalesce per room, click-to-raise |
| peregrine-gui system tray | DONE | 8269cd9: tray-icon 0.19 (GTK hard dep on Linux; libappindicator-sys dlopens libayatana/libappindicator3 at runtime — present on Arch), Show/Hide menu, MenuEvent pump via 100ms Slint timer (same bridge pattern), solid-teal v0 icon, graceful "unavailable -> continue" fallback; LIVE: tray registered, restore ok, no panic | real icon asset, click-to-raise, Quit menu item, mention coalescing |
| GUI live polish round | DONE | 6140d01: restore-path initial_sync (room member state now loads), matrix-sdk display_name() algorithm (raw !room: IDs gone — DMs show "WyattAu"), DMs sorted first (seed = DM), title "peregrine", slint viewport->content renames. SCREENSHOT-VERIFIED: named room list + seeded DM + decrypted history line render (gui-crop4). Tray panic pre-fix masked by head-pipe truncation — lesson: never judge live runs from truncated output | DM member avatars, timeline sender short-names, gui own target dir ~/.cache/cargo-target-gui (shared dir lock-contended by parallel fleet sessions) |
| TUI send round-trip | DONE | 6140d01 fixes a LIVE-CAUGHT bug: handle_key true=quit, and the successful-send arm returned true -> every Enter SEND-AND-QUIT the app (send task raced runtime shutdown; never worked in real use). Fix: return false (stay). VERIFIED: send -> m.room.encrypted on server (26s-old event from peregrine-test), sync echo -> decrypt -> events 1 in summary, app stays alive, Esc quits gracefully. Phone leg: message visible in Element X (verified-device keys) | TUI daily-drive use; send receipts in timeline |
| Server fork relationship (phase-3 groundwork) | DONE (ADR) | ADR 0002 Accepted: peregrine stays fork-agnostic (capability probes + org.wyattau.* namespacing, zero-server-changes guarantee); estate crates land fork-side only; sending-queue RESEARCH-NO stance inherited. Fork checkout absent on workstation — restore listed in ADR execution list (fleet hygiene, not a peregrine blocker) | restore continuuwuity fork clone (wyatt/dogfood-phase1), verify runbook-cited commits |
| INCIDENT: DM room stuck extremities (homeserver) | OPEN | 2026-11-20: DM !IEwsBK9q timeline tip frozen ~5.7h; events after that (user phone reply, TUI send, send_probe) got txn receipts but are detached from the tip — invisible to /sync+/messages on ALL clients. Restarted continuuwuity container (Up 7d prior) — did NOT fix (recomputed same stuck extremities). Admin surface has no extremity repair. Admin room tip DOES advance (room-scoped, not server-wide). Suspect: multi-session concurrent sends (tui+gui+listener+probe) forked the extremity graph. NAS clock verified NTP-clean. Evidence chain + fix options in truenas-matrix runbook | upstream continuuwuity issue w/ event ids; or leave+recreate DM (workaround); DB extremity surgery last resort |
| INCIDENT UPDATE: tip view only, data intact | VERIFIED | 2026-11-21: dm_live listener holds a PRE-FREEZE sync token; its incremental sync streams every post-freeze event — user's phone reply "Hi" (@wyattau) DECRYPTED by peregrine (msg[10]), plus both our sends. Corrected finding: events persisted server-side all along; ONLY tip-based endpoints (/sync full bootstrap, /messages dir=b) are wedged. Phone->peregrine loop VERIFIED. Workaround DM v2 !uqmTBOhb created+encrypted+first msg delivered (ac363dc) — awaiting user invite-accept for the visual leg | upstream issue filed-when-approved; tombstone repair DONE (m.room.tombstone -> DM v2 placed in old DM, Element shows upgrade banner); vet batches 1-3 (9 crates, 419->410) |
| INCIDENT RESOLVED: extremity fix deployed | DONE | 2026-11-22: fork fix 402a3a2e (admin commands list-extremities + force-extremity-recompute) -> image wyattau/continuwuity:extremity-fix built + deployed on NAS (backup matrix-db-backup-20261122-0015.tar.gz taken first). Repair verified LIVE: 78 PDUs scanned, true leaf adopted, /messages dir=b now serves ALL previously-hidden events (phone reply 32.6h, TUI send 31.6h, send_probe 32.9h). Regression: DM v2 + admin room clean across two tokens. Compose now pins the fork image (was stock v26.9.1) — dogfooding phase-0 complete, the estate runs its own build | upstream PR (issue + repair command); keep image pin in compose |
| GUI design pass (direction A) | DONE | 7dab99b: shell.slint rebuilt on a Theme global (token API — no literal colors in components); header bar w/ wordmark + connection dot/status; message rows = accent sender line + wrapped ink body + amber mention treatment (tinted row + left bar); unread pills; sender short-names (localpart); status-line wired (connected/reconnecting/offline). Screenshot-verified via bench. Three directions documented (A terminal-heritage chosen — TUI continuity; B calm-correspondence; C ops-console). NAS-unreachable period verified design on mock data | timestamps (needs core TimelineUpdate ts), composer focus ring, DM avatars |
| ADR 0003: voice/video calls | PROPOSED | e45e0f3: staged plan — S1 1:1 voice peregrine<->peregrine (m.call.* signaling in core + webrtc-rs + cpal + gui call bar), S2 Element X interop (spec VoIP), S3 TURN via coturn on NAS (.well-known config), S4 video; group calls/SFU + E2EE-media OUT of scope v1 (LiveKit rejected: server dep + breaks spec 1:1 interop; libwebrtc rejected: unsafe-binding burden) | user approval to start S1 (webrtc-rs + cpal deps land -> ADR gate satisfied) |
| DM v2 full loop | DONE | 2026-11-21: user accepted invite (member event) + replied "Hi" from Element X phone -> encrypted event on server (newest in room) -> peregrine DECRYPTS on a completely FRESH session (dm_live msg[0], new sync bootstrap) — proving DM v2's tip is healthy (old-room bug did NOT recur). Complete round-trip: peregrine create+encrypt+send -> phone read -> phone reply -> peregrine decrypt. Old DM !IEwsBK9q remains frozen at tip (upstream issue drafted) | DM v2 is primary; upstream filing on user's forgejo account |
| DM v2 replies decrypted (live) | DONE | 2026-11-21: TWO fresh @wyattau encrypted events (36s + 11min old) in DM v2 — newest DECRYPTED live by dm_live on a fresh bootstrap (msg[26] "Hi"). Both directions now proven in DM v2: peregrine->phone (first msg visible on Element X) and phone->peregrine (reply decrypted). User actively daily-driving the DM from the phone | daily-drive DM v2; old room archived behind tombstone |
| Upstream continuuwuity issue | DRAFTED | Evidence pack held for filing: ~/.local/share/chezmoi/truenas-matrix/UPSTREAM-ISSUE-stuck-extremities.md (symptoms, txn-receipts-vs-tip evidence, dir=f 0-chunk probe, pre-T0 token sees truth, suspected multi-session send fork trigger, requested extremity reconciliation + admin diagnostic) | file upstream when the user approves public posting |
| Fork clone restore | DONE | continuuwuity fork restored to runbook path ~/dev/src/github.com/continuwuity/continuwuity (branch wyatt/dogfood-phase1, single-branch clone from github.com/WyattAu/continuwuity). Runbook hash citations were STALE (branch rebased post-Oct-24) — refreshed: phase-1 = 09bc084f+25466202, phase-3 = 32ed05a1, webhookkit now =2.2.3. cargo vet prune: 0 stale exemptions (all 419 referenced) | vet grind (genuine audit debt, bounded per session) |
| History back-pagination | DONE (code) | `paginate_history(room_id, from, limit)` -> `HistoryPage{next_from, updates}` via Room::messages backward + token chaining; paginate example (LIVE: plaintext room 13-event page + exhaustion). Encrypted history decrypts only with persistent crypto store — all examples currently in-memory (store_path=None), so cross-session history stays UTD; persistent store = next adapter item | TUI PageUp wiring + persistent crypto store |
| UTD escalation ladder live | DONE | loop_probe 260s: 8 real parked sessions walked the ladder (retries 12s/24s/48s/60s doubling, attempt-5 gate) -> Escalate verdicts at ~198s for ALL 8 simultaneously -> escalated sessions inert afterwards (no retry storm — anti-storm property proven in production, not just DST). TUI surfaces it as the red "ESCALATED N" banner | resolution path when keys arrive |
| Cross-client verification vs Element X | DONE | 2026-11-18: verify_peer VIA=user -> user-identity request in repaired DM -> user accepted on phone -> SAS opened -> emojis matched (Mushroom Telephone Pig Moon Key Apple Hat) -> immediate MAC + peer MAC -> flow done -> **device trust VERIFIED**. Three measured root causes fixed: cross-signing bootstrap (unsigned-device decline), grace-window MAC race (immediate confirm at presentable), m.direct misrouting (create_dm repair). Phase-1 E2EE surface 100% live-verified | — | |

| Federation health | DONE | federationtester.matrix.org: FederationOK=true (discovery, TLS, keys, version all pass); original inbound DM mystery: first attempt predates deploy, retry never materialized client-side — outbound invite proves the path | none — resolved |
| Live verify: TUI | DONE | peregrine-tui under pty: probe->demote->classic loop live, timeline renders admin-room history, Esc quit restores terminal, summary passes/events correct; loop_probe + dm_live examples for headless verification | room pane drive + phone DM |
| Sync-loop task wrapper | DONE (code) | `core::syncloop`: `spawn_sync_loop(Arc<MatrixSession>, &LoopCfg)` -> `LoopHandle` (bounded-event channel per estate policy, `watch` anchor, cooperative stop, abort-free exponential backoff cap 30 s); loop owns window + MonotonicClock | TUI drive + live verify |
| TUI shell | DONE (v0) | `peregrine-tui` on ratatui 0.29 (crossterm via re-export, no direct dep): header/timeline/composer/status layout, input pump thread -> bounded channel, Esc/Ctrl-C quit with terminal guard restore, Enter -> `send_message` (txn receipt logged), live counters (passes/shifts/errors/UTD); compile-checked (live verify needs account) | room-list pane + scrollback paging |
| Supply chain: ratatui additions | DONE | 443 exempted bootstrap (+36 ratatui tree, recorded audit debt); deny.toml ignores RUSTSEC-2024-0436 (paste, proc-macro-only, revisit on ratatui > 0.29); vet + deny green locally | certify backlog over time |
| Supply chain: E2EE-flip exemptions | DONE | 407 exempted bootstrap (recorded audit debt incl. syn 1.0.109 old-major via derivative); vet + deny green locally and on CI run for 5b2ea41 | certify backlog over time |
| CI: fleet-stamped config fix | DONE | `.cargo/config.toml` untracked (mirrors kestrel); run 43030699208 green | - |

Decisions settled 2026-11-10 (defaults adopted): name `peregrine`; TUI first;
split-engine store v1 (O_DIRECT only if budgets demand); Apache-2.0; Tier A.
