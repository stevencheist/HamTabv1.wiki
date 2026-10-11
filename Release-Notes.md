# Release Notes

Changelog for HamTab, organized by version. Each release on the `lanmode` branch gets a [GitHub Release](https://github.com/stevencheist/HamTabv1/releases) tag for the auto-update system.

---
## v0.74.1 (2026-10-10)

Covers everything since v0.70.0. Self-hosted installs on v0.64–v0.73 will see this as their update.

### New
- **Daylight theme + Auto** — High-contrast light theme for outdoor and bright-sun use. The new **Auto** setting (now the default) follows your computer's light/dark mode and switches live, e.g. at sunrise. Pick any theme in Config → Appearance; an explicit choice always sticks. The map switches to a light basemap in Daylight.
- **Frequency and sub-band filters** — Min/max MHz range filter, plus CW / Data / SSB sub-band chips when a single band is selected (ITU Region 2 band plans).
- **Map watermark fix** — Paste your own free CARTO API key in Config → Services → Map Tiles to remove the "API KEY REQUIRED" stamp. The key stays in your browser.
- **In-app dialogs** — Confirmations and prompts now appear inside HamTab instead of browser pop-ups.

### Fixed — upstream data sources
Several data providers changed or retired their feeds; HamTab now follows them.
- **DX Cluster (DXC) tab** — Fixed "Invalid Date", and the DX station and spotter were swapped (map pins were at the spotter's location). LoTW/eQSL markers now show.
- **VOACAP / band predictions** — Were stuck at SSN 50 because NOAA's old sunspot forecast stopped updating in 2022. Now uses the current NOAA forecast (much more realistic upper-band predictions).
- **Space Wx** — Kp, solar wind and Bz graphs were empty after NOAA format changes; solar wind and Bz now show the last 24 hours. SFI graph draws its line again; X-ray uses the standard 0.1–0.8 nm channel (was reading ~2× low).
- **Contests** — Widget was always empty; now uses the WA7BNM calendar's official RSS feed with dates for every contest.
- **Spot times** — POTA and WSPR times are now treated as UTC, fixing the Time column and age filter being off by your time-zone offset.
- **Weather radar** — No more "Zoom Level Not Supported" tiles when zoomed in.
- **Solar / DXpeditions / Moon** — Sun animation no longer repeats frames; DXpeditions spanning New Year get dates; moon image no longer hardcoded to 2026.
- **Satellites** — An invalid N2YO API key now shows an error instead of an empty list.
- **Feedback** — Self-hosted installs can send feedback again (relay to hamtab.net is on by default; set `FEEDBACK_RELAY_ENABLED=0` to disable).

### Changed
- **SOTA spots temporarily removed** — SOTA retired the API HamTab used, and its replacement requires developer registration and approval. The SOTA tab is hidden until that's done; SOTA summit references still work everywhere else.

---
## v0.70.0 — Band Opportunity Score + DX Cluster TCP/RBN Live Feeds
**2026-03-16**

Two new features, both feature-flagged to `dev:KG5DPV` for initial development and testing.

### Band Opportunity Score Widget (v0.69.0)
- **New widget** — Answers "what band should I be on right now?" with a 0–100 composite score per band
- **Three-component scoring** — Propagation reliability (50% weight), PSK/WSPR activity density (30%), and space weather bonus/penalty (20%)
- **Top 3 badges** — Gold #1, #2, #3 indicators on the best bands
- **Auto-updates** — Refreshes when solar data or live spots change
- **Compact bar chart** — Sorted by score with color-coded fill bars and hover tooltips showing component breakdown

### DX Cluster Live TCP + RBN (v0.70.0)
- **Real-time DXC** — Lazy TCP telnet connection to `dxc.ai8w.net:7300` (configurable via `DXC_TCP_HOST`/`DXC_TCP_PORT` env vars). Spots stream via Server-Sent Events to all connected clients. 500-spot ring buffer with 1-hour TTL.
- **Reverse Beacon Network** — Same architecture for RBN (`telnet.reversebeacon.net:7000`). New "RBN" source tab with skimmer, dB, and WPM columns.
- **SSE protocol** — `init` (current ring), `message` (new spot), `heartbeat` (30s keep-alive), `status` (TCP state changes)
- **Smart connection lifecycle** — TCP connects when first SSE client subscribes, reconnects with 30s backoff on disconnect, idles and disconnects after 5 minutes with no clients
- **Hostedmode fallback** — TCP endpoints skipped when `HOSTED_MODE=1`; client falls back to existing HTTP polling
- **DXC HTTP polling skip** — Client skips `/api/spots/dxc` HTTP polling when SSE stream is active

### Files changed
- New: `src/band-score.js`
- Modified: `server.js`, `src/constants.js`, `src/feature-flags.js`, `src/state.js`, `src/main.js`, `src/solar.js`, `src/live-spots.js`, `src/refresh.js`, `src/source.js`, `public/index.html`, `public/style.css`

---
## v0.68.9 — Heatmap Memory Optimization (CODEX-016 Complete)
**2026-03-16**

- **REL heatmap** — Switched from `toDataURL()` to `toBlob()` + `URL.createObjectURL()`. Eliminates ~1.2MB base64 string allocation per render.
- **WSPR heatmap** — Same conversion. Together with REL, eliminates ~2.4MB of base64 strings per double-heatmap render cycle.
- **Object URL cleanup** — Old blob URLs are revoked in `clearHeatmap()` and `clearWsprHeatmap()` to prevent memory leaks.

Completes all 5 items in CODEX-016 (efficiency review). Matches the pattern already used by the DRAP overlay since v0.65.0.

---
## v0.68.7–v0.68.8 — POTA Hunter: Confirm QSO, Spot Reporter, Compact DX Detail
**2026-03-10**

- **Confirm QSO button** — Marks a callsign as worked in the DX Detail widget (24-hour TTL, persisted in localStorage). Works counter visible in widget header.
- **Spot reporter** — "Spot" button opens a form to report a park activation to the POTA network.
- **Compact DX Detail layout** — Redesigned for density; POTA Hunter buttons more visually prominent.
- **Feature-flagged** — POTA Hunter gated to `dev:KG5DPV` tier during development.

---
## v0.68.5–v0.68.6 — PSKReporter Rate Stability and Documentation
**2026-03-08**

- **Split rate budgets** — Spot and heard endpoints now have independent token buckets, preventing one from starving the other.
- **Circuit breaker** — After 5 consecutive failures, stops requests for a 30-second cooldown and serves stale cached data.
- **Jitter/stagger** — Randomized request timing prevents thundering herd on reconnect.
- **Popup/modal user guide** — Complete documentation of all popups and modals added to the user guide.

---
## v0.68.3–v0.68.4 — Feature Flag System
**2026-03-08**

- **Three-tier visibility** — New feature flag system with `dev` (single developer), `test` (both devs), and `release` (everyone) tiers.
- **`isFeatureVisible()` API** — UI elements can gate themselves behind a visibility tier. Internal developer tool — not user-facing.
- **Docs cleanup** — Removed stale scope-testing comments and corrected documentation accuracy.

---
## v0.68.0–v0.68.2 — Radio Profiles, Callsign-Gated Presets, SSB POTA Preset
**2026-03-08**

- **Radio profile save/restore** — Save named profiles of radio settings (frequency, mode, power, filters, AGC, preamp, EX menu settings). Restore by name — sends all settings back via CAT. Profiles stored per radio model in localStorage.
- **Callsign-gated presets** — Developer-gated preset profiles for specific radio models. FT-DX10 SSB Ragchew preset: Processor OFF, 200–2800 Hz TX BPF, low mic gain, AGC MID.
- **SSB POTA preset** — Added alongside SSB Ragchew. FT-891 SSB Ragchew preset also added.
- **Preset tooltips** — Now show full setting descriptions explaining what each value does.
- **Digital options hidden** — Digital setup options hidden until explicitly enabled via toggle.

---
## v0.67.2 — Sync Propagation Overlays to Rig Band
**2026-03-08**

- **Auto-sync on band change** — When rig frequency crosses a band boundary, automatically updates the propagation heatmap band selector, WSPR heatmap band selector, and VOACAP overlay band. Enables "see what's propagating on my current band" as you tune.

---
## v0.67.1 — CAT Diagnostics Panel
**2026-03-08**

- **Real-time command trace bus** — Shows every CAT command and response as it happens.
- **Live counters** — Commands sent, responses received, errors, timeouts, retries.
- **Connection summary** — State, model, protocol, baud rate, port at a glance.
- **Debug bundle export** — Export full diagnostic snapshot as JSON for bug reports.
- **Wrench icon** — Accessible via wrench icon in the On-Air Rig title bar.

---
## v0.67.0 — PSKReporter MQTT Real-Time Feed
**2026-03-08**

- **MQTT subscription** — Real-time spot stream from `mqtt.pskreporter.info` replaces periodic HTTP polling for Live Spots.
- **Per-callsign accumulation** — Up to 500 spots per callsign with 1-hour TTL.
- **Automatic HTTP fallback** — Falls back to polling when MQTT is unavailable.
- **Stale subscription cleanup** — 5-minute interval prunes inactive subscriptions.

---
## v0.66.6–v0.66.7 — PSKReporter Request Governor
**2026-03-08**

- **Token bucket rate limiting** — 4 req/60s for spot queries, 6 req/60s for heard queries.
- **Request dedup** — Collapses identical in-flight requests into a single network call.
- **Stale-while-revalidate** — Serves cached data immediately while fetching fresh in the background.
- **Scope bug fix** — Fixed stale fallback not serving cached data correctly; removed unnecessary `_t` cache-busting query params.

---
## v0.66.5 — Persist Digital Restore Snapshot Across Reconnect
**2026-03-08**

- **Snapshot persistence** — Digital setup snapshot survives USB disconnections so you can still restore SSB settings after reconnecting the radio.

---
## v0.66.3 — Error Isolation for Widget Init and Store Subscribers
**2026-03-08**

- **Try/catch isolation** — Widget initialization and store subscriber callbacks wrapped in try/catch. Prevents one broken widget from crashing the entire application.

---
## v0.66.2 — Fix Crash in Digital Setup
**2026-03-08**

- **Store API fix** — Corrected `store.getState()` to `store.get()` in digital setup, fixing a crash on widget load.

---
## v0.66.0–v0.66.1 — Digital Setup Assistant and Band/Mode Selectors
**2026-03-08**

- **Digital Setup Assistant** — Automatically configures Yaesu FT-DX series radios for FT8/FT4 via EX commands (DATA MOD SOURCE, REAR SELECT, VOX SELECT, VOX GAIN). Snapshots current rig state before setup; restore button returns all settings to pre-digital state. Toggle in On-Air Rig widget.
- **Band/mode selectors** — Dropdown selectors for band and mode in the On-Air Rig widget. Band buttons tune based on current mode (SSB/CW/DATA).
- **Click-to-tune frequency entry** — Manual frequency entry field for direct tuning.

---
## v0.65.0 — Performance: Map Dedup, Rig DOM Caching, Cross-Tab Fetch Leadership
**2026-03-08**

- **Map redraw dedup** — Unified `zoomend`/`moveend` into a single debounced handler with view-state memoization. Eliminates duplicate overlay redraws when Leaflet fires both events on zoom.
- **DRAP overlay memory** — Switched propagation overlay from base64 `toDataURL` to `canvas.toBlob()` + object URLs for lower memory pressure.
- **Rig widget DOM caching** — Cached 25+ DOM element references and added diff-based rendering. S-meter visual updates throttled to `requestAnimationFrame`. Band buttons only update when band changes.
- **Cross-tab fetch leadership** — Follower tabs now skip periodic network fetches (satellites, live spots, VOACAP, auto-refresh). Only the leader/solo tab fetches, reducing duplicate API calls when multiple tabs are open.

Implements planned performance optimization items.

---
## v0.64.0 (2026-03-08)

**Hidden-tab timer governance and modal listener leak fix (shared)**

- **Timer governance** — Nine global intervals (clocks, spot ages, gray line, satellites, live spots, VOACAP, beacons, auto-refresh countdown) now pause when the browser tab is hidden. Reduces CPU, network, and battery usage when HamTab is backgrounded.
- **Catch-up on return** — When the tab returns to foreground, visual state (clocks, spot ages, gray line, sun marker, beacons, VOACAP matrix) refreshes immediately so the UI is never stale.
- **Modal listener leak fix** — `showNewWidgetPopup()` previously accumulated duplicate click/keydown handlers each time it was invoked. Now uses a guard flag to register listeners only once.

---
## v0.63.3 (2026-03-07)

**Add remote power off button to On-Air Rig widget (shared)**

- **Power off button** — New ⏻ button in the On-Air Rig connect row sends the CAT power-off command to the radio (Yaesu `PS0;`, Kenwood `PS0;`, Elecraft `PS0;`, Icom CI-V `0x18 0x00`). Requires confirmation dialog to prevent accidental presses. Auto-disconnects CAT after sending.
- **Capability-gated visibility** — Button only appears when connected to a real radio with `power_off` capability. Hidden for demo mode and KiwiSDR.

---
## v0.63.2 (2026-03-07)

**Add VFO A↔B swap button and normalize POTA frequency format (shared)**

- **VFO A↔B swap** — New ⇅ button in the VFO B row exchanges VFO A and B on the radio. Supported across all four CAT drivers: Yaesu (`SV;`), Kenwood (`VV;`), Elecraft (`SWT11;`), and Icom CI-V (cmd `0x07` sub `0xB0`). Button only visible when the radio supports VFO swap.
- **`vfo_swap` capability** — Added to all four drivers' capability lists so the UI can auto-show the swap button.
- **POTA frequency normalization** — POTA API returns frequency in kHz (e.g., "14044.0") while all other spot sources normalize to MHz (e.g., "14.074"). Server-side conversion now ensures consistent formatting across all tabs.

---
## v0.63.1 (2026-03-07)

**Fix VFO B polling, SWR display noise, and TCI error messaging (shared)**

- **VFO B polling** — Added `getFrequencyB` to `pollCommands()` in Yaesu, Kenwood, Elecraft, and TCI drivers. VFO B frequency was already parsed but never requested during the poll cycle.
- **VFO B display row** — New secondary frequency row in the On-Air Rig widget showing VFO B when the radio provides it.
- **SWR display fix** — SWR meter now only displays during active TX (`state.ptt === true`). Previously showed erratic readings (1:1 ↔ 25:1) during TX→RX transitions due to stale/noise meter values. Values above 20:1 are filtered as noise.
- **TCI mixed content error** — When TCI connection fails from an HTTPS page to a non-loopback host, the status now shows a specific "ws:// blocked from HTTPS" message instead of a generic failure.
- **TCI host:port in errors** — Connection failure messages now include the configured host and port for easier troubleshooting.

---
## v0.63.0 (2026-03-05)

**KiwiSDR audio playback and S-meter calibration fix (shared)**

- **KiwiSDR audio** — Added `KiwiAudioPlayer` with IMA ADPCM decoding and `AudioWorkletNode` playback. Live audio streams from remote KiwiSDR receivers with mute/unmute toggle button.
- **S-meter offset fix** — Corrected KiwiSDR S-meter raw value offset that was reading ~2 S-units low.
- **HTTPS guard** — KiwiSDR option hidden from profile dropdown on HTTPS pages since most KiwiSDRs use `ws://` (mixed content blocked).

---
## v0.62.0 (2026-03-05)

**Accessibility features and TCI WebSocket protocol support (shared)**

- **Accessibility** — Added toggleable accessibility features: focus-visible outlines, reduced motion support, high contrast mode, and screen reader hints. ARIA roles and labels are always-on regardless of toggle state.
- **TCI protocol** — Added ExpertSDR TCI (Transceiver Control Interface) WebSocket transport for SunSDR2 DX, MB1, and QRP radios. Network-based connection — no serial port needed.
- **Theme-aware CSS** — Migrated On-Air Rig widget from hardcoded colors to CSS custom properties for proper theme support across all 8 themes.

---
## v0.61.0 (2026-03-04)

**KiwiSDR online SDR integration — RX-only receiver as On-Air Rig source (shared)**

- **KiwiSDR support** — The On-Air Rig widget can now connect to remote KiwiSDR receivers via WebSocket. Select "KiwiSDR (Online RX)" from the dropdown, enter the server address (e.g. `sdr.example.com:8073`), and Connect. Useful for monitoring a band without a physical radio, or as a second receiver.
- **Cached-state transport** — New `KiwiSdrSocketTransport` maintains frequency, mode, and S-meter state from the KiwiSDR WebSocket stream. RigManager polls cached state instantly — no protocol changes to the existing pipeline.
- **RX ONLY mode** — When connected to a KiwiSDR, an "RX ONLY" cyan badge appears in the widget header. TX indicator is forced to RX, and SWR/power/slider controls are hidden (no transmit capability).
- **Server name display** — Status line shows the KiwiSDR server identity (e.g. "KiwiSDR: W3ADO").
- **SDR URL persistence** — Last-used KiwiSDR address saved to localStorage and restored on reload.
- **CSP update** — Content Security Policy now allows `ws:` and `wss:` connections for external WebSocket servers.
- **Known limitation** — Most public KiwiSDRs use `ws://` (unencrypted), which HTTPS pages block (mixed content). Works in lanmode; hostedmode will need a server-side WS proxy in a future release.

---
## v0.60.0 (2026-03-03)

**Promote On-Air Rig to production: audio scope, CAT fixes, band buttons, radio config (shared)**

### On-Air Rig Widget
- **Radio tab visible** — The Radio tab in Config is no longer hidden. Users can now configure radio connection settings, serial parameters, and demo mode directly from the config modal.
- **Auto-Detect Radio** — New button in Radio config that probes the serial port to identify the connected radio. Populates protocol family, model preset, and serial settings automatically. Sets port mode to manual so Connect reuses the authorized port.
- **Band quick-tune buttons** — Compact pill buttons (160m–6m) between the LCD display and S-meter. Click any band to tune to the calling frequency appropriate for your current mode (SSB→phone zone, CW→CW zone, DATA→FT8 frequency). Active band highlights with cyan glow; shifts to red during TX. Buttons are always visible as a band reference, but clicks are no-op when disconnected.
- **Widget help text** — The On-Air Rig now has a full help popup (?) covering connecting your radio, frequency/mode display, S-meter, SWR/power, audio scope, and demo mode.

### AF Audio Scope
- **Audio-frequency spectrum and waterfall** — When enabled in Config, captures USB audio from the radio via the Web Audio API and displays a real-time FFT spectrum (0–4 kHz) and scrolling waterfall. Shows decoded audio content (voice, CW tones, FT8 signals) — not RF bandwidth.
- **Audio device selector** — Config section lists available audio inputs with a refresh button. Device labels are initially hidden by browsers; a "Allow" button triggers a brief `getUserMedia` call to unlock labels.
- **Sample rate selector** — 44.1 kHz, 48 kHz, or 96 kHz to match your radio's USB audio output.
- **AF-mode frequency labels** — Spectrum axis shows 0 Hz – 4.0k Hz instead of RF MHz labels when in AF scope mode.

### CAT Transport Improvements
- **Yaesu set-command handling** — Set commands (setFrequency, setMode, setPTT) are now write-only with no response wait, fixing stalled command queues on Yaesu NewCAT radios.
- **TX-only meter polling** — SWR and power meter reads only execute during TX. Yaesu RM commands return nothing in RX mode, previously causing 2-second timeouts that stalled the queue.
- **Shorter meter timeouts** — Meter reads use a 500ms timeout instead of 2000ms to prevent queue stalls on missed responses.
- **USB serial settle delays** — 500ms delay after port open and 200ms after init flush, giving FTDI/CP210x adapters time to stabilize before accepting commands.
- **Smart-detect timing** — Increased inter-probe delay from 100ms to 300ms for more reliable port close→reopen cycles. Added debug logging for probe results.

### Radio Config UI
- **USB serial chip identification** — Port list now shows friendly chip names (FTDI FT232R, CP2102, CH340, etc.) instead of raw VID:PID hex. Dual-port chips (CP2105) label Enhanced (CAT) vs Standard (Audio).
- **Port hint text** — Explains that browser port numbers may not match system COM numbers, with guidance for identifying ports on Windows and Linux.
- **Config reset** — Switching protocol family back to auto-detect resets all serial settings and control parameters to defaults.

### Layout & Onboarding
- **Default grid layout updated** — New users get the `2T-3L-3R-2B` permutation with On-Air Rig spanning all 3 left-column rows (L1–L3). VOACAP moved to top row, Stopwatch and DEDX to bottom.
- **Default spans** — `GRID_DEFAULT_SPANS` config ensures On-Air Rig gets a 3-row span on fresh installs and "Reset to Default."
- **New widget notification** — Returning users see a popup listing any widgets added since their last visit, with a link to enable them in Settings → Widgets.

### Scope Canvas Fix
- **Parent-width resize** — Spectrum and waterfall canvases now derive width from their parent container instead of their own `getBoundingClientRect()`, fixing a CSS `width:100%` fight that could cause incorrect canvas dimensions.

---
## v0.59.0 (2026-03-02)

**Cross-tab communication scaffolding (shared)**

- **Cross-tab leader election** — When multiple HamTab tabs are open, one tab is automatically elected leader using a localStorage heartbeat. The leader handles API polling; follower tabs receive data via BroadcastChannel, preventing duplicate API calls and rate limit issues.
- **Cross-tab spot selection sync** — Selecting a spot in any tab broadcasts it to all other tabs, keeping the DX Detail widget and map selection in sync across windows.
- **Spot sanitization** — `sanitizeSpot()` validates incoming cross-tab spot objects to prevent malformed data from crashing follower tabs.
- **App initialization guard** — Cross-tab remote spot selection is gated behind `appInitialized` to prevent errors from messages arriving before the UI is ready.
- **Capability-based feature visibility** — On-Air Rig widget hides SWR and power displays when the connected radio doesn't report those capabilities, preventing empty "SWR ---" labels on radios without built-in meters.

---
## v0.58.1 (2026-03-01)

**Performance: Incremental spot table age updates (shared)**

- **Incremental age patching** — The spot table age column now updates in place every 30 seconds instead of rebuilding the entire table. Eliminates O(n log n) sort + full DOM rebuild for what was a text-only change, reducing CPU and GC pressure on every tick.
- **Roadmap cleanup** — Consolidated duplicate items, added Performance & Rendering section with incremental rendering initiative.

---
## v0.58.0 (2026-03-01)

**WSPR QTH-Relative Propagation Heatmap (shared)**

- **WSPR heatmap overlay** — New canvas-based map overlay that uses real WSPR beacon data to show measured propagation from your location. Filters spots where the TX or RX station is near your QTH and paints the distant end colored by SNR (-30 to +10 dB, red→green gradient). Enable via gear menu → Map Overlays → "WSPR Heatmap (measured)".
- **Three scope modes** — QTH (500km radius around your location), CTY (stations within your country bounds), World (all WSPR spots, maximum data density).
- **Band selector** — 160m through 2m. Independent of the VOACAP propagation heatmap — both can be active simultaneously with stacked legends.
- **Live updates** — Auto-refreshes when new WSPR data arrives, debounced re-render on map pan/zoom.
- **WSPR query limit** — Doubled from 500 to 1000 spots for better heatmap coverage.
- **Roadmap update** — Added 10 planned items from comprehensive codebase analysis: Band Opportunity Score, centralized fetch scheduler, SSE feed channel, Alert Center, accessibility pass, widget rendering optimization, visual density modes, server decomposition, state schema versioning, and security hardening.

---
## v0.57.0 (2026-03-01)

**WSPR Propagation Data (shared)**

- **WSPR source tab** — New tab in the On the Air widget showing real-time weak signal beacon reports from [wspr.live](https://wspr.live/). WSPR beacons transmit every 2 minutes on designated HF frequencies; receiving stations report SNR, power, and distance — the gold standard for automated propagation measurement.
- **Columns** — TX Call, Freq, Band, RX Call, SNR, Power, Distance (km), Time, Age.
- **Map markers** — Transmitter locations shown on the map with popup details including receiver callsign, SNR, power, and path distance.
- **Filters** — Band, distance, and age filters available.
- **Server cache** — 5-minute cache with ClickHouse SQL queries, well within wspr.live's 20 req/min rate limit.
- **Use case** — Compare what VOACAP predicts against what's actually getting through. See which bands are open right now without transmitting.

---
## v0.53.8 (2026-02-18)

**VOACAP client-side retry on transient errors (shared)**

- **Auto-retry on server error** — When the VOACAP fetch returns HTTP 500 or a network error (e.g. container cold start), the client now retries up to 3 times at 30-second intervals instead of silently falling back to the simplified model.
- Retry counter resets on success; pending retries cancel when the user changes parameters or a new fetch starts.

---
## v0.53.7 (2026-02-17)

**Fullscreen map widget overlay + free-float layout fix (shared)**

- **Widgets on fullscreen map (#141)** — When the map goes fullscreen, all other visible widgets now float on top with semi-transparent backgrounds (`color-mix` at 82% opacity) and a subtle backdrop blur. Works across all 8 themes without new CSS variables.
- **Widget toggle button** — A new **W** button appears in the map header during fullscreen mode. Click to hide all widgets for an unobstructed map view, click again to bring them back. Preference saved to localStorage.
- **Free-float layout save fix (#142)** — `redistributeRightColumn()` was forcefully repositioning 14 right-column widgets every time visibility was applied, overwriting user-saved custom positions. Added a `customLayout` guard flag that's set when saved positions exist on load, when a named layout is restored, or when the user drags/resizes any widget. The function now returns early in all these cases, preserving custom layouts.
- **Reset path** — "Clear Layout" in Config properly resets to the default column layout and re-enables redistribution.
- **#138 closed** — Fullscreen map shrink bug confirmed fixed in v53.1/v53.3.

---
## v0.53.5 (2026-02-15)

**CTY (zoom-to-country) map center button (shared)**

- **New CTY map center button** — 4th button alongside QTH/PM/DX in the map header. Zooms the map to fit your country's boundaries based on your QTH location.
- **Static bounding box dataset** — ~250 country entries in an ES module. Instant lookup, works offline, no API calls.
- **Smallest-area heuristic** — When multiple boxes contain your point (e.g. Vatican inside Italy), picks the smallest one.
- **Sub-region splitting** — USA splits into contiguous 48, Alaska, and Hawaii. France uses metropolitan-only bounds. The heuristic auto-selects the correct sub-region.
- **maxZoom: 10 cap** — Prevents over-zoom on tiny countries like Singapore, Monaco, or Vatican City.
- **Antimeridian-aware** — Correctly handles countries spanning the date line (Fiji, Kiribati).
- **No animation on initial load** — Uses `fitBounds` on page load, `flyToBounds` on button click.

---
## v0.53.4 (2026-02-15)

**D-RAP absorption overlay — data-driven rendering (shared)**

- **Replaced static NOAA image overlay** with a data-driven canvas heatmap rendered from SWPC's `drap_global_frequencies.txt` text grid. The old overlay displayed NOAA's pre-rendered image which included baked-in legends, titles, and misaligned coastlines.
- **New `/api/drap/data` server endpoint** — Proxies and parses the NOAA text grid into structured JSON (latitude/longitude grid of highest-frequency-affected values in MHz). 5-minute server-side cache.
- **Dynamic color scaling** — Adapts to actual absorption levels so even quiet solar conditions (1–2 MHz) produce visible colors. Uses `Math.max(maxVal, 5)` as the scale ceiling.
- **Heatmap color gradient** — Purple → blue → cyan → green → yellow → red, with transparent zero values. Matches the VOACAP overlay rendering approach.
- **15-minute auto-refresh** — Matches SWPC's D-RAP update cadence.

---
## v0.53.3 (2026-02-15)

**Bug fixes (shared)**

- **Snap-to-grid toggle now disables ALL snapping** — Previously, turning off "Snap to Grid" only disabled the grid-increment snap. Edge snapping (left/right/top/bottom) and center snapping still fired, causing widgets to stick to the left edge and screen center. Now disabling snap turns off all magnetic behavior. (Fixes #140)
- **Propagation contour lines no longer clip mid-map** — MUF/foF2 contour lines from kc2g.com could stop rendering in the middle of the map. The Leaflet SVG renderer's viewport was not recalculated after the async data load. Now `invalidateSize()` is called after adding the propagation layer. (Fixes rendering issue in #138)

---
## v0.53.2 (2026-02-15)

**Named layout profiles with header dropdown (shared)**

- **Layout dropdown** — New "Layouts" button in the header bar opens a dropdown menu for quick access to saved layout profiles.
- **Save/Load/Delete** — Save your current layout (widget positions, visibility, grid/float mode, grid config) under a custom name. Load any saved profile with one click. Delete profiles you no longer need.
- **Max 20 profiles** — Cap prevents localStorage bloat.
- **Config modal integration** — Full layout list with inline save/load/delete in the Config > Display tab, replacing the old "Save as My Default" / "Reset to App Default" buttons.
- **Mobile support** — "Layouts" item added to the hamburger menu drawer.
- **Auto-migration** — Existing "My Default" layout (hamtab_widgets_user) automatically migrates to the new named system on first load.
- **Theme support** — Dropdown styled for Default, LCARS, and Terminal themes.

---
## v0.52.1 (2026-02-15)

**Fullscreen map mode for all screen sizes (shared)**

- **Fullscreen map toggle** — The ⛶ button in the map widget header now appears on desktop, not just mobile/tablet. Click to expand the map to fill the entire viewport; click ✕ or press Escape to return to the grid layout.
- **Icon toggle** — Button switches from ⛶ (expand) to ✕ (close) when fullscreen is active.
- **Escape key** — Press Escape to exit fullscreen map, matching the Big Clock exit pattern.
- **Desktop fix** — Neutralize progressive scaling `transform:scale()` and `overflow:hidden` on `.widget-area` when fullscreen is active, so `position:fixed` reaches the viewport correctly.

---
## v0.52.0 (2026-02-15)

**Cloud cover map overlay + OWM API key support (shared)**

- **Cloud cover overlay** — New toggleable map overlay showing real-time cloud cover from OpenWeatherMap. Uses server-side tile proxy (`/api/weather/clouds/:z/:x/:y`) with DNS pinning, SSRF prevention, and 30-minute caching. Toggle via Map Overlays config panel.
- **OpenWeatherMap API key** — Added API key input to Config > Services tab with link to request a free key (1000 req/day). Key saved to localStorage and server `.env` (lanmode) for cloud cover and future OWM-powered features.
- **OWM env whitelist** — Added `OWM_API_KEY` to the `/api/config/env` POST whitelist so the key persists across server restarts.

---
## v0.51.6 (2026-02-15)

**Add OpenWeatherMap API key input to Services config tab (shared)**

- Added OWM API key field to Config > Services alongside existing Weather Underground and N2YO keys. Includes "Get a free API key" link. Persists to localStorage and server `.env`.

---
## v0.51.5 (2026-02-15)

**Mobile map controls: larger touch targets + repositioned zoom (shared)**

- Zoom buttons enlarged from 36px to 44px for thumb-friendly touch targets on mobile.
- Zoom control moves to bottom-right on mobile viewports (below the breakpoint), keeping it out of the way of the header and tab bar.

---
## v0.51.4 (2026-02-15)

**Update Discord invite link (shared)**

- Old Discord invite link expired after switching the server to application-based joining. Updated all references across the app (header button, mobile menu, feedback modal) and documentation (README, CONTRIBUTING, SUPPORT, user guide).

---
## v0.53.1 (2026-02-15)

**Snap-to-grid and allow-overlap for free-float layout (shared)**

- **Snap-to-grid** — Widget positions and sizes now snap to a 20px grid in free-float mode, making manual alignment easy without switching to grid mode. Subtle grid lines appear while dragging.
- **Allow overlapping** — New toggle disables automatic widget push-apart behavior. Widgets stay exactly where placed instead of getting shoved around.
- Both options in Layout Mode section of config modal, visible when Free Float is selected. Defaults preserve existing behavior (snap on, overlap resolution on).

Addresses free-float usability feedback from KE9END in [#129](https://github.com/stevencheist/HamTabv1/issues/129).

---

## v0.51.3 (2026-02-15)

**Fix D-RAP and propagation image proxy (shared)**

- Both the D-RAP and propagation image endpoints called `secureFetch()` (returns a string) but treated the result as a browser `fetch()` Response (`.ok`, `.status`, `.arrayBuffer()`). Every request failed with "HTTP undefined". Fixed on lanmode using `secureFetchBinary()`, and on main/hostedmode using the `https.get` + pipe pattern matching other image endpoints.

---

## v0.51.2 (2026-02-15)

**Fix update-debug.html CSP block (lanmode)**

- **Diagnostics page actually works now** — The page was completely broken due to Helmet's Content Security Policy blocking inline scripts (`script-src 'self'`). The page loaded but JavaScript never executed, showing "Running diagnostics..." forever. Extracted all inline JS to an external file (`update-debug.js`) so it passes CSP. This was the actual root cause of the hanging reported by KE9END.

---

## v0.51.1 (2026-02-15)

**Fix update-debug.html hang, intermittent update restart failure, and poll UX (lanmode)**

- **Diagnostics page timeout** — Added 90-second client-side timeout to update-debug.html. Previously the page would spin forever if any diagnostic check hung; now shows a clear timeout message with a Re-run option.
- **esbuild check fix** — Replaced `npx esbuild --version` (which can hang indefinitely on some systems) with a direct Node.js require that returns instantly.
- **Update restart safety reset** — Added a 5-minute fallback that resets the `updateInProgress` flag if `process.exit` stalls. Previously, a slow restart would block subsequent update attempts with a 409 error — this is what caused the "needed 3 tries" issue reported by KE9END.
- **Poll failure UX** — When the server doesn't come back after an update, the UI now shows a "Restart manually" link instead of a dead-end "Server did not come back" message. Also resets the update state so the user can retry without refreshing.

Reported by KE9END in [#129](https://github.com/stevencheist/HamTabv1/issues/129).

---

## v0.54.0 (2026-02-19)

**Config export/import and LAN sync (shared + lanmode)**

- **Config Export/Import** — New "Data" tab in settings modal. Export all settings as a compressed text code (pako deflate → base64), paste into another browser to transfer your config. Excludes device-specific keys (GPS, API keys, migration flags).
- **LAN Config Sync** — (Lanmode) Automatically sync settings across all browsers on your local network. Enable via Config → Data → "Sync across devices". Server stores per-callsign config in `data/configs/`. Last-write-wins conflict resolution.
- **Docker data volume** — New `hamtab-data` named volume persists sync data across container restarts.
- **New dependency** — `pako` (deflate/inflate compression, ~25KB bundled).

---

## v0.51.0 (2026-02-15)

**Mobile tab navigation, active-filter indicator, D-RAP fix (shared)**

- **Mobile tab bar** — Dynamic per-widget tabs replace the old stacked layout on phones and tablets. Each visible widget gets its own tab with a secondary widget picker for split-view. Filters always pinned at top.
- **Mobile breakpoint raised to 1199px** — All iPads in landscape now get the mobile tab layout instead of a cramped desktop view.
- **Active-filter indicator** — Red badge on the Filters tab and highlighted Clear All button when filters are active, so you always know filtering is on.
- **D-RAP overlay fix** — NOAA SWPC restructured their image directory; updated URL to restore the D-RAP absorption overlay.

---

## v0.50.3 (2026-02-14)

**Fix NWS API 404 spam for non-US coordinates (shared)**

- NWS weather conditions and alerts were being requested for DX spots worldwide (Russia, China, Australia, etc.), causing 404 errors with retries. Added US bounding box check (`isNwsCoverage()`) at three layers: client spot detail, client weather polling, and server endpoints. Eliminates all wasted requests for non-US coordinates.

---

## v0.50.2 (2026-02-14)

**Thanks tab (shared)**

- Added **Thanks** tab to the config modal for recognizing community members who help improve HamTab through bug reports, testing, and feedback. Empty for now — names added as contributors opt in.

---

## v0.50.1 (2026-02-14)

**Drag-to-snap grid spanning (shared)**

- **Intuitive spanning** — Dragging a flex handle far enough to squeeze the adjacent cell below 40px now automatically triggers spanning (absorbs the cell). No more hidden double-click gesture for the common "drag to expand" use case.
- Double-click still works for both spanning and unspanning.

---

## v0.50.0 (2026-02-14)

**Interactive grid assignment UI (shared)**

- **Click-to-assign grid preview** — Grid preview cells in the config modal now show both the cell name (L1, R2, etc.) and the abbreviated widget name (OTA, Sol, Band, etc.). Click any cell to open a picker dropdown listing available widgets.
- **Swap logic** — Assigning a widget that's already in another cell performs a swap, so no assignments are lost.
- **Cell badges** — In grid mode, each widget checkbox shows a `[L1]`-style badge indicating its cell assignment.
- **Auto-assign/unassign** — Checking a widget in grid mode auto-assigns it to the first empty cell. Unchecking frees its cell.
- **Staged assignments** — Changes are staged during the config session and only committed to the live grid on OK, instead of always resetting to defaults.
- **Permutation change** — Switching grid layouts resets staged assignments to the new layout's defaults.

---

## v0.49.2 (2026-02-14)

**Grid preview spans + Reset Grid button (shared)**

- Grid preview in config modal now visually shows spanned cells — absorbed cells merge into the spanning cell with a "+N" label and accent highlight.
- **Reset Grid button** added below the grid preview in the Display tab. Resets widget assignments, spans, and track sizes to defaults for the current permutation.

---

## v0.49.1 (2026-02-14)

**Span-aware slot enforcement (shared)**

- Widget slot counter in config modal now reduces available slots by the number of spanned (absorbed) cells. Counter shows "(N spanned)" so users understand why fewer slots are available. "Reset Layout" restores full slot count.

---

## v0.49.0 (2026-02-14)

**Grid Widget Spanning (shared)**

- **Double-click flex handles to span widgets** — Double-click the resize handle between two widgets in a grid column or bar to make the top widget absorb the bottom one (or left absorbs right in horizontal bars). The spanning widget fills the combined space while the absorbed widget is hidden.
- **Toggle back** — Double-click the same handle position again to release the absorbed widget and restore both to their original cells.
- **Per-permutation persistence** — Span state is saved per grid layout permutation in localStorage. Switching permutations loads the correct spans for that layout.
- **Reset clears spans** — "Reset Layout" clears all spans along with track sizes and widget assignments.
- **Drag-to-swap aware** — Swapping widgets via drag automatically clears any spans on the involved cells to prevent layout conflicts.

---

## v0.48.0 (2026-02-14)

**Clock Faces Library with Complications (shared)**

- **6 clock face styles** — Choose from Classic, Minimal, Roman, Pilot, Railroad, and Digital Hybrid via the gear icon on the Analog Clock widget. Each face has a unique visual personality: Roman numerals, pilot-style luminous indices, railroad double-track rings, or a digital readout overlay.
- **4 optional complications** — Watch-inspired sub-dials that embed live data directly on the clock face:
  - **UTC 24h** (9 o'clock) — 24-hour sub-dial showing current UTC time
  - **Solar SFI** (3 o'clock) — Arc gauge colored green/yellow/red with needle and numeric value
  - **Stopwatch** (6 o'clock) — Mirrors the Stopwatch/Timer widget's elapsed time with green running indicator
  - **Sunrise/Sunset** (12 o'clock) — Countdown to next sunrise or sunset with color-coded icon
- **Config panel** — Gear icon opens a face picker with live thumbnails and complication checkboxes. Selections persist in localStorage.
- **Data-driven architecture** — Faces are config objects consumed by a generic SVG builder; complications are independent modules that mount `<g>` groups into the clock SVG.

---

## v0.47.0 (2026-02-14)

**Analog Clock Widget (shared)**

- **New widget: Analog Clock** — SVG-based round analog clock showing local time with hour, minute, and second hands plus day/date display below center. A HamClock nostalgia feature for operators who like a traditional wall-clock in their shack dashboard.
- **Sunrise/sunset arc** — When your location (QTH) is set, a golden arc on the clock face shows daylight hours, making gray line propagation windows visible at a glance.
- **Theme-aware** — All clock colors (face, hands, numbers, accent) use CSS custom properties, so the clock looks great in all 8 themes.
- **Responsive** — Clock scales proportionally within its widget. Works in both float and grid layout modes.
- Enable via Config > Display > Analog Clock.

---

## v0.46.3 (2026-02-14)

**Fix systemd restart after auto-update (lanmode only)**

- **Root cause of #129 found** — The auto-update itself works perfectly (download, extract, npm install, build all succeed). The bug was in the restart step: `install.sh` set systemd to `Restart=on-failure`, but the update exits with code 0 (clean exit), so systemd didn't restart the service. The server stayed down until manually restarted.
- **Fix:** Changed `Restart=on-failure` to `Restart=always` in install.sh. Clean exits (update restarts) now trigger a systemd restart. `systemctl stop` still works normally.
- **Existing installs** need a one-time manual fix: `sudo sed -i 's/Restart=on-failure/Restart=always/' /etc/systemd/system/hamtab.service && sudo systemctl daemon-reload`

---

## v0.46.2 (2026-02-14)

**Update Diagnostics Debug Page (lanmode only)**

- **`/update-debug` page** — New standalone diagnostics page that dry-run tests every step of the auto-update process: GitHub API reachability, zip URL resolution, write permissions, disk space, npm/unzip/esbuild availability. Each check reports pass/fail/warn with structured detail. Includes "Copy Results" button to paste JSON into GitHub issues.
- **`/api/update/diagnostics` endpoint** — Server endpoint backing the debug page. Runs 10 environment and update-readiness checks without actually applying any update.
- **Failure link** — When the update dot turns red (update failed), the label text now links directly to the diagnostics page for immediate troubleshooting.
- Built for issue #129 — helps diagnose why auto-update fails on clean installs.

---

## v0.46.1 (2026-02-14)

**Set Home Location from Callsign**

- **"Use Callsign" button** — New button in the Station config tab lets US operators auto-fill their lat/lon/grid from their FCC-registered address via callook.info. Enter your callsign and click "Use Callsign" to set your location without GPS or manual coordinates.
- **Nominatim geocode fallback** — callook.info doesn't geocode all FCC addresses. When coordinates are missing but a city/state is available, the server geocodes via OpenStreetMap Nominatim as a best-effort fallback.
- Non-US callsigns get a graceful "No location found" message (callook.info covers FCC data only).
- Server `/api/callsign/:call` endpoint now returns `lat` and `lon` fields alongside the existing `grid`.

---

## v0.45.2 (2026-02-14)

**Fix Live Spots stuck on "Loading..." (#133)**

- **Live Spots error handling** — When the PSKReporter API was unreachable (network error, timeout, 502), the Live Spots widget would show "Loading..." forever with no feedback. Now shows "PSKReporter unavailable — retrying" so users know what's happening. The widget automatically retries every 5 minutes.

---

## v0.45.1 (2026-02-12)

**Fix lanmode auto-update build failure**

- **esbuild moved to production dependencies** — the auto-update ran `npm install --production` which skipped devDependencies, then `npm run build` failed with "Cannot find package 'esbuild'". Moving esbuild to dependencies fixes one-click updates on Raspberry Pi and other lanmode installs.

---

## v0.45.0 (2026-02-12)

**Map Overlays: Tropics Lines, Weather Radar, Symbol Legend**

Three new toggleable map overlays accessible via the map gear icon:

- **Tropics & Arctic Lines** — Draws five major latitude circles on the map: Arctic Circle (66.5°N), Tropic of Cancer (23.4°N), Equator (0°), Tropic of Capricorn (23.4°S), and Antarctic Circle (66.5°S). Arctic/Antarctic lines are light blue dashed, tropics are warm orange dashed, and the equator is a solid yellow line. Labels automatically reposition as you pan the map
- **Weather Radar** — Global precipitation tile layer from [RainViewer](https://www.rainviewer.com/) (free, no API key). Semi-transparent overlay at 35% opacity with 5-minute auto-refresh. New `/api/weather/radar` server endpoint caches RainViewer's latest radar frame for 5 minutes
- **Map Legend** — Compact panel in the bottom-right corner showing color keys for all marker and line types on the map: POTA/SOTA/DX Cluster/WWFF/PSKReporter spot markers, DXpedition markers (active vs upcoming), sun/moon sub-points, gray line, geodesic paths, and NCDXF beacons

All three overlays persist in localStorage and work alongside existing overlays (lat/lon grid, MUF, D-RAP, etc.).

---

## v0.45.2 (2026-02-13)

**Weather Radar Fixes**

- **Fix radar endpoint** — the `/api/weather/radar` endpoint was calling `response.ok` and `response.json()` on the return value of `secureFetch`, which returns a raw string, not a Response object. Switched to `fetchJSON()` which is the project's standard JSON wrapper
- **Fix CSP for radar tiles** — added `https://tilecache.rainviewer.com` to the Content-Security-Policy `img-src` directive so radar tile images can load in the browser

---

## v0.44.3 (2026-02-12)

**Weather Text Readability (closes #131)**

- **Disable weather backgrounds** — new toggle in Config > Appearance removes gradient overlays from the local clock, showing weather data in standard theme colors for better readability on low-contrast displays
- **Improved text shadows** — all weather background text now has stronger shadows for better default contrast, even without disabling backgrounds

---

## v0.44.2 (2026-02-12)

**Quick Wins: Grayscale Mode, VOACAP Debounce, Satellite Performance**

- **Grayscale mode** — new toggle in Appearance settings desaturates the entire UI, useful for e-ink displays or reduced distraction
- **VOACAP parameter debounce** — rapid power/mode/TOA/path button clicks batch into a single server fetch (300ms), with instant UI feedback on the parameter bar
- **Satellite position diffing** — markers and footprint circles skip DOM updates when the position delta is less than ~1.1 km, reducing render overhead
- **N2YO cache key fix** — satellite position cache now includes rounded observer coordinates, preventing stale data when your location changes

---

## v0.44.1 (2026-02-12)

**Quick Wins: Contest Dates, Orientation, Mobile Zoom**

- **Contest date formatting** — dates now show as "Sat Feb 8, 00:00z – Sun Feb 9, 23:59z" instead of raw RSS text
- **Orientation change handler** — map recalculates size when mobile/tablet is rotated
- **Mobile zoom buttons** — enlarged to 36x36px for easier touch targets on phones

---

## v0.44.0 (2026-02-12)

**DE/DX Live Clocks + Stopwatch Widget**

- **DE/DX Info upgraded with live clocks** — large time displays at the top of each panel. DE shows your local time, DX shows the approximate local time at the selected station's location (or UTC when no spot is selected). Updates every second with visibility gating
- **Stopwatch / Timer widget** — dual-mode timer for contest operations and general use. Stopwatch mode counts up with lap tracking; Countdown mode has presets including a 10-minute FCC station ID reminder. Display flashes when countdown reaches zero

---

## v0.43.0 (2026-02-12)

**Docker Support**

- Official Docker image at `stevencheist/hamtab` on Docker Hub
- Multi-stage build with full VOACAP propagation support (Python 3 + dvoacap-python)
- Multi-architecture: linux/amd64 + linux/arm64 (Raspberry Pi 4/5, Synology, TrueNAS, Unraid)
- Docker Compose file included for easy deployment
- Self-signed TLS certs persist via `/app/certs` volume
- Health check endpoint at `/api/health`
- Auto-publish to Docker Hub on GitHub Release via CI/CD workflow
- Quick start: `docker run -d -p 3000:3000 -p 3443:3443 stevencheist/hamtab`

---

## v0.39.1 (2026-02-12)

**Visibility-Gated Polling**

- Hidden widgets no longer fetch data or run timers, reducing CPU, network, and memory usage
- Beacon 1-second timer stops entirely when the Beacons widget is hidden (biggest CPU savings)
- Satellite tracking, VOACAP, Live Spots, Space Weather, DXpeditions, Contests, DE/DX, Solar, and Lunar fetches are all skipped when their widget is off
- VOACAP and DXpedition data still fetches if the corresponding map overlay is active, even when the widget is hidden
- When you re-enable a widget in Settings, its data loads immediately so it appears populated

---

## v0.39.0 (2026-02-12)

**DXpedition Time Filter + Map Marker Toggle**

- **Time filter dropdown** in the DXpeditions widget header — filter by Active Now, Within 1 Week, Within 1 Month, Within 6 Months, or All. Active DXpeditions always show regardless of filter. Persisted in localStorage
- **DXpedition Markers toggle** — new checkbox in Map Overlays config to show/hide DXpedition orange circle markers on the map (default: on)
- Map markers respect both the time filter and the overlay toggle — what you see in the widget is what shows on the map
- Updated help text for both DXpeditions and Map widgets

---

## v0.38.2 (2026-02-12)

**DXpeditions Widget Grid Fix**

- Fixed DXpeditions widget overflowing its grid cell — added flex containment so the card list fills available space and scrolls internally, matching the Contests widget pattern

---

## v0.38.1 (2026-02-12)

**DX Path Tracks + iPad Fullscreen Fix**

- **DX Paths overlay:** New map overlay draws band-colored great circle lines from your location to every visible spot — see at a glance which bands are open and where. Toggle via Map Overlays gear > "DX Paths (band-colored)". Uses the customizable band color palette (closes #110)
- **iPad fullscreen fix:** Header clocks now shrink at tablet widths (768-1023px) so the fullscreen button is no longer covered on 10.5" iPads (closes #113)

---

## v0.38.0 (2026-02-12)

**Contest Widget Polish + DXpedition Map Markers**

- **Contests:** Client-side real-time status evaluation — contests now transition from upcoming to active (green "NOW" badge) and auto-remove when past, without waiting for the 6-hour server cache refresh
- **DXpeditions:** Orange circle markers plotted on the map for DXpedition locations — bright orange for active, dimmer for upcoming. Hover tooltip shows callsign, entity, dates, and status
- ~300-entry DXCC entity coordinate lookup on server enriches DXpedition API responses with lat/lon
- Updated widget help text for both Contests and DXpeditions

---

## v0.37.3 (2026-02-12)

**Map Zoom: Wider World View**

- Lowered map minimum zoom from 2 to 1 — users can now zoom out further to see more of the world at once (closes #121)

---

## v0.37.2 (2026-02-11)

**Band Conditions: HF/VHF Tabs + Tighter Spacing**

- Added HF Bands / VHF tab switcher — VHF conditions hidden behind tab instead of always below
- Tightened prop summary and table row spacing for a more compact widget
- Reduces overall widget height further

---

## v0.37.1 (2026-02-11)

**Band Conditions: Compact Color-Coded Table**

- Redesigned Band Conditions widget from card grid to compact color-coded table
  - Each HF band is one row with Day and Night cells side by side
  - Cells use continuous color gradient (green → yellow → red) matching VOACAP matrix style
  - Reliability % displayed as text inside each colored cell
  - Hover tooltip shows band name and condition label
- Widget is ~60% shorter — no scrolling needed for all 10 bands
- VHF Conditions section uses tighter row layout below the table

---

## v0.37.0 (2026-02-11)

**Band Conditions: Side-by-Side Day/Night + VHF Conditions**

- Band Conditions widget now shows day and night predictions simultaneously in a 2-column layout
  - Day column has orange border, night column has blue border
  - No more toggling — see both at a glance
- Added VHF Conditions section below HF bands
  - Shows Aurora status (northern hemisphere)
  - Shows E-Skip status by region (North America, Europe, EU 6m, EU 4m)
  - Data from HamQSL — updates with solar data refresh
- Updated help text to explain the new layout and VHF section

---

## v0.36.3 (2026-02-11)

**Feedback Rate Limit Raised**

- Increased feedback submission limit from 3 to 10 per day per IP
- Active testers were hitting the cap during testing sessions
- Honeypot bot protection remains active alongside the rate limit
- Closes #103

---

## v0.36.3-hostedmode (2026-02-11) — Hostedmode only

**API Docs Redirect**

- Visiting `hamtab.net/api` now redirects to `/api/docs/` (Swagger API documentation)
- Matches existing behavior on lanmode installs
- Closes #105

---

## v0.36.4 (2026-02-11) — Lanmode only

**Install Script Fix**

- Fixed `install.sh` skipping the systemd service prompt if `npm install` or `npm run build` failed
- `set -e` was killing the script before reaching the "Start HamTab on boot?" prompt
- npm install/build failures now show a warning with manual recovery steps instead of aborting
- Service is still installed and enabled even if the build fails (just not started until fixed)
- Closes #101

---

## v0.36.3 (2026-02-11) — Lanmode only

**Update System Permissions Fix**

- Added pre-flight permissions check to the auto-update endpoint
- Before downloading and applying an update, tests write access to the install directory and node_modules
- If permissions are wrong (common after `sudo` installs), shows a clear error with the fix command instead of crashing with a cryptic EACCES error
- Fixes Raspberry Pi update failures caused by root-owned files in `/opt/hamtab`

---

## v0.36.2 (2026-02-11)

**License Privilege Filter on All Sources**

- "My privileges" filter now available on all source tabs (POTA, SOTA, DXC, WWFF, PSK) — previously POTA only
- Filters spots outside your US license class frequency/mode privileges regardless of data source

---

## v0.36.1 (2026-02-11)

**Documentation Update**

- Updated README and user guide for v0.36.0 features: WWFF source, MUF map overlay, band color customization
- Themes list updated from 4 to 8 across all docs
- Watch list Ref match type now documented for WWFF

---

## v0.36.0 (2026-02-11)

**WWFF Source, MUF Map Overlay, Band Color Customization**

- **WWFF (World Wide Flora & Fauna) source tab** — New spot source alongside POTA, SOTA, DXC, and PSK. Shows activators from the worldwide Flora & Fauna program, especially popular in Europe. Includes reference links, watch list support, and all standard filters.
- **MUF map overlay** — Real-time Maximum Usable Frequency image overlay from prop.kc2g.com. Toggle in Map Overlays config (gear icon on the map widget). Shows a color-filled map of worldwide MUF conditions, auto-refreshes every 15 minutes.
- **Band color customization** — Customize the color assigned to each amateur band in the Live Spots widget and map lines. Color pickers in Config > Appearance tab with a reset-to-defaults button.

---

## v0.35.0 (2026-02-09)

**Graceful Shutdown & Port Cleanup**

Server reliability improvement that adds proper signal handling and connection draining, eliminating stale-port EADDRINUSE errors on restart.

**Signal handling:**
- SIGTERM and SIGINT now trigger graceful connection drain instead of crashing
- 10-second force-exit timeout if drain stalls
- Double Ctrl+C guard prevents double-shutdown crash
- VOACAP Python child process properly terminated (stdin.end → 1s grace → force kill)

**EADDRINUSE protection:**
- Clear error message with platform-specific troubleshooting commands (lsof/netstat)
- No stack traces — just actionable instructions

**PID file management:**
- `server.pid` written on startup, cleaned up on every exit path
- `uncaughtException` and `unhandledRejection` handlers log error and clean up PID

**Service manager integration (lanmode):**
- systemd: `KillSignal=SIGTERM`, `KillMode=mixed`, `TimeoutStopSec=15`
- NSSM (Windows): Graceful Ctrl+C stop methods, auto-restart on crash with 5s delay

---

## v0.34.1 (2026-02-09)

**Cache-Control & Edge Caching Optimization (Tier 2 + Tier 3)**

Performance and cost optimization that reduces Cloudflare Worker invocations and container CPU usage by caching API responses at both the browser and edge levels.

**Tier 2 — Browser cache headers for 13 additional endpoints:**
- Spot feeds: POTA (30s), DX Cluster (15s), PSKReporter (2m), PSK heard (2m), SOTA (30s)
- Satellite positions (5s), satellite passes (2m)
- ISS position (5s)
- Weather conditions (5m), weather alerts (2m), general weather (2m)
- Callsign lookups (1h — these rarely change)
- VOACAP predictions (5m)

**Tier 3 — Cloudflare Worker edge caching (hostedmode):**
- Cloudflare Cache API now intercepts cacheable GET requests before they hit the container
- Cache key normalization: lat/lon rounded to ~11km buckets so nearby users share cached responses, query params sorted for deterministic keys, user-specific params stripped
- `X-Cache: HIT/MISS` response header for monitoring cache effectiveness
- Only 2xx responses are cached; errors always pass through
- Diagnostic, per-user, and mutating endpoints (`/api/health`, `/api/settings`, `/api/feedback`) bypass edge cache entirely

**Estimated impact:** ~60-67% reduction in Worker invocations and container CPU at scale, combined with Tier 1 (v0.31.2).

---

## v0.34.0 (2026-02-08)

**4 New Built-in Themes**

- **Rebel** — Warm desert outpost palette with blazing orange accents and olive green highlights
- **Imperial** — Cold steel command deck with ice blue highlights and gunmetal surfaces
- **Neon** — Digital grid aesthetic with neon cyan glow effects on widgets, headers, and controls
- **Steampunk** — Brass, gears, and gaslight with polished copper accents and aged parchment text
- All themes available in the Appearance tab of Config — no copyrighted material, just the feel
- HamTab now has 8 built-in themes total

---

## v0.33.2 (2026-02-08)

**Watch List Editor Moved to Filters Widget**

- Watch list editor now lives inside the Filters widget as a collapsible accordion — no longer buried in Config
- Shows rules for the active source tab only (switches automatically when you change POTA/SOTA/DXC/PSK tabs)
- Removed the separate "Filters" tab from Config panel
- Updated user guide and widget help text

---

## v0.33.1 (2026-02-08)

**License Class Alignment**

- Moved license class label (e.g. `[GENERAL]`) below the callsign instead of inline — prevents text from being cut off in narrow header layouts

---

## v0.33.0 (2026-02-08)

**Watch List Modes — Red / Only / Not**

- New **Filters** tab in Config with per-source watch list editor
- Three rule modes: **Red** (highlight matching spots), **Only** (show only matching spots), **Not** (exclude matching spots)
- Four match types: Callsign (strips portable suffixes), DXCC (country/entity), Grid (prefix match), Reference (POTA park / SOTA summit)
- Rules apply independently per source (POTA, SOTA, DXC, PSK)
- Red-highlighted rows get a tinted background with accent border; gold my-spot highlight takes visual precedence
- Filter precedence: Only rules narrow first, Not rules exclude next, Red rules highlight without filtering
- Rules persist in localStorage across sessions
- Ref type selector hidden for DXC and PSK sources (not applicable)
- Duplicate rule detection prevents adding the same mode+type+value twice

---

## v0.32.1 (2026-02-08)

**Grid Layout Default**

- New installs now default to grid mode (3L-3R) instead of free float
- Existing users with a saved layout preference are unaffected

---

## v0.32.0 (2026-02-08)

**Widget Slot Enforcement & Grid Assignment Fix**

- Add slot counter in grid mode Display tab — shows "N / M slots" next to Widgets title
- Disable unchecked widget checkboxes when slot limit is reached (greyed out with not-allowed cursor)
- Amber warning when more widgets are enabled than slots allow (e.g. "10 / 4 slots — excess hidden in grid")
- Force-check and lock HamMap checkbox in grid mode (map occupies fixed center cell, not a numbered slot)
- Counter and limits react immediately to checkbox changes, layout mode toggle, permutation dropdown, and theme changes
- Fix widget re-add bug — toggling a widget on in the Display tab now immediately assigns it to an empty grid cell
- Grid assignments automatically reconcile with visibility on every render, so widgets no longer silently disappear

---

## v0.31.0 (2026-02-08)

**Discord Community Integration**   

- Add Discord release notification workflow — publishes formatted embed to `#releases` channel on every GitHub Release
- Add GitHub webhook for issues/PRs to Discord "requests-and-issues" channel
- Add Discord logo button in header bar linking to community server
- Add Discord invite message in feedback modal with link to community discussion
- Discord button styled for all 4 themes (Default, LCARS, Terminal, HamClock) and slim header mode

---

## v0.29.0 (2026-02-07)

**Progressive Responsive Scaling (P8.0b)**

- Add 3-zone responsive scaling system replacing hard breakpoints:
  - **Zone A** (>= 1200px): full scale, unchanged desktop behavior
  - **Zone B** (660–1200px): CSS `scale()` transform shrinks widget area proportionally — no stored positions modified
  - **Zone C** (< 660px): reflow to scrollable columnar grid with widgets ordered by priority
- Drag and resize disabled during scaling (Zone B) and reflow (Zone C)
- Works identically in both float mode and grid mode
- Smooth continuous transitions — no jarring layout jumps between breakpoints
- Laptops (900–1200px) now get proportionally scaled content instead of tablet-mode gaps

---

## v0.28.2 (2026-02-06)

**Compact Header Toggle**

- Add compact header checkbox in Appearance config tab
- Slim header mode shrinks header to ~28px, hides weather/name, single-line clocks
- Theme-specific overrides for all 4 themes (Default, LCARS, Terminal, HamClock)
- Flash prevention via `localStorage` check before first paint

---

## v0.28.0 (2026-02-06)

**Server Refactoring & Deployment Reliability**

- Extract server config to `server-config.js` — deployment mode detection, port/CORS/helmet config
- Extract TLS to `server-tls.js` — self-signed cert generation (lanmode only)
- Extract startup to `server-startup.js` — HTTP/HTTPS listener startup
- Add `/api/health` endpoint for container health checks
- Fix missing `https` import that broke outbound API calls
- Fix widget visibility and close button behavior in grid mode
- Add post-merge validation checklist (syntax check, duplicate detection)

---

## v0.27.2 (2026-02-06)

**SEO & Documentation**

- Add HTML meta tags, Open Graph, Twitter Cards, JSON-LD structured data
- Add `<noscript>` fallback content for search engine crawlers
- Add robots.txt, sitemap.xml, manifest.json (hostedmode)
- Optimize package.json keywords and README for GitHub search
- Add SEO asset checklist to development docs

---

## v0.27.1 (2026-02-05)

**Developer Experience — Merge Conflict Reduction**

- Reorganize server.js imports into labeled section blocks
- Add defensive DOM checks (`if (!el) return`) to prevent crashes from missing elements
- Add section comment headers throughout server.js and client modules
- Standardize code organization to reduce merge conflicts between branches

---

## v0.27.0 (2026-02-05)

**DE/DX Widget Enhancements**

- Add sunrise/sunset countdowns to DE and DX info panels
- Theme-specific DE/DX color variables for all 4 themes
- HamClock theme polish — canonical green/cyan/amber palette matching real HamClock
- Map tile swap per theme (political basemap for HamClock theme)

---

## v0.26.0 (2026-02-05)

**HamClock Theme Rebuild + DE/DX Widget + Map Markers**

- Rename old "HamClock" theme → "Terminal" (retro green CRT style)
- Add new HamClock theme — dark background with green/cyan/amber matching real HamClock by WB0OEW
- Add **DE/DX Info widget** — station info panels showing DE and DX location details
- Add **sun sub-solar point marker** on map with tooltip
- Add **moon sub-earth point marker** on map with phase and illumination tooltip
- Add **NCDXF beacon markers** on map — color-coded by active transmit frequency

---

## v0.25.0 (2026-02-05)

**Phase 5 — Contests, DXpeditions & NCDXF Beacons**

- Add **Contests widget** — WA7BNM contest calendar with card list, click to open contest page
- Add **DXpeditions widget** — NG3K RSS feed with card list, click to open expedition details
- Add **NCDXF Beacons widget** — 18-beacon real-time rotation schedule across 5 HF frequencies (14/18/21/24/28 MHz), 3-minute cycle display
- Add `/api/contests` server endpoint (WA7BNM RSS proxy with XML parsing)
- Add `/api/dxpeditions` server endpoint (NG3K RSS proxy with XML parsing)

---

## v0.24.0 (2026-02-05)

**Mobile Phase 1 — Make It Usable**

- Add `getLayoutMode()` breakpoint detection — desktop (>1024px) / tablet (768-1024px) / mobile (<768px)
- Remove hardcoded 800px min-width that forced horizontal scroll on phones
- Add stacked widget layout (`position: static`) on mobile/tablet
- Add vertical header reflow on narrow screens
- Enlarge touch targets to 44px minimum, 16px font to prevent iOS auto-zoom
- Disable widget drag/resize on non-desktop layouts
- Cap all modals to 95vw on mobile
- Add horizontal scroll wrapper for spots table on narrow screens
- Simplify LCARS header on mobile (disable elbow cutout, stack layout)

---

## v0.23.0 (2026-02-05)

**Space Weather History Widget (P1.3)**

- Add **Space Weather History widget** with 5 canvas-drawn graphs:
  - 90-day Solar Flux Index trend with good/excellent threshold lines
  - 7-day K-index color-coded bar chart (green/yellow/red) with storm thresholds
  - 7-day X-ray flux log-scale line chart with A/B/C/M/X flare class boundaries
  - 7-day solar wind speed line chart with color-segmented zones (green/yellow/red)
  - 7-day Bz/Bt signed line chart with Bt overlay
- Tab-based graph selector within widget
- Fix: Bz tab data key mapping (`'bz'` → `'mag'` data key)

---

## v0.22.5 (2026-02-05)

**LCARS Theme Readability Fix**

- Add contrast overrides for surface2 backgrounds in LCARS theme
- Fix prop-metric and map-center buttons with explicit background colors
- Fix LCARS clock panels — blue-bell background, gold border, black text for readability

---

## v0.22.3 (2026-02-05)

**LCARS Theme Polish**

- Restyle LCARS header as canonical Drexler elbow + thin bars layout
- Fix LCARS elbow sizing, z-index stacking, and content clipping
- Add LCARS-specific animations and hover/active state colors
- Gold callsign text, firm min-width constraints, no-shrink flex

---

## v0.22.2 (2026-02-05)

**Version Regression Fix**

- Fix version collision from parallel development — bump to resolve merge conflict
- Fix LCARS theme text contrast (shared)

---

## v0.22.0 (2026-02-05)

**Theme Engine + Built-in Presets (P8.1 Phase 1)**

- Add **theme engine** — CSS variable swapping with `applyTheme()` on `:root`
- Add **Default theme** — existing dark color scheme packaged as theme object
- Add **LCARS theme** — Star Trek TNG-inspired orange/blue/purple palette with rounded pill shapes
- Add **HamClock theme** — dark background with green/cyan familiar to HamClock users
- Add theme persistence via `hamtab_theme` localStorage key
- Add **Appearance tab** in config modal with visual theme swatches
- Add per-theme `bodyClass` for CSS shape overrides (`.theme-lcars`, `.theme-hamclock`)

---

## v0.21.5 (2026-02-05)

**OpenAPI / Swagger API Documentation**

- Add OpenAPI 3.0 spec (`openapi.yaml`) documenting all `/api/` endpoints
- Add Swagger UI at `/api/docs` for interactive API exploration
- Add `swagger-ui-express` and `yamljs` dependencies

---

## v0.21.4 (2026-02-05)

**Merge Conflict Resolution**

- Version bump after merging parallel development work

---

## v0.21.3 (2026-02-05)

**VOACAP Real-Time K-index Corrections**

- Add real-time K-index degradation to VOACAP predictions — reliability reduced during geomagnetic storms
- Feedback relay through hamtab.net for lanmode installations ([#97](https://github.com/stevencheist/HamTabv1/issues/97))
- Remove VOACAP debug logging from production

---

## v0.21.2 (2026-02-05)

**VOACAP Container Performance**

- Fix VOACAP matrix timeout on Cloudflare container — reduce target count, increase timeout to 180s
- Add `fallbackReason` field to `/api/voacap` response for debugging

---

## v0.21.1 (2026-02-05)

**VOACAP Bridge Diagnostics**

- Add `/api/voacap/status` diagnostics endpoint — shows engine availability, spawn attempts, last error, uptime
- Fix silent error swallowing in VOACAP bridge startup

---

## v0.21.0 (2026-02-05)

**Keyless ISS Tracking + SGP4 Orbit Path**

- Replace N2YO API dependency for ISS with client-side SGP4 orbit propagation via satellite.js
- Add ISS orbital ground track line on map
- ISS position updates without requiring an N2YO API key

---

## v0.20.2 (2026-02-05)

**VOACAP Client Retry**

- Client retries VOACAP fetch every 30s when server returns simplified model (Python still loading)

---

## v0.20.1 (2026-02-05)

**VOACAP Cache Tuning**

- Reduce simplified VOACAP response cache from 1 hour to 30 seconds
- Non-overlapping widget layout with collision detection ([Phase 8](https://github.com/stevencheist/HamTabv1/blob/main/ROADMAP.md))
- Responsive modal sizing — viewport-relative with `min(92vw, XXpx)` pattern
- Operator info section in header made larger and bolder

---

## v0.20.0 (2026-02-05)

**VOACAP Bridge Resilience**

- Add persistent respawn loop — retries every 30s for 5 minutes if Python isn't ready at startup
- Handles container environments where Python/numpy may load slowly

---

## v0.19.2 (2026-02-05)

**VOACAP Startup Pings**

- Retry startup pings for 30s to handle slow Python init in containers (numpy import can take 10-20s)

---

## v0.19.1 (2026-02-05)

**VOACAP Batch Predictions**

- Batch all 24h × N-target predictions into single IPC call (`predict_matrix`)
- Eliminates 144+ separate stdin/stdout round-trips per request
- Fixes timeout issues on slower hardware

---

## v0.19.0 (2026-02-05)

**VOACAP Integration via dvoacap-python (P3.1)**

- Add **VOACAP bridge** (`voacap-bridge.js`) — manages Python child process for real HF propagation predictions
- Add **VOACAP worker** (`voacap-worker.py`) — JSON-RPC over stdin/stdout using dvoacap PredictionEngine
- Auto-detect Python 3.11+ (`python3.13` → `python3.12` → `python3.11` → `python3` → `python`)
- Auto-add user site-packages to `PYTHONPATH` for `pip install --user` installs
- Simplified server-side fallback model when Python unavailable
- Revert SNR thresholds to ITU standard (CW: 39 dB, SSB: 73 dB, FT8: 2 dB)

---

## v0.18.0 (2026-02-04)

**REL Heatmap Propagation Overlay**

- Add **REL heatmap overlay** — canvas-drawn reliability map showing propagation to every point on Earth
- Add **circle overlay** — concentric range rings scaled by reliability percentage
- Color-coded gradient from red (poor) through yellow to green (excellent)
- Configurable power, mode, takeoff angle, and path type cycle buttons

---

## v0.17.0 (2026-02-04)

**VOACAP DE→DX Widget Redesign**

- Redesign HF Propagation widget as **VOACAP DE→DX** — 24-hour × 8-band reliability matrix
- Color-coded cells (red/yellow/green) with reliability percentages
- Click any cell to see SNR, mode, and hop count
- Interactive parameter buttons: Power (5W/100W/1kW), Mode (CW/SSB/FT8), TOA (3°/5°/10°/15°), Path (Short/Long)
- Overview mode (multi-target average) and single DX target mode (click spot on map)
- Dark cell gaps and outlined now-marker for readability

---

## v0.16.1 (2026-02-04)

**Config Modal Redesign ([#96](https://github.com/stevencheist/HamTabv1/issues/96))**

- Reorganize settings into **3 tabs**: Station, Display, Services
- Modal capped at 80% viewport height with scrolling — OK button always reachable
- Server PID file for clean process management

---

## v0.16.0 (2026-02-04)

**Config Modal Tabs**

- Tab-based config modal with Station / Display / Services sections
- Scrollable content area with responsive sizing

---

## v0.15.0 (2026-02-04)

**Widget Close Buttons**

- Add close (X) button to widget headers for quick hide/show

---

## v0.14.0 (2026-02-04)

**Units, My Spots, Long Path**

- Add **units toggle** — metric (km, °C) / imperial (mi, °F) in config
- Add **"My Spots" highlighting** — gold highlight when your callsign is the activator
- Add **long path display** — dimmer dashed geodesic line on map
- Add table column sorting — click headers to sort by callsign, freq, mode, time, age

---

## v0.13.0 (2026-02-04)

**PDF User Guide + Documentation System**

- Add user guide build system (Markdown → PDF via Puppeteer)
- Content covers all widgets, data sources, filters, configuration, and troubleshooting
- Screenshots directory structure for widget and UI documentation

---

## v0.12.0 (2026-02-04)

**PSKReporter Integration**

- Add PSKReporter spot source with "Live Spots" — shows where your signal is being received
- Map paths from DE to receiving stations

---

## v0.10.0 (2026-02-04)

**Per-Band Propagation Predictions**

- Add per-band reliability percentages based on solar data
- Color-coded band condition predictions

---

## v0.9.0 (2026-02-04)

**Advanced Features**

- Multi-satellite tracking with N2YO API
- Enhanced filter system with band, mode, country, state, grid square
- Multi-source spot integration (POTA + SOTA + DXC)

---

## v0.6.0 (2026-02-03)

**GitHub Releases Update Checker**

- Replace git-based update checker with GitHub Releases API
- Works without git installed (zip downloads, scp deploys)
- Green dot indicator when update available, one-click apply

---

## v0.2.0 (2026-02-03)

**Solar Images + Moon Phase**

- Add SDO solar images with animated time-lapse frame cycling
- Add canvas-drawn moon phase disc with illumination percentage
- Add Raspberry Pi install script (`install.sh`)
- Save WU API key to .env from browser config

---

## v0.1.0 (2026-02-03)

**Version Tracking**

- Add build-time version injection via esbuild `define`
- Split app.js into ES modules with esbuild IIFE bundling
- Version displayed in header

---

## v1.0.0 → v0.1.0 (2026-02-03)

**Initial Release**

- POTA activations dashboard with Express backend
- Leaflet map with dark tiles and clustered markers
- Solar indices widget (SFI, sunspots, A/K index, X-ray)
- HF band conditions in header
- Lunar / EME widget with moon phase and path loss
- Weather integration (NWS + Weather Underground)
- Day/night terminator (gray line) overlay
- Draggable, resizable widgets with localStorage persistence
- Self-signed TLS for LAN HTTPS access
- Security hardening (helmet CSP, rate limiting, SSRF prevention, XSS prevention)
