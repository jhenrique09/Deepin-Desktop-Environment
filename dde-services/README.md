# dde-services packaging notes

- Upstream: https://github.com/linuxdeepin/dde-services
- Source used by this spec: **Fedora Remix fork**, pinned commit `fa9f2bf`
- Fork: https://github.com/Fedora-Remix-DDE/dde-services
- Spec: `dde-services.spec` — packaged as `dde-services 6.3.2-0.1.20261225gitfa9f2bf`

> **Snapshot + fork delta.** The spec fetches a pinned Fedora Remix fork
> commit instead of a version tag. The fork is based on upstream `master`
> `98ba3a6` (6.3.2 plus one i18n commit) and adds the GlobalShortcuts
> duplicate-trigger fix used by this Remix.

## 源码分支修复 / Source delta

修复来自基于 6.3.2 master 的 [`fa9f2bf`](https://github.com/Fedora-Remix-DDE/dde-services/commit/fa9f2bfd1bb6a31b0cb0c558323711ef427a3bcd)，
spec 没有另加补丁。应用更换配置后，可能在同一次绑定请求中为新旧两个快捷键 ID 提交相同按键组合。
服务现在逐项处理冲突：旧 ID 已无活动会话时优先绑定新 ID，禁用旧记录，并返回成功绑定的项目。
其他活动会话持有的快捷键不会被抢占，单项冲突也不会再使整批绑定失败。

The fork commit `fa9f2bf` fixes `PortalShortcutManager` so a single Bind
request containing both a stale historical shortcut ID and the current ID with
the same trigger no longer fails as a request-wide
`Keybinding1.Error.Conflict`.

The request is resolved per shortcut:

- prefer the current Bind's newly declared ID when no live session owns the
  conflicting historical ID;
- persist the stale historical record as disabled;
- leave a trigger already owned by another live session untouched;
- return the successfully bound subset.

Regression coverage includes stale-history migration, two new IDs sharing a
trigger, and preserving a trigger owned by another live session.

## Build notes

The package provides DDE session services and the `DdeShortcutI18n` CMake
module. The source is the pinned Fedora Remix fork commit on top of upstream
master `98ba3a6` (6.3.2); the package carries no local patches.

## Aurora Silicon DDE changes

Packaged as `dde-services 6.3.2-0.1.20261225git.aurora1`. Brightness keys and the brightness drop of the power saving mode in a Treeland session.

Both patches are proposed upstream as [linuxdeepin/dde-services#260](https://github.com/linuxdeepin/dde-services/pull/260), and to the Remix as [Fedora-Remix-DDE/Deepin-Desktop-Environment#3](https://github.com/Fedora-Remix-DDE/Deepin-Desktop-Environment/pull/3).

### Patch100: [`aurora-0001-shortcut-port-brightness-keys-to-output-manager-v2.patch`](aurora-0001-shortcut-port-brightness-keys-to-output-manager-v2.patch)

**fix(shortcut): port brightness keys to output manager v2**

The brightness keys talk to the compositor through version 2 of
treeland_output_manager_v1. Treeland no longer advertises that
interface: it was replaced by treeland_output_manager_v2, a separate
interface that starts again at version 1. Every key press then ended
with "output manager v2 is unavailable" and the brightness never
changed.

### Patch101: [`aurora-0002-power-port-brightness-control-to-output-manager-v2.patch`](aurora-0002-power-port-brightness-control-to-output-manager-v2.patch)

**fix(power): port brightness control to output manager v2**

The session power plugin changes the output brightness for the power
saving mode through treeland_output_manager_v1, which Treeland no
longer advertises. It logged "treeland brightness NOT available" at
startup, and turning the power saving mode on or off left the
brightness alone.
