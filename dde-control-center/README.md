# dde-control-center packaging notes

- Upstream: https://github.com/linuxdeepin/dde-control-center
- Source used by this spec: direct linuxdeepin upstream (6.3.2)
- Spec: `dde-control-center.spec`

## 补丁说明 / Patches

### Patch0: [`01-fedora-branding.patch`](01-fedora-branding.patch)

系统信息页识别 `DSysInfo::Fedora` 后，显示 Fedora 产品名、系统版本和 Fedora Remix DDE
标志。QML 在缺少标志路径时使用随包安装的 SVG，避免出现空白标志或误显示 UOS。

The system information page now recognizes `DSysInfo::Fedora`, displays
the Fedora version from `DSysInfo::productVersion()` and identifies the
spin as Fedora Remix DDE. QML falls back to the packaged SVG instead of
showing a blank logo or UOS branding.

### Patch1: [`02-skip-ts-convert.patch`](02-skip-ts-convert.patch)

移除 CMake 配置时对 `translate_ts2desktop.sh` 的调用，直接安装源码中已翻译的
`.desktop` 文件，避免因 Fedora 缺少 `deepin-desktop-ts-convert` 而中止构建。

CMake now installs the translated `.desktop` file from the source tree
without running `translate_ts2desktop.sh`. This avoids a configuration
failure on Fedora, which lacks `deepin-desktop-ts-convert`.

### Patch2: [`03-treeland-font-state.patch`](03-treeland-font-state.patch)

在 Treeland 下从 DTK 的 `DPlatformTheme` 读取并跟踪标准字体、等宽字体和字号。
字体下拉框只响应用户选择，字号滑块跳过初始化和无效索引，避免打开页面就把配置改成首项。
上游 6.3.2 已通过 `roundedRate()` 统一刷新率精度，因此补丁中原先修改
`dccscreen.cpp` 的显示刷新率 hunk 已删除。

On Treeland, the page reads and tracks both font families and the point
size through DTK's `DPlatformTheme`. The selectors write only on user
activation, and the size slider ignores initialization and invalid indices.
Opening the page no longer overwrites the setting with the first item.
Upstream 6.3.2 now normalizes refresh-rate precision with `roundedRate()`, so
the former `dccscreen.cpp` display hunk was removed from this patch.

## Build notes

The spec builds the control center against Fedora's Qt 6, DTK 6,
`deepin-pw-check-devel` and `dareader-devel`. The accounts/authentication
plugins are part of the normal Fedora build.

6.3.0 adds a separate settings data service.  The package now also installs
`dde-control-center-settings` (wrapper in `/usr/bin`, binary in
`/usr/libexec/deepin`), the `org.deepin.dde.ControlCenter.Settings1` D-Bus
service and `org.deepin.dde.control-center-settings.service`.  The new
service uses `Qt6::Qml`; the existing `cmake(Qt6Qml)` and
`cmake(Qt6QmlModelsPrivate)` build requirements already provide it.

6.3.1 adds the security-question password reset helper.  The spec packages
`/usr/bin/dde-security-question-helper` and builds it with Fedora's
`pkgconfig(libcrypt)` in addition to `deepin-pw-check-devel`.

6.3.2 installs the shared `libdisplay-wayland-client.so` library used by the
display and dock plugins to share one Wayland output-manager binding; it is
packaged in the main `dde-control-center` package.

## Aurora Silicon DDE changes

Packaged as `dde-control-center 6.3.2-2.aurora9`. Display page: the Main Screen selector, the Identify labels and readable monitor names. Accounts page: fingerprint enrollment in a Treeland session.

The fingerprint page talks to `dde-fprintd-bridge`, a separate package that is not in this repository; without it the page stays hidden.

`aurora-0001` and `aurora-0002` are proposed upstream as [linuxdeepin/dde-control-center#3802](https://github.com/linuxdeepin/dde-control-center/pull/3802), `aurora-0003` as [#3803](https://github.com/linuxdeepin/dde-control-center/pull/3803).

### Patch100: [`aurora-0001-display-set-primary-screen-from-model.patch`](aurora-0001-display-set-primary-screen-from-model.patch)

**display: take the primary screen from the model, not currentValue**

The "Main Screen" combo box sets textRole but no valueRole, and its
onActivated handler assigned ComboBox.currentValue to
dccData.primaryScreen. With Qt 6.12 currentValue is undefined for this
model, so every selection failed with

### Patch101: [`aurora-0002-display-match-qt-screen-by-name.patch`](aurora-0002-display-match-qt-screen-by-name.patch)

**display: match the Qt screen by connector name first**

getQtScreen() maps a display-module screen to a QScreen by comparing
position and "logical size * devicePixelRatio" against the mode size.
On Wayland QScreen::devicePixelRatio is the integer wl_output scale, so
an output with a fractional scale never matches: a 2560x1440 monitor at
150% is 1706x960 with devicePixelRatio 2, i.e. 3412x1920.

### Patch102: [`aurora-0003-display-show-readable-monitor-names.patch`](aurora-0003-display-show-readable-monitor-names.patch)

**display: show a readable name for each monitor**

The display page shows the connector name of a monitor, such as "eDP-1"
or "DP-1", everywhere: on the tabs, in the arrangement view, in the
mode and main screen selectors, on the brightness sliders and in the
identify overlay.

### Patch103: [`aurora-0004-authentication-show-fingerprint-page-on-treeland.patch`](aurora-0004-authentication-show-fingerprint-page-on-treeland.patch)

**authentication: show the fingerprint page in the Treeland session**

The "Biometric Authentication" page of the accounts module is hidden
whenever the Control Center runs in a Treeland session.  That comes from
commit 39907278c ("chore: hide some module on treeland"), which hid it
together with the "Quick login" switch and gives no reason.  The likely
one is that the Treeland greeter and lock screen do not take biometrics.

### Patch104: [`aurora-0005-authentication-keep-enrolling-after-late-focus-change.patch`](aurora-0005-authentication-keep-enrolling-after-late-focus-change.patch)

**authentication: keep enrolling a fingerprint after a late focus change**

The fingerprint dialog cancels the enrollment when it stops being the
active window while the scan page is shown.  It also hides itself when
"Next" is clicked and shows itself again, on the scan page, once the
enrollment has started.

### Patch105: [`aurora-0006-authentication-let-the-user-choose-the-finger-to-enroll.patch`](aurora-0006-authentication-let-the-user-choose-the-finger-to-enroll.patch)

**authentication: let the user choose the finger to enroll**

The fingerprint dialog never asks which finger is being enrolled: it only
passes a free name such as "Fingerprint1" to Enroll().  That is all
deepin-authenticate needs, but a service on top of fprintd has to store
the print under one of ten fixed fingers and can only guess.  The guess
is visible later, because pam_fprintd builds its prompt from it: sudo and
polkit ask for the right index finger whichever finger was enrolled.

### Patch106: [`aurora-0007-authentication-drop-the-disclaimer-from-the-fingerprint-dialog.patch`](aurora-0007-authentication-drop-the-disclaimer-from-the-fingerprint-dialog.patch)

**authentication: drop the disclaimer from the fingerprint dialog**

Enrolling a fingerprint requires agreeing to a disclaimer in which
UnionTech presents biometric authentication as a function it provides in
UOS and refers to the UOS support for questions.  None of that applies
here: the fingerprints are handled by fprintd and pam_fprintd of the
distribution.

### Patch107: [`aurora-0008-authentication-show-the-finger-of-each-fingerprint.patch`](aurora-0008-authentication-show-the-finger-of-each-fingerprint.patch)

**authentication: show the finger of each fingerprint**

The list of fingerprints only has names such as "Fingerprint1", which do
not say which finger to use, or which one to delete.

### Patch108: [`aurora-0009-authentication-accept-the-default-names-when-renaming.patch`](aurora-0009-authentication-accept-the-default-names-when-renaming.patch)

**authentication: accept the default names when renaming**

The name field only takes ASCII letters, digits, Chinese characters and
underscores, up to 15 of them.  Many of the translated default names break
that rule: "Impressão digital 1" has spaces, an accent and 19 characters.
Clicking the pencil and leaving the field without a change turned it red
for three seconds, and no name with an accent, or in Cyrillic, Greek or
Arabic, could be typed at all.

### Patch109: [`aurora-0010-authentication-respect-how-many-fingerprints-fit.patch`](aurora-0010-authentication-respect-how-many-fingerprints-fit.patch)

**authentication: respect how many fingerprints fit**

The list always offers ten fingerprints, one per finger, but some readers
hold fewer: Touch ID takes three.  The next one was offered, went through
authorization and ended in a generic "Scan failed".
