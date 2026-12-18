# Data2G beta4 in bundled Ragtime

Use official `v1.0.0-beta4`, commit
`ed910284f53592f286f74bbf2b9516fc6ce95e19`, with its native HF code unchanged.
This continues the existing 1.0 beta line. Stable 0.6.2 is a maintenance
release on protocol 15 and is not the modem selected for this bundle.

Beta4 changes broadcast framing, so Ragtime broadcast peers must upgrade.
Upstream describes this compatibility break as broadcast-only; connected
ARQ sessions retain beta3 compatibility. The HF protocol number is still 16
and alone is insufficient to identify broadcast compatibility.

The release includes disconnect/abort fixes, updated mode selection,
receiver/front improvements, compact broadcast frames and extended host
status reporting. Ragtime 0.6.0's key/value status parser already handles
mode-tagged BCAST HEARD lines. Keep the existing Ragtime source, Sotto and
plugin versions while testing this modem update.

Validate upstream native tests, Ragtime regression tests, real TCI loopback
startup, HAND expiry, beta4-generated CPM/OFDM monitor signals and packaged
plugins. Use private profiles and silent audio benches, without RF.

Source: https://github.com/arodland/Data2G/releases/tag/v1.0.0-beta4
