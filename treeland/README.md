# treeland packaging notes

Upstream: https://github.com/Fedora-Remix-DDE/treeland-enhanced  
Source used by this spec: **Fedora Remix maintenance fork, not direct linuxdeepin upstream**  
Spec: `treeland.spec`

> **Not direct upstream / 非直接上游.** The source archive comes from
> `Fedora-Remix-DDE/treeland-enhanced`, a Fedora-oriented Treeland tree with
> the wlroots/waylib integration used by this Remix. It is not the direct
> `linuxdeepin/treeland` repository. The spec pins a commit from that fork.

Pinned commit: `d8e57fe45f9fba040e069ae9514cc74dfb0e30a6` (`d8e57fe`),
packaged as `treeland 0.12.6-4.20261226gitd8e57fe`.

The fork is rebased onto [`linuxdeepin/treeland` master (`5cdc6ef05`)](https://github.com/linuxdeepin/treeland/commit/5cdc6ef05bd01ce3ba6c0bbf53986c964debb993). The update adopts upstream's force-render damage handling, three-argument output commit-job callbacks, output-group migration/invalidate ordering, XWayland `_NET_WM_ALLOWED_ACTIONS` support, the `user@.service.d/treeland.conf` drop-in and session-stop shutdown behavior; local commits are rewrapped on top. Upstream text-input focus lifecycle, persistent input popups, F_CursorRect-gated popup placement and IM candidate panel repositioning are adopted directly; the local input-method additions cover seat keyboard-filter routing, session isolation and socket recovery, and caret/window geometry tracking across outputs.

## Fork delta

0.12.6 使用上游的 Qt Quick 损伤树、按输出的帧调度、缓冲区历史及 DConfig 调试开关，
并适配 Qt 6.12 的私有 ABI 与 QRhi。Vulkan 和原生 GLES2 默认启用局部重绘；
设置 `WAYLIB_DAMAGE=off` 可回退到完整绘制。显式 Vulkan 后端与自动选后端的策略仍分属两个提交。

启动器独立缓存壁纸模糊，翻页时可复用；壁纸、尺寸或效果参数改变时刷新。窗口背景模糊
仅在采样内容和映射可确认不变时复用快照；背景损伤、未知渲染范围、重采样或输出恢复时重新抓取。
RPM 另行应用的补丁仅修正锁屏标志的备用资源地址。

The fork carries the Fedora/Treeland work that upstream does not have:

- Vulkan rendering for Qt Quick, selectable with `WLR_RENDERER=vulkan`;
- automatic renderer selection that prefers Vulkan, then hardware GLES2
  and finally Pixman, while honoring explicit overrides and skipping
  pre-1.3 NVIDIA devices on the automatic Vulkan path;
- Qt 6.12 scene graph and QRhi adaptations for upstream partial redraws,
  including nested layer rendering and texture retirement;
- backend-specific backdrop textures and synchronization, mirror source
  changes that preserve window ownership, and rollback of rejected layouts;
- X11 layer and transient ordering using upstream's stacking helpers,
  oversized popup bounds and classification of untyped transient menus;
- fractional DPI handling for Electron/Chromium via XSETTINGS
  `Gdk/UnscaledDPI`;
- input-method seat keyboard-filter routing, session isolation, IME socket
  reconnection and caret/window geometry tracking across outputs, on top of
  upstream text-input and input-popup lifecycle fixes;
- Show Desktop cancellation scoped to the windows it hid, with activation
  revalidation when modal dialogs or focus owners change;
- pointer-drag hover/release handling and drag-icon teardown tied to
  `wlr_drag_icon` rather than the client `wl_surface`;
- generic Vulkan DMA-BUF texture modifier max-extent filtering folded into
  `feat(vulkan): enhance the Vulkan backend`: query each advertised modifier
  with the exact dde-wlroots import parameters (external DMA-BUF memory,
  DRM format modifier, `SAMPLED|TRANSFER_SRC` usage and mutable-sRGB format
  list with non-mutable fallback), require `IMPORTABLE`, and drop only
  modifiers strictly dominated in width and height by another modifier of the
  same format; stale surface-buffer rejection after a failed import also
  avoids large-window corruption;
- wl_pointer implicit-grab preservation across Qt hover changes and
  enter-serial validation for cursor-shape/`set_cursor` requests;
- partial `ext-background-effect-v1` blur regions and cached Launchpad wallpaper effects;
- the cursor-provider sampling crash fix folded into
  `feat(vulkan): enhance the Vulkan backend`: `CursorTextureProvider`
  forwards `hasTexture()` to its proxy, stale proxies are cleared when
  switching back to image cursors, cursor provider cleanup handles a missing
  window, and `prepareTextureSampling()` validates and caches the effective
  `QSGTexture`/`QRhiTexture`/wlroots texture before use;
- audited Vulkan/QRhi and QML hardening in the QML/Vulkan commit: signaled frame-fence
  SYNC_FD export handling, retained capture targets through deferred Vulkan
  retirement, `n_ignore_locks` accounting for clientSamples, Qt/wlroots
  device/queue validation, exact enabled instance extensions, fail-closed
  software/GPU renderer conflicts and 10-bit copy mismatches, QPointer-context
  blitter callbacks, serialized-format damage-clear pipeline cache, plain-text
  rendering of client titles/appIds, bounded appId configuration caches, and
  the lock-screen DTK Vulkan workaround;
- the pointer implicit-grab fix and cursor enter-serial validation merged into
  one `fix(seat)` commit;
- skip sessions whose shutdown has started when fanning out XSettings scale
  updates, preventing a queued apply() from racing XWayland teardown and raising
  SIGPIPE during logout/relogin;
- client-triggered Wayland protocol lifetime hardening: non-owning
  `wl_resource` references are tracked with `WlResourceDestroyWatcher`,
  detached seat/surface objects become inert and are skipped by lookup,
  wallpaper surfaces carry a real wlroots role object, layer-shell extension
  objects die with their wl_surface, invalid capture masks fail with
  `source_failed(other)`, and bare text-input surfaces are ignored safely;
- explicit `qt6-qt5compat` runtime requirement for DTK QML effects;
- CRTC mode resynchronisation after VT switches.

## 补丁说明 / Patches

### Patch0: [`03-fix-logo-resource-url.patch`](03-fix-logo-resource-url.patch)

把 `DSysInfo::distributionOrgLogo()` 的备用地址从 `:/dsg/logo.svg` 改为
`qrc:/dsg/icons/logo.svg`。当发行版没有提供透明标志时，QML 能找到内置 SVG，
避免锁屏或登录界面出现空白标志。

The lock screen now passes `qrc:/dsg/icons/logo.svg` instead of
`:/dsg/logo.svg` as the fallback to `DSysInfo::distributionOrgLogo()`.
If no transparent distribution logo is available, QML can load the
embedded SVG rather than leaving the greeter logo blank.

## Build notes

The bundled Waylib requires Qt 6.12 or newer, including the Qt Quick and Qt GUI
private development packages. Treeland also builds against `dde-wlroots-devel >=
0.20.2-16` and the DTK declarative/system settings modules. The spec uses
`pkgconfig(udev)` to locate the backlight helper and rules directory. DDM starts
Treeland for the greeter and the user session.

## Aurora Silicon DDE changes

Packaged as `treeland 0.12.6-4.20261226git.aurora7`. Brightness of a panel that has a backlight and no gamma LUT, with a perceptual curve; corner radius of popups shown again; the Info key; lines around a software cursor; night light through the color matrix of the CRTC; fingerprint on the lock screen; a mode list that changes in a running session; a transient white point.

Build `ddm` and `dde-wlroots` from this branch first: the spec needs `ddm-devel(fingerprint-unlock)` and the `.aurora3` dde-wlroots, which is linked statically.

`aurora-0002` and the rounding part of `aurora-0001` are proposed upstream as [linuxdeepin/treeland#1919](https://github.com/linuxdeepin/treeland/pull/1919), `aurora-0301` as [#1920](https://github.com/linuxdeepin/treeland/pull/1920).

### Patch100: [`aurora-0001-output-apply-backlight-brightness-without-gamma-lut.patch`](aurora-0001-output-apply-backlight-brightness-without-gamma-lut.patch)

**output: accept a backlight write that is within one hardware step**

Output::setOutputColor() compared the brightness read back from the
backlight with the requested one using qFuzzyCompare(). The backlight
rounds to whole hardware steps (75.2 of 500 becomes 76), so the two
values are rarely equal and a successful write was reported as failed.
On an output without a gamma LUT, which cannot make up the difference,
the request then finished as "failed" and the brightness was never
saved. That is the case on Apple Silicon laptops, where the display
coprocessor exposes no gamma LUT.

### Patch101: [`aurora-0002-backlight-fix-single-backlight-heuristic.patch`](aurora-0002-backlight-fix-single-backlight-heuristic.patch)

**backlight: fix the single backlight heuristic for the internal panel**

Backlight::createForOutput() falls back to "the only backlight device
belongs to eDP-1" when no device matches the connector id. The
directory listing used QDir::NoDot, which still returns "..", so a
system with one backlight device was counted as having two and the
fallback never matched.

### Patch102: [`aurora-0003-backlight-perceptual-curve-on-linear-backlights.patch`](aurora-0003-backlight-perceptual-curve-on-linear-backlights.patch)

**backlight: use a perceptual curve on linear backlights**

The brightness of an output was written to the backlight as a plain
fraction of its range. On a backlight whose levels are proportional to
the luminance of the panel, equal steps then look very unequal: on a
500 nit panel the first 10% step covers about a third of the range the
eye perceives, and the last one almost nothing.

### Patch103: [`aurora-0004-surface-keep-decoration-radius-when-mapped-again.patch`](aurora-0004-surface-keep-decoration-radius-when-mapped-again.patch)

**surface: keep the decoration radius when a surface is mapped again**

A treeland-decoration context belongs to the wl_surface, not to its shell
role. Qt keeps the wl_surface when a window is hidden and destroys only
the role, so the context outlives the SurfaceWrapper, and DTK does not
send set_corner_radius again when the window is shown.

### Patch104: [`aurora-0005-seat-map-xf86info-keysym.patch`](aurora-0005-seat-map-xf86info-keysym.patch)

**seat: map the XF86Info keysym to Qt::Key_Info**

WSeat converts keysyms with QXkbCommon::keysymToQtKey(). Qt has
Qt::Key_Info, and QKeySequence names it "Info", but its keysym table has
no entry for XF86Info, the keysym of evdev KEY_INFO. The key reached the
compositor as key 0, so a shortcut bound to "Info" never matched and a
shortcut capture rejected the key.

### Patch105: [`aurora-0006-renderer-clear-whole-target-on-full-render-region.patch`](aurora-0006-renderer-clear-whole-target-on-full-render-region.patch)

**renderer: clear the whole target when the render region is full**

With damage tracking in its default mode a preserved render target is
not cleared by the load operation of the render pass. WSGBatchRenderer
clears the render region with a quad instead, and for a full render
region it limited that clear to the viewport rect.

### Patch106: [`aurora-0007-cursor-load-image-for-the-scale-of-its-output.patch`](aurora-0007-cursor-load-image-for-the-scale-of-its-output.patch)

**cursor: load the cursor image for the scale of its output**

WQuickCursor loaded its xcursor image for the device pixel ratio of the
render window, which is the largest scale of all outputs. Every output
has its own cursor item, rendered into the cursor layer of that output
at the scale of that output, so on an output with a smaller scale the
image was too large and was scaled down: with the internal panel at
175% and an external display at 125%, the 48 pixel image covered 34.29
pixels of the external display.

### Patch201: [`aurora-0201-output-apply-color-temperature-through-color-matrix.patch`](aurora-0201-output-apply-color-temperature-through-color-matrix.patch)

**output: apply the color temperature through the color matrix without a gamma LUT**

Output::setOutputColor() turns the color temperature and the brightness
into one gain per channel and commits them as a linear gamma ramp. An
output without a gamma LUT could not take a color temperature at all, so
the night light did nothing there. That is the case on Apple Silicon
laptops: the display coprocessor exposes a color matrix (the KMS "CTM"
property of the CRTC) and no gamma LUT.

### Patch202: [`aurora-0101-lockscreen-ask-ddm-for-a-fingerprint-conversation.patch`](aurora-0101-lockscreen-ask-ddm-for-a-fingerprint-conversation.patch)

**lockscreen: ask ddm for a fingerprint conversation**

The lock screen sends the user and the password to ddm and waits for the
answer. With a ddm that advertises Capability::FingerprintUnlock it can
also ask for a fingerprint conversation that runs next to the password
prompt; ddm unlocks the session on a PAM success of either, and tells
the greeter with the UserActivateMessage it already handles. Treeland
runs as the "dde" user and never talks to PAM or to fprintd for this.

### Patch301: [`aurora-0301-output-choose-the-mode-again-when-the-mode-list-changes.patch`](aurora-0301-output-choose-the-mode-again-when-the-mode-list-changes.patch)

**output: choose the mode again when the mode list of an output changes**

An output of the DRM backend can get another mode list while it stays
connected. dde-wlroots then sends request_state with the new preferred
mode, and OutputManager committed that request as it was: right for a
nested output, which only ever asks for the size of its window, but not for
a screen. It would drop a resolution chosen by the user, skip the windows,
the other outputs and the saved settings, and fail on a screen that is
powered off.

### Patch401: [`aurora-0401-output-transient-white-point.patch`](aurora-0401-output-transient-white-point.patch)

**output: add a transient white point next to the color temperature**

The color temperature of an output is the night light setting: one value
that treeland_output_picture_control_v2 sets, that is saved in the output
configuration and reported back to every client. A second source of color
adjustment, such as a service that follows an ambient light sensor which
reports the color of the light, has nowhere to go. Writing through the
picture control would overwrite the value the user chose, save its own
value on every step of a fade and move the slider in the Control Center.
