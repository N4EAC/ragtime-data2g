# Data2G beta3 macOS integration

This update adopts the exact upstream `v1.0.0-beta3` engine, commit
`5bd22dd0fb6b63e252f822f604f48cdb98e7f70c`. No upstream modem code is changed.
The bundled edition continues to use HF, miniaudio and Ragtime-owned Hamlib/PTT.
The standalone Data2G GUI keeps its own settings and Hamlib/TCI support.

Upstream explicitly declares incompatibility with beta1 and beta2. HF's protocol
constant is still 16; the release and engine revision, not that constant alone,
identify the new format. All communicating stations must upgrade together.

The release changes OFDM cell/interleaver permutations to distribute codewords
across carriers and repeated symbols, adds a smooth look-ahead transmit limiter,
and fixes ARQ reply holds and handling of newer broadcast formats. These are
upstream improvements, not a measured promise of fewer resends on this station.

Validation covers the native GUI/host suite, Ragtime tests, regenerated beta3
receive audio for Modem Monitor, command/KISS startup, HAND expiry, CAT controls
and packaged plugins. Hardware RF and Auto ALC need a separate on-air check.

Source: https://github.com/arodland/Data2G/releases/tag/v1.0.0-beta3
