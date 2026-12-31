# Changelog

Changes to the Ragtime fork with bundled Data2G for macOS. Dates use
America/New_York. Entries summarize this fork's packaged releases; the
upstream projects retain their own histories.

## 0.6.0 beta 2 — 2026-12-31

- Update the bundled modem to stable Data2G 1.0.1 (`e6f22a5`), including
  upstream receiver, session, transmit and CPM performance fixes.
- Open on Broadcast. Auto-started plugin tabs initialize in the background,
  including delayed Propagation startup; ordinary tab navigation remains available.
- Match Data2G's constellation shading: dim faded carriers and mark failed
  codewords amber, retaining live previews and decode-attempt telemetry.
- Preserve macOS audio recovery, frequency entry/presets, logs, branding,
  About details and all three packaged plugins.

## Local update — 2026-12-18

- Adopt official Data2G 1.0.0-beta4 HF (`ed91028`) in bundled Ragtime.
- Include upstream disconnect/abort fixes, the updated mode predictor,
  receiver/front improvements and compact broadcast framing.
- **Broadcast compatibility changes from previous 1.0 betas.** Ragtime
  broadcast peers must upgrade together. Connected-session compatibility
  with beta3 is retained upstream.
- Keep the current Ragtime, Sotto, macOS audio recovery, Ear, Modem Monitor,
  editable frequency controls, settings/logs and three packaged plugins.

## 0.6.0 beta 1 — 2026-12-12

- Integrate upstream Ragtime 0.6.0-beta (`a26e635`), including bandwidth-aware
  frequency presets, QSY/QRT, antenna-tuner controls, languages, phone/desktop
  support, local control socket and broadcast-format fixes.
- Restore built-in Mac microphones/speakers hidden by stale radio-card memories;
  active radio devices and remembered external radio cards remain excluded.
- Preserve manual frequency entry, preset comments, TextEdit, Clear buttons,
  session logs, branding, About revisions/date and all three packaged plugins.
- Enable the built-in Data2G monitor's live preview while open, stop it when
  closed, and show waiting-for-audio/stopped-engine diagnostics.
- Keep Data2G 1.0.0-beta3 HF (`5bd22dd`); it is incompatible with beta1/beta2.

## 0.5.0 beta 5 — 2026-12-11

- Update the built-in HF modem to upstream Data2G 1.0.0-beta3 (`5bd22dd`).
- Include its OFDM cell/interleaver permutation, smooth transmit look-ahead
  limiter, forward-format broadcast handling and ARQ reply/hold fixes.
- **On-air incompatibility:** beta3 cannot communicate with beta1 or beta2,
  although its HF protocol number remains 16. Upgrade both ends together.
- Preserve Ragtime, Sotto, frequency controls, Ear, Modem Monitor, logs and
  the Radio Arcade, pixelQSO and Ragtime Prop plugins.

## 0.5.0 beta 4 — 2026-12-11

- Add Ragtime Prop 0.1.13 (`d809147`) alongside Radio Arcade and pixelQSO.
- Include its pinned resvg-py 0.5.0 macOS renderer and original notices;
  native Propagation charts use the private Python without a system install.
- Preserve plugin Off preferences, user-plugin precedence and per-edition data.
- Keep the current Ragtime release, Data2G beta2, Sotto, UI and radio controls.

## 0.5.0 beta 3 — 2026-12-10

- Verify both editions include the latest published Ragtime release, 0.5.0-beta.
  Unreleased main-branch changes are not included in this release-based build.
- Update bundled Data2G to 1.0.0-beta2 (`b1d6df4`), including stopped-audio
  recovery, PTT/shutdown fixes and updated receive-mode reporting.
- Add pixelQSO 0.3.4 from its checksum-verified Ragtime plugin release alongside
  Radio Arcade, using the private Python runtime. Preserve plugin Off choices.
- Keep distinct loopback editor-bridge ports and receive caches for each edition.
  The optional standalone pixelQSO editor is not installed by this update.

## 0.5.0 beta 2 — 2026-12-03

- Include Radio Arcade 0.3.3 (`6f7b89e`) and private Python 3.13.18 in both apps.
  Native plugin tabs need no separately installed Python or Qt. Preserve
  each edition's game data and plugin on/off preference; installed copies
  override the read-only packaged plugin.
- Update the bundled Data2G engine and external-host validation to
  1.0.0-beta1 (`65ef62d`): streaming transmit audio, faster TX preparation,
  fixed per-mode transmit gain and the upstream clipping fixes.
- Retain protocol 16. Official Data2G 0.6.x uses protocol 15 and is incompatible;
  our prior `770c594` development snapshot already used protocol 16 despite
  its 0.6.0 version label.
- Update Sotto provenance to latest `d98494b`; only watermark tooling changed
  since the previous speech-codec pin, with the voice API and format retained.
- Preserve Ragtime 0.5.0, frequency/CAT controls, history, logs, Ear, About,
  icons and startup; standalone continues to use an external modem.

## 0.5.0 beta 1 — 2026-12-03

- Integrate Ragtime 0.5.0-beta through upstream `ef6cd5f`.
- Include optional PSKReporter spotting and live reception feed, off by default.
- Include plugin Globus layers, hover/click/menu support, and burst-yield fixes.
- Preserve macOS manual frequency entry and presets, Clear/history, logs,
  startup/branding and Help > About with build date and component revisions.
- Retain Data2G 0.6.0 HF (`770c594`) for the bundled engine and external-host
  validation, and Sotto `da438c7` for voice. These dependency pins are unchanged.

## 0.4.0 beta 7 — 2026-12-02

- Integrate Ragtime upstream `8e33a5c`: plugins, spelling, idle CPU improvements,
  updated Hand-window scheduling and plain KISS support.
- Update sotto to `da438c7`, replacing Codec2 with its MIT core and BSD kissFFT.
- Preserve manual CAT entry, frequency presets, Clear, history search, logs,
  branding, startup animation and the separate macOS app settings.
- Keep About under Help with build date and component revisions.
- Bundle Data2G 0.6.0 HF (`770c594`), protocol 16. On-air compatibility with
  Data2G 0.5.x is intentionally broken upstream; retain the older app for rollback.
- Preserve the built-in modem monitor, native audio and RX/TX Ear taps.

## 0.4.0 beta 6 — 2026-11-26

- Keep About under Help on macOS and show the build date, with plain
  component revisions and developer credits.
- Integrate upstream Ragtime through `b4ba6e5`: optional history Search,
  read-only past sessions, retained/paged chat history and background picture decoding.
- Add upstream FlexRadio network support and Ear controls for notch frequency,
  IF SHIFT, and FT-891 filter widths; retain manual CAT entry and presets.
- Include upstream seal/Hand-window scheduling and gearshift text fixes.
- Update built-in Data2G HF to `6dafe77`: carrier-resistant BUSY detection,
  CPM receiver improvements, robust session starts/disconnects and KISS compatibility fixes.
- Retain sotto `e707134`, the upstream-recommended speech codec. Later sotto
  commits add watermark tools and do not change the bundled speech codec.
- Preserve persistent Clear across paged/rolled history and temporarily show
  cleared history only for an explicit Search review. Queued messages remain visible.
- Keep the bundled modem monitor, RX/TX Ear, audio devices, startup/icon,
  plain About revisions, logs and macOS controls.

## 0.4.0 beta 5 — 2026-11-24

- Update built-in Data2G to `95c94b1`, including carrier-aware CPM noise
  floors/SNR estimates and receive-preview/lock-reporting corrections.
- Explicitly require the HF modem profile and 8 kHz audio contract. Upstream's
  new FM profile remains separate; the HF protocol stays at version 15.
- Verify Ragtime `00ac994` and sotto `e707134` remain current upstream.
- Remove absolute Homebrew search paths from packaged transitive libraries.
- Preserve the modem monitor, RX/TX Ear tap, CAT controls, voice, logs,
  persistent Clear behavior and the bundled app's independent identity.

## 0.4.0 beta 4 — 2026-11-23

- Show each component's revision code alongside its version in About.
- Validate prebuilt macOS codec revisions and include the matching codec
  and provenance in the app bundle.
- Integrate Ragtime upstream through `00ac994`, retaining the macOS UI,
  startup animation, manual CAT entry, clear controls, logs, and bundled modem.
- Update built-in Data2G to `9894b63`: receiver acquisition improvements,
  noise/SNR estimation fixes, and session turnaround/control-reply fixes.
- Update sotto to `e707134`, with v3.10 encoder pitch improvements while
  retaining v3.8 voice frame formats. The TTS prototype is not bundled.

## 0.4.0 beta 3 — 2026-11-21

- Add a brief macOS startup animation with a rotating Earth and streaming
  binary digits. It closes after 2.8 seconds, supports click/Esc to skip,
  and uses a still frame with macOS Reduce Motion. The badge-free title reads
  "Ragtime" with "for macOS +Data2G" underneath.
- Keep the frequency entry at a fixed width while sizing the preset popup
  to show full comments. File reloads wait until the popup is closed.
- Add transparent color and monochrome Earth logos for video overlays,
  available in the source assets folder and a separate branding ZIP.

## 0.4.0 beta 2 — 2026-11-21

- Use upstream's 12 frequency defaults and show per-frequency comments in
  the macOS preset dropdown. Untouched legacy defaults upgrade automatically;
  custom lists, manual entry, and CAT confirmation are preserved.
- Replaced the macOS icon with the approved glass Earth and binary fade,
  with Data2G and smaller Ragtime text inside one badge.
- Updated the README screenshot to show the ordered frequency menu.

## 0.4.0 beta — 2026-11-21

- Show About's developers as plain names and callsigns, with no dropdowns
  or contribution descriptions.
- Open frequency-list editing in the default graphical macOS text editor
  instead of launching nano in Terminal.
- Integrated upstream Ragtime 0.4.0, retaining the bundled Data2G modem
  and editable Enter-to-tune frequency field.
- Added the upstream hot-frequency menu and wheel tuning. On macOS it
  shares the existing frequency file and confirmation path; CAT VFO/PTT
  checks remain in place.
- Replaced About's licence expander with a plain `License: MIT` line.
  Ragtime's upstream MIT licence is unchanged.
- Replaced the maple-leaf icon with an Apple silhouette using the same
  teal pixel treatment, dark background, and Data2G badge.

## 0.3.1 beta 6 — 2026-11-21

- Integrated upstream Ragtime through `6cde44e`, including macOS desktop
  fixes, background-message notifications, and explicit session disconnect
  when the app quits.
- Updated bundled Data2G to `759ea35` (v0.5.3 plus configuration-discovery
  fixes). Added a regression check that standalone configuration files
  cannot override the embedded modem's explicit arguments.
- Kept sotto v3.8 at `598f1bc` and preserved the built-in modem, audio-device
  reservations, RX/TX Ear tap, frequency entry, modem monitor, logs,
  persistent Clear controls, roll-call fix, custom icon, and rigctl tools.
- Integrated upstream macOS audio and codec tests, while retaining the
  bundled modem's audio bridge. The external-modem build uses upstream's
  native Core Audio backend.
- Improved codec lookup after relocation and normalized copied libraries'
  install names to keep the macOS bundle self-contained.
- Validation: 53 integrated regression tests, 11 targeted external-profile
  checks, and an application GUI smoke test passed. Verified the packaged
  signature, codec round trip, icon, rig tools, and library dependencies.

## 0.3.1 beta 5 — 2026-11-20

- Enabled roll calls immediately after the built-in modem connects,
  without first requiring reception of another station.
- Preserved capability detection and ordinary check-in fallback for
  external modems.
- Removed the developer-specific Hand-support warning and tooltip text;
  clear stale fallback notices after a successful roll-call check-in.

## 0.3.1 beta 4 — 2026-11-20

- Updated sotto v3.8 to `598f1bc`, retaining desktop encoder/decoder and
  frame compatibility. The upstream revision adds a slim encoder and table
  hooks for embedded hardware.
- Made the macOS frequency control editable: entering `7100` in kHz and
  pressing Enter tunes to 7.100 MHz. Explicit Hz, kHz, and MHz units work.
- Kept CAT readback active without overwriting an unfinished entry;
  Escape restores the radio reading. Preset selection remains available.

## 0.3.1 beta 3 — 2026-11-19

- Added receive/decode history to the modem monitor, showing UTC time,
  mode/codewords, SNR, and Data2G's OK, Lost, Undecoded, or Incomplete result.
- Retained every burst returned in a poll, with the newest 500 rows and a
  Clear button. Automatically fit the columns when the window resizes.

## 0.3.1 beta 2 — 2026-11-19

- Updated upstream Ragtime, bundled Data2G to v0.5.3 (`ede34e7`), and sotto
  v3.8 to `6686fe4`.
- Added editable macOS frequency presets, confirmed-frequency persistence,
  and active-VFO handling for Hamlib and rigctld-compatible servers.
- Added persistent Recent Work clearing without deleting archived logs.
- Matched the built-in modem's transmit-audio and Auto ALC limit to
  Data2G's 0 dB maximum.
- Listed the Ragtime, Data2G, and sotto versions in About.

## 0.3.1 beta — 2026-11-15

- Integrated upstream Ragtime 0.3.1 and upstream picture-preview and
  broadcast-repair fixes, preserving the bundled macOS modem integration.

## 0.2.0 beta 2 — 2026-11-15

- Updated Data2G's Hand timing and handling of expired roll-call windows.
- Moved the Data2G constellation and modem telemetry into a separate
  monitor window to keep the main window uncluttered.

## 0.2.0 beta — 2026-11-14

- Initial Apple Silicon macOS app with built-in Data2G and sotto voice.
- Added Core Audio/TCI integration, macOS voice devices and Ear support,
  Hamlib/rigctld control, and packaged rigctl tools.
- Added the macOS app icon, chat/session logging, broadcast clearing,
  and ZIP/DMG downloads.
