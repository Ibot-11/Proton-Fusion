# Proton-Fusion

Autodesk Fusion runtime based on **official Proton Experimental**. The maintained
branch is `main`. The fork fixes stale last-frame rendering of offscreen Win32
child windows, Qt panel handling and preferred UI language support through Wine.

**[Deutsche Untersuchung und Ergebnisse](fusion/docs/UNTERSUCHUNG.de.md)** ·
[Fusion launcher integration](fusion/docs/INTEGRATION.de.md) ·
[Build and test](fusion/docs/BUILDING.md) ·
[Upstream updates](fusion/docs/UPDATING.md) ·
[Original Proton README](README.upstream.md)

## Current approach

The runtime also manages Fusion's persistent Qt tool panels directly in Wine,
implements `bcp47langs.GetUserLanguages`, and owns the Fusion DLL/graphics defaults.
The Fusion launcher pins a manifest-verified build instead of selecting stock
Proton or injecting the former Vulkan/panel helpers. Versioned local installation
and complete SDK packaging share the same runtime manifest contract.

New large Qt tool panels with buffered GDI content remain transparent until
their first drawing operation has been flushed. This prevents an empty black
panel flashing at Qt's temporary center position before its layout is ready.
The reveal follows the owning window's message loop; no fixed delay is used.
Panels that switch to a GPU client, including Insert Fastener's catalog, release
the guard when that client is created. Existing GPU clients cannot arm the GDI
guard again. This covers client creation as well as later client attachment.

The X11 driver handles disappearing Damage resources and RandR CRTCs during
window destruction, minimize/restore and monitor reconfiguration. Failed Damage
subscriptions are discarded; stale cleanup and notification requests are safe.
Missing CRTCs follow Wine's existing missing-monitor paths. The same specific
`RRGetCrtcInfo`/`BadRRCrtc` error is also handled when Mesa submits an unchecked
XCB query and Xlib delivers its error outside Wine's scoped query. Other X11
protocol errors retain their normal handling.

Wine's normal child-surface copy can run before Mesa/Xwayland has updated the
offscreen source drawable. The Fusion patch subscribes to **XDamage** on actual
offscreen Vulkan surfaces and repaints after source damage through the window
owner's event loop. It does not wait for an entire GPU queue, intercept Vulkan
presentation, depend on a DXVK-owned fence, or select windows by pixel size.

The native-event identity is checked against Wine's live surface list under its
existing lock. Subscriptions are removed on detachment, destruction, and a
transition back to onscreen rendering. Missing runtime XDamage support falls
back to upstream behavior. `WINE_FUSION_CHILD_DAMAGE=0` disables the fix;
`WINEDEBUG=+fusion` shows diagnostics.

## Evidence and scope

On RX 7900 XTX / Mesa RADV 26.2.5 / Xwayland, the initial integrated prototype
passed **370/370 burst-and-idle series** with no stale last frame at 30 or 200 ms.
Cases include discard and flip swapchains, a 384x384 viewport, resize/minimize,
GPU load, and FIFO. Stock controls reproduced the bug; disabling the patch
restored it. Results are recorded in `fusion/validation/2026-10-31.json`.

The initial 2026-11-02 X11 fault suite covered Damage and Wine's direct RandR
queries (`fusion/validation/2026-11-02-x11-errors.json`). A later background crash
showed that this missed Mesa's unchecked XCB path. The extended suite injects a
real invalid CRTC into Mesa RADV as well. Both paths recover rendering; unrelated
`BadAtom` and a different RandR request with `BadRRCrtc` must remain fatal. See
`fusion/validation/2026-11-02-xcb-randr.json` for the extended results.

The Insert Fastener regression reproduces a rendered GPU panel remaining at
zero opacity in the previous build. The corrected build reveals it for GPU
clients created before or after showing the panel. GDI first-paint, subsequent
alpha, deliberately black content and resize/minimize frame tests still pass.
See `fusion/validation/2026-11-04-gpu-panel-visibility.json`.

On 2026-12-09, the fork was updated onto `experimental-11.0-20261203b`
(`9b2d233cff80aa4070bcd0b75eb784bee7d691e4`) and re-validated across all four
regression suites: the 11-case D3D11 child-present suite (stock controls
reproducing stale frames, all patched cases at 0 stale frames), `bcp47langs` and
persistent Qt panel probes, GDI and GPU first-paint visibility probes, and the
7-case X11/RandR fault injection suite. Results are recorded in
`fusion/validation/2026-12-09-upstream-update.json`.

The local runtime
uses host-built x86_64 Unix modules on the matching official runtime. Native
module CI and a manual complete SDK build workflow are included. Real Fusion
interaction has been checked on the local AMD/Mesa setup, including the corrected
Extrusion panel opening. The panel, language and 40-series resize/minimize
regressions passed. Results are in `fusion/validation/2026-10-31-first-paint.json`.
Other GPU vendors, cross-process surfaces, and a complete portable/32-bit build
still require validation. See the investigation for the retained immediate
copy, event-loop dependency, and alternatives.

## Pinned upstream

| Component | Commit |
|---|---|
| Proton Experimental (`experimental_11.0`) | `9b2d233cff80aa4070bcd0b75eb784bee7d691e4` |
| Wine | `9e1b158b072aa45e46e316b60cfac44dedeaed3b` |
| DXVK | `9e57fa0b2c5b495ba1c890017d659935e5f1df65` |

The Wine submodule remains upstream-pinned; the downstream changes live in
`fusion/patches/wine/`. Apply them with `python3 fusion/scripts/prepare.py`.
Check for a new base with `python3 fusion/scripts/check-upstream.py`.
Updates do not happen automatically.

Proton and its components retain their upstream licenses. Fusion-specific
scripts/tests/docs are MIT; Wine patches are LGPL-2.1-or-later. Autodesk Fusion
is proprietary and is not included.
