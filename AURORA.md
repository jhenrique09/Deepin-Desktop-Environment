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

## A package of the Aurora repository

`aurora-camera-denoise` is not a DDE package and is not in the Remix. It
comes from the Aurora repository, and it is here because the browser
problems below also happen in a DDE session and are not in an Aurora release
yet. The spec is the one of
[aurora-silicon/fedora-aurora](https://github.com/aurora-silicon/fedora-aurora)
at release 19, plus the patches.

| Package | Release | What it fixes | Sent upstream |
|---|---|---|---|
| [aurora-camera-denoise](aurora-camera-denoise/README.md) | `0.1.0-19.aurora1` | Firefox crashes when it opens the camera on WirePlumber 0.5.19, and lists a second camera, "Camera denoise input", while the camera is in use | [aurora-silicon/camera-denoise#52](https://github.com/aurora-silicon/camera-denoise/pull/52), [#54](https://github.com/aurora-silicon/camera-denoise/pull/54) |

A newer release in the Aurora repository replaces this build unless the
repository of this branch has a higher priority. Drop the package when Aurora
ships both changes; until then, redo it on top of each new Aurora release.

## New packages

Packages of this project that the Remix does not have. Each directory holds
the whole source next to the spec. The three that are built from a tarball
also carry it, written with fixed timestamps from the same files, because
the Copr needs a URL to download.

| Package | Version | What it is |
|---|---|---|
| [dde-fprintd-bridge](dde-fprintd-bridge/README.md) | `0.4.0-1` | The fingerprint service the accounts page of `dde-control-center` talks to, on top of fprintd. Without it the fingerprint page stays hidden |
| [aurora-dde-whitepoint](aurora-dde-whitepoint/README.md) | `0.1.0-1` | Follows the ambient light sensor and sets the white point of the screens through the protocol added to `treeland` |
| [aurora-dde-platform](aurora-dde-platform/README.md) | `0.1.0-1` | Apple Silicon configuration for DDE on Aurora: notch and boot splash for ddm, default shortcuts, power button. Has the `vulkan` subpackage |
| [aurora-dde-trackpad](aurora-dde-trackpad/README.md) | `0.1.0-1` | Click settings of the Force Touch trackpad, with Aurora's helper |
| [aurora-dde-trackpad-dcc](aurora-dde-trackpad-dcc/README.md) | `0.1.0-1` | The same settings in the Touchpad page of `dde-control-center` |

`aurora-dde-platform` and `aurora-dde-trackpad` require `aurora-platform`,
and `aurora-dde-trackpad-dcc` requires `aurora-dde-trackpad`, so these three
only install on a system with the Aurora repository.

## Building

As in the [README](README.md): `copr-cli build <project> <dir>/<name>.spec`.
`treeland` needs `ddm` and `dde-wlroots` from this branch in the buildroot,
so build those two first. `aurora-dde-trackpad-dcc` builds against
`dde-control-center`.

## Testing

Every package was built for Fedora 45 on aarch64 from these files. Nothing
was built on x86_64.

All of them, the new packages included, are installed and in use on the one
machine this was done on, a MacBook Pro (M1 Max) with the Treeland session.
There are two exceptions, built and not installed: the
`aurora-dde-platform-vulkan` subpackage and `aurora-camera-denoise`. For the
latter, the daemon from the built package was run in place of the installed
service, and the patched WirePlumber script is in use as a user override.
