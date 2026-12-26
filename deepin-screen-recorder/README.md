# deepin-screen-recorder packaging notes

Upstream: https://github.com/linuxdeepin/deepin-screen-recorder  
Source used by this spec: direct linuxdeepin upstream (6.7.4)  
Spec: `deepin-screen-recorder.spec`

## 补丁说明 / Patches

### Patch0: [`01-use-qt-host-tools.patch`](01-use-qt-host-tools.patch)

顶层 qmake 工程通过 `$$[QT_HOST_BINS]` 定位 `lupdate` 和 `lrelease`，
避免按固定路径找不到 Fedora 的 Qt 6 工具。只保留 `release_translations`，
构建时将已有翻译编译为 `.qm`，不改写上游 `.ts` 文件。

Upstream hard-codes `/usr/lib/qt6/bin/lupdate` and `lrelease` and enables
`update_translations`. The top-level qmake project now uses
`$$[QT_HOST_BINS]` and keeps only `release_translations`, compiling
shipped `.ts` files to `.qm` without rewriting the translations.

### Patch1: [`03-use-system-libs.patch`](03-use-system-libs.patch)

在 `src.pro` 中通过 pkg-config 引入 FFmpeg、PortAudio、libv4l2、libudev 和 OpenCV 4，
去掉对 `opencv_small` 的依赖，并通过 Qt 宿主工具目录定位 `lrelease`。
显式定义 `OCR_SCROLL_FLAGE_ON`，确保 Treeland 截图代码引用的 OCR 和滚动截图类参与构建。

Fedora does not provide the Debian `opencv_small` bundle. The patch links
FFmpeg, PortAudio, libv4l2, OpenCV 4 and libudev through pkg-config in
`src.pro` and uses Qt's host `lrelease`. Defining `OCR_SCROLL_FLAGE_ON`
ensures the OCR and scrolling classes referenced by Treeland capture
code are built.

### Patch2: [`04-fix-desktop-entry.patch`](04-fix-desktop-entry.patch)

将启动器中的 `NotShowIn=DeepinTablet` 改成 `NotShowIn=X-DeepinTablet;`，
为自定义桌面名称添加 `X-` 前缀并补齐列表分号，使桌面文件能通过格式检查。

The desktop entry now uses `NotShowIn=X-DeepinTablet;`. The `X-` prefix
marks a custom desktop name and the semicolon terminates the list,
fixing desktop-entry validation.

### Patch3: [`05-drop-x86-multiarch-includes.patch`](05-drop-x86-multiarch-includes.patch)

移除主程序和单元测试中写死的 Debian x86_64 QtWidgets、GLib 头文件路径，
避免 Fedora 构建引用不存在的目录，尤其避免 aarch64 构建混入 x86_64 路径。

The source unconditionally added the Debian x86_64 Qt include path, and the
unit-test project added an x86_64 glib path. Neither exists on Fedora and
neither belongs in an architecture-neutral build. The patch removes both.

## Build notes

The package uses qmake6 and Fedora's system FFmpeg/OpenCV/GStreamer stack.

The "识别文字" action delegates to the `com.deepin.Ocr` D-Bus service
provided by the separately packaged `deepin-ocr`; it does not use UOS AI.

## Aurora Silicon DDE changes

Packaged as `deepin-screen-recorder 6.7.4-4.aurora2`. Screen recording in a Treeland session. `aurora-0001` is a backport of upstream commit 05be16b, which is newer than 6.7.4.

The four patches are proposed to the Remix as [Fedora-Remix-DDE/Deepin-Desktop-Environment#3](https://github.com/Fedora-Remix-DDE/Deepin-Desktop-Environment/pull/3).

### Patch100: [`aurora-0001-backport-repair-treeland-recording-session-lifecycle.patch`](aurora-0001-backport-repair-treeland-recording-session-lifecycle.patch)

**fix: repair Treeland recording session lifecycle**

1. Keep the screenshot daemon idle without owning ScreenRecorder.
2. Scope ScreenRecorder ownership to active screenshot or record sessions.
3. Start recording with an X11-compatible adjustable selection flow.
4. Bind tooltips and cursors to the active capture window.

### Patch101: [`aurora-0002-record-fall-back-when-ffmpeg-has-no-libx264.patch`](aurora-0002-record-fall-back-when-ffmpeg-has-no-libx264.patch)

**record: fall back to another encoder when FFmpeg has no libx264**

The Treeland frame pump always passes "-c:v libx264" to FFmpeg. FFmpeg
builds without that encoder, such as Fedora's ffmpeg-free, exit with
"Unknown encoder 'libx264'" as soon as a recording starts, so the
recording fails and no file is written.

### Patch102: [`aurora-0003-recordtime-stop-over-dbus-even-on-wayland.patch`](aurora-0003-recordtime-stop-over-dbus-even-on-wayland.patch)

**recordtime: stop over D-Bus even when the session looks like Wayland**

On mips, sw_64, loongarch and aarch64 the dock time widget stops a
recording in a Wayland session by writing stopRecord.txt, which the
legacy Wayland recorder polls, and skips the D-Bus stopRecord call. A
Treeland session is meant to be excluded through DDE_CURRENT_COMPOSITOR,
but the widget runs inside trayplugin-loader, and
dde-tray-loader@.service starts that with DDE_CURRENT_COMPOSITOR unset.
The session is then taken for plain Wayland, only the file is written,
and the Treeland recorder, which listens on D-Bus alone, keeps
recording: clicking the timer in the dock does nothing.

### Patch103: [`aurora-0004-utils-treat-every-qt6-build-as-v23.patch`](aurora-0004-utils-treat-every-qt6-build-as-v23.patch)

**utils: treat every Qt 6 build as a V23+ system**

isSysGreatEqualV23() answers false unless DSysInfo::isDeepin() is true.
On another distribution that ships DDE 25, AudioUtils therefore never
connects to org.deepin.dde.Audio1, the system audio device is reported
as unavailable and a recording set to "microphone and system audio"
keeps the microphone only. voiceVolumeWatcher falls back to the V20
service name, which does not exist either.
