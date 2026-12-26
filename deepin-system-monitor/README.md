# deepin-system-monitor packaging notes

Upstream: https://github.com/linuxdeepin/deepin-system-monitor  
Source used by this spec: direct linuxdeepin upstream (6.5.53)  
Spec: `deepin-system-monitor.spec`

## 补丁说明 / Patches

### Patch0: [`01-skip-ts-convert.patch`](01-skip-ts-convert.patch)

主程序直接安装随源码提供的 `.desktop` 文件和 polkit 策略，系统服务也复用已有策略。
移除 CMake 中重新生成这些文件的目标，避免缺少 `deepin-policy-ts-convert`
和 `deepin-desktop-ts-convert` 时配置失败。

Fedora does not ship `deepin-policy-ts-convert` or
`deepin-desktop-ts-convert`. The patch drops the CMake regeneration
targets and uses the shipped desktop entry and polkit policies for the
application and system server.

## Build notes

**上游已修复 / Fixed upstream:** 6.5.53 的 V3 插件仅提供卡片，不再创建多余的托盘占位项，
因此已移除 `02-system-monitor-tray-carrier.patch`。

The former `02-system-monitor-tray-carrier.patch` is no longer needed:
upstream 6.5.53 makes the V3 plugin a pure-card plugin (`Attribute_HasCard`
only), so there is no tray carrier item to rename or hide.

The main RPM installs the system server and its unit. The SELinux policy
comes from the separate `deepin-system-monitor-selinux` package.

## Aurora Silicon DDE changes

Packaged as `deepin-system-monitor 6.5.53-1.aurora1`. A Sensors page (hwmon chips and the Apple AGX GPU) and the CPU temperature on the CPU page.

### Patch1: [`aurora-0001-sensors-show-hardware-sensors-and-cpu-temperature.patch`](aurora-0001-sensors-show-hardware-sensors-and-cpu-temperature.patch)

**sensors: show hardware sensors and the CPU temperature**

The monitor shows no temperature, fan speed or power figure, on any
machine.

### Patch2: [`aurora-0002-translations-pt_BR-for-the-sensors-page.patch`](aurora-0002-translations-pt_BR-for-the-sensors-page.patch)

**translations: pt_BR for the sensors page**

Brazilian Portuguese for the strings of the Sensors page and of the
temperature row of the CPU page.  Not meant for upstream, whose
translations come from Transifex.
