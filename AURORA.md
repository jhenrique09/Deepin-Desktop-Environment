# Aurora Silicon DDE branch

This branch is the `main` branch of
[Fedora-Remix-DDE/Deepin-Desktop-Environment](https://github.com/Fedora-Remix-DDE/Deepin-Desktop-Environment)
(at `7b5d881`) plus every fix made while bringing DDE up on Apple Silicon
with the Aurora Fedora Remix. `main` of this fork follows the Remix
unchanged.

Each package below keeps the spec of the Remix, with these changes only:

- `Patch` and `Source` lines for the files next to the spec. They point at
  this branch, because the Copr downloads them from the URL in the spec.
- A `.auroraN` suffix on `Release`, so that dnf prefers the package to the
  one of the Remix Copr with the same version.
- What a patch needs to build: a `BuildRequires`, a `%check`.

The patches are described in the README of each package, under "Aurora
Silicon DDE changes".

## Packages

| Package | Release | What it fixes | Sent upstream |
|---|---|---|---|
| [treeland](treeland/README.md) | `0.12.6-4.20261226gitd8e57fe.aurora7` | Brightness of the internal panel (backlight, no gamma LUT), perceptual brightness curve, square corners on popups shown again, Info key, lines around the cursor on a second output, night light through the CRTC color matrix, fingerprint on the lock screen, notch switch in a running session, ambient white point | Part of the brightness fix: [linuxdeepin/treeland#1919](https://github.com/linuxdeepin/treeland/pull/1919). Mode lists: [#1920](https://github.com/linuxdeepin/treeland/pull/1920) |
| [dde-wlroots](dde-wlroots/README.md) | `0.20.2-16.20261225git48a2276.aurora3` | CRTC color matrix, Vulkan renderer when the display device has no render node, mode lists that change at run time | Mode lists: [Fedora-Remix-DDE/dde-wlroots-enhanced#1](https://github.com/Fedora-Remix-DDE/dde-wlroots-enhanced/pull/1), [linuxdeepin/dde-wlroots#14](https://github.com/linuxdeepin/dde-wlroots/pull/14). Three patches are backports of wlroots commits |
| [ddm](ddm/README.md) | `0.5.0-20.aurora1` | Fingerprint or password on the Treeland lock screen | Not yet |
| [dde-control-center](dde-control-center/README.md) | `6.3.2-2.aurora9` | Main Screen selector, Identify labels, readable monitor names, fingerprint enrollment on Treeland | [linuxdeepin/dde-control-center#3802](https://github.com/linuxdeepin/dde-control-center/pull/3802), [#3803](https://github.com/linuxdeepin/dde-control-center/pull/3803) |
| [dde-daemon](dde-daemon/README.md) | `6.3.2-1.aurora5` | Speakers and internal microphone behind a PipeWire filter chain | First patch: [linuxdeepin/dde-daemon#1368](https://github.com/linuxdeepin/dde-daemon/pull/1368) |
| [dde-polkit-agent](dde-polkit-agent/README.md) | `6.0.25-3.aurora1` | Fingerprint reader messages in the authentication dialog | Not yet |
| [dde-services](dde-services/README.md) | `6.3.2-0.1.20261225gitfa9f2bf.aurora1` | Brightness keys and power saving brightness on Treeland | [linuxdeepin/dde-services#260](https://github.com/linuxdeepin/dde-services/pull/260), [Fedora-Remix-DDE/Deepin-Desktop-Environment#3](https://github.com/Fedora-Remix-DDE/Deepin-Desktop-Environment/pull/3) |
| [deepin-screen-recorder](deepin-screen-recorder/README.md) | `6.7.4-4.aurora2` | Recording on Treeland: start from the dock, encoder without libx264, stop from the dock timer, system audio | [Fedora-Remix-DDE/Deepin-Desktop-Environment#3](https://github.com/Fedora-Remix-DDE/Deepin-Desktop-Environment/pull/3). One patch is an upstream backport |
| [deepin-system-monitor](deepin-system-monitor/README.md) | `6.5.53-1.aurora1` | Sensors page and CPU temperature | Not yet |
| deepin-terminal | `6.5.43-3` | Color schemes missing from the package (spec only) | [Fedora-Remix-DDE/Deepin-Desktop-Environment#2](https://github.com/Fedora-Remix-DDE/Deepin-Desktop-Environment/pull/2) |

## Building

As in the [README](README.md): `copr-cli build <project> <dir>/<name>.spec`.
`treeland` needs `ddm` and `dde-wlroots` from this branch in the buildroot,
so build those two first.

## Testing

Every package was built for Fedora 45 on aarch64 from these patches. Nothing
was built on x86_64.

All of them except one run on the one machine this was done on, a MacBook Pro
(M1 Max) with the Treeland session. The exception is `dde-control-center`:
the machine runs `.aurora7`, and the last two patches (`aurora-0009` and
`aurora-0010`, release `.aurora9`) were built and tested in a container only.

## Not in this branch

New packages that some of these changes talk to. They have no directory in
the Remix repository and are packaged elsewhere:

- `dde-fprintd-bridge`: the fingerprint service behind the page of
  `dde-control-center`. Without it the page stays hidden.
- `aurora-dde-whitepoint`: follows the ambient light sensor and sets the
  white point through the protocol added to `treeland`.
- `aurora-dde-platform` and `aurora-dde-trackpad`: Apple Silicon
  configuration and the trackpad helper.
