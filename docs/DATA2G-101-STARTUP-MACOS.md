# Stable modem and Broadcast startup

The bundled app uses official Data2G v1.0.1, commit
`e6f22a50d6c42ac737b74a7e761cab526595fc76`, with upstream native HF code unchanged.
Ragtime remains based on its 0.6.0 release and retains the packaged Sotto and
three plugins. Modem 1.x is incompatible on air with the old 0.x series.

Plugins started by the initial scan create their tabs in background. The
notebook therefore stays on Broadcast, or on a different page the operator
selected while a plugin was still loading. Selecting a plugin tab, opening
its notice/card, or invoking its menu/globe action enables its normal focus
requests. No startup timeout or repeated forced selection is used.

The real-app regression starts all packaged plugins and checks Broadcast is
selected, Propagation can be selected normally, a delayed plugin leaves Session
selected, and stored Off preferences and user-plugin overrides are retained.

The modem monitor carries the native constellation's per-symbol confidence,
failed-codeword flags and codeword counts. Its opacity formula and amber
failure colour follow Data2G's native plot, retaining CPM tone shading and live
receive/decode telemetry.

Notebook event bindings use wxWidgets-managed lifetimes, and a plugin closing
its pipe is handled as a write error rather than terminating Ragtime. The
regression also starts an immediately exiting plugin.

The release build refreshes the generated dependency cache for current wxWidgets
3.4 and Homebrew image libraries. Validation: all 34 native modem tests passed. The first full Ragtime run had
85 passes and one optional spell-backend skip. A later full run had 84 passes,
one skip and an intermittent timeout in the unchanged macOS kept-rows GUI test;
that test passed in isolation. All nine focused plugin/shutdown tests passed
after the final fixes. Packaged startup checks passed three instrumented runs,
including Broadcast, manual Propagation navigation, delayed-plugin focus and
an immediately exiting plugin. An earlier packaged check timed out without a
stack trace; diagnostic phase logging and slow-process sampling were added for
future investigation. This remaining intermittent GUI-test timeout is not
claimed resolved.

Frequency/About, live CPM/OFDM monitor, TCI startup, and HAND expiry loopback
checks passed. RF/ALC hardware tests are separate from these silent tests.
