# 小米 Raphael（Redmi K20 Pro）Linux 系统镜像构建项目

为小米 Raphael（Redmi K20 Pro / SM8150）打造的一套 Linux 镜像构建工具链，提供完整的 Debian / Ubuntu 镜像构建脚本与 GitHub Actions 自动化工作流，产出开箱即用的卡刷包。

---

## 1. 项目目的

把"主线 Linux 跑在 K20 Pro 上"这件事**工程化、可复现**：

- **一键产出可刷机的系统镜像**：内核、设备固件、根文件系统、引导（u-boot）全部打包进一个 Recovery 卡刷包，刷入即用，不需要使用者再手动拼装。
- **固化设备适配与基带修复**：把零散的驱动、固件、内核补丁、开机初始化逻辑全部沉淀到构建脚本里，每次构建都自带这些修复，避免"换台机器/重装就丢"。
- **多系统多内核可选**：Debian / Ubuntu × Server / GNOME / Phosh × 多内核版本，按需构建。
- **本地与云端两种构建方式**：既能 Fork 后用 GitHub Actions 云端构建，也能在本地一条命令构建。

---

## 2. 如何使用产物

### 2.1 设备适配状态

| 硬件 | 说明 | 状态 |
|:---:|:---|:---:|
| 屏幕显示 | 偶发黑白颠倒；熄屏再亮或重启可恢复 |  ✅  |
| 触摸屏 | 需**原装**屏幕 |  ✅  |
| GPU 渲染 | | ✅ |
| Wi-Fi | 2.4G / 5G 双频 |  ✅  |
| 蓝牙 | 文件传输 / 音频输出 |  ✅  |
| 蜂窝 / 基带 | SIM 识别、注册、移动数据（IPv4/IPv6）；**上网须插 SIM2**；电信 / 联通 / 移动可用，广电未测试 |  ✅  |
| USB | SSH / OTG / NCM 网络共享 |  ✅  |
| 音频（扬声器 / 耳机） | 耳机须**慢插**到位才识别；快插可能检测不到 |  ✅  |
| 电池 | 电量检测 |  ✅  |
| 实时时钟 | |  ✅  |
| 手电筒 | 含亮度调节 |  ✅  |
| FDE 加密 | |  ✅  |
| 加速度 / 陀螺仪等 IIO | 依赖 SLPI |  ✅  |
| GPS | ModemManager QMI LOC → `raphael-gpsd-bridge` → gpsd（`/dev/gps0`） |  ✅  |
| IMU / 地磁（xgps） | 同桥接写入 `$OHPR` → 同一 `/dev/gps0`（xgps ATT，单设备） |  ✅  |
| 环境光 |  |  ✅  |
| 近距离 |  |  ✅  |
| Venus 硬件加速 | 正在处理 |  ⏳  |
| NPU | 尚不正常 |  ⏳  |
| 相机 | 无支持计划 |  ❌  |
| 通话 | 无支持计划 |  ❌  |
| 短信 | 无支持计划 |  ❌  |

### 2.2 获取镜像

前往本仓库 [Releases](https://github.com/GavinLiuOnline/xiaomi_raphael_build_rootfs/releases) 下载对应机型的 `.zip` 卡刷包，无需本地编译。

#### 演示视频

https://github.com/user-attachments/assets/622525051-86af455f-31b5-485b-8f49-3bdef1a3f5aa

卡刷包分区映射如下：

| 卡刷包内文件 | 刷入分区 | 内容 |
|---|---|---|
| `boot.img` | `boot` | U-Boot |
| `vendor.img` | `vendor` | `/boot`（ext4：内核 / initrd / dtbs / `refind_linux.conf`） |
| `firmware-update/cust.img` | `cust` | EFI（FAT：rEFInd，`EFI/BOOT/BOOTAA64.EFI`） |
| `system.img` | `userdata` | 根文件系统 |

> 内核放在 **vendor**、EFI 放在 **cust**，避免 Recovery 清 cache 丢内核，也与 U-Boot `bootefi` 默认找 `EFI/BOOT/` 的布局一致。
> 当前安装脚本只写 `boot`、`vendor`、`cust` 和 `userdata`；会保留设备现有的 `dtbo`、`vbmeta`、`logo`、modem、persist 和其它分区。
> 体积超过 GitHub Release 单文件 2GB 限制的镜像（如部分 `ubuntu-gnome` 镜像）会被拆分为 `*.partXX` 分卷，或仅保留在 Actions 的 Artifacts 中。

#### 系统类型对照

| 系统标识 | 桌面环境 | 基础发行版 |
|---|---|---|
| debian-server | 无（纯命令行） | Debian |
| debian-gnome | GNOME | Debian |
| debian-phosh | Phosh 移动端桌面 | Debian |
| ubuntu-server | 无（纯命令行） | Ubuntu |
| ubuntu-gnome | GNOME | Ubuntu |
| ubuntu-phosh | Phosh 移动端桌面 | Ubuntu |

### 2.3 前置准备

1. 设备已完成 **Bootloader 解锁**。
2. 电脑可用 USB 连接设备；当前不需要执行 Fastboot 命令。
3. 目标 TWRP/OrangeFox 版本及其 userdata 挂载行为尚未在设备上验证。不要为了安装本项目而刷入 Recovery；先确认现有 Recovery 的 Edify、分区路径与卸载行为。

### 2.4 刷机前注意事项

> ⚠️ **本项目的刷机流程尚未完成目标 Recovery 和 OS4 实机验证。当前构建产物只用于审查/测试，不要刷入手机。**

安装脚本会覆盖 `boot`、`vendor`、`cust` 和整个 `userdata`。必须先验证目标 Recovery 的 `ro.product.device`、by-name 设备节点、`/data`/`/userdata` 挂载与卸载结果，并准备可读取、带校验值的分区级回滚备份。

项目不包含 `persist`、`modem`、`modemst` 或 DSP 固件。OS4 Android 17 固件与内核、DTB、U-Boot 的兼容性仍未验证；不要按旧说明刷 MIUI 底包或清除分区。

### 2.5 合并分卷（仅当下载到 `*.partXX` 时）

被拆分的卡刷包必须下载**同一个包的全部分卷**、放在同一目录里合并成完整 `.zip` 后才能刷入：

```bash
# Linux / macOS：按顺序合并所有分卷
cat 文件名.zip.part* > 文件名.zip
# 校验：输出应与 Release 页面给出的 SHA256 一致
sha256sum 文件名.zip
```

```bat
:: Windows (CMD)：按顺序拼接
copy /b 文件名.zip.part00 + 文件名.zip.part01 + 文件名.zip.part02 文件名.zip
```

> 未被拆分的卡刷包跳过此步。合并后 SHA256 对不上 = 分卷不全或下载损坏，请重新下载，**切勿刷入**。

### 2.6 刷机

**当前没有经目标 Recovery 和 OS4 实机验证的刷机步骤。不要执行 `fastboot erase`、`fastboot flash`、Recovery 清除或 sideload。**

本项目会覆盖 `boot`、`vendor`、`cust` 和 `userdata`；`userdata` 中的 Android 数据与内置存储都会被整个 rootfs 镜像替换。只有在兼容性验证、Recovery 挂载测试和分区级回滚演练全部通过后，才能发布可刷入的使用步骤。

### 2.7 首次登录与联网

- **默认账号**：普通用户 `user` / `1234`，超级用户 `root` / `1234`
- **USB 直连 SSH**：设备默认 IP `172.16.42.1`，连接命令 `ssh user@172.16.42.1`
- **Server 版联网**：① OTG 外接网线自动识别；② OTG 外接键盘后终端 `nmtui` 连 Wi-Fi；③ USB 连电脑装 NCM 驱动后用 `nmtui` 配置

#### 使用移动数据

镜像已固化基带修复，插卡即可注册网络。出于功耗与误拨考虑，**移动数据默认不自动连接**，需手动开启：

```bash
# 关闭 Wi-Fi（可选，确保走蜂窝）
sudo nmcli radio wifi off

# 连接移动数据（连接名以运营商为准，可用 nmcli connection show 查看）
sudo nmcli connection up CTNET

# 验证
ping -4 -c 3 www.baidu.com
```

> DNS 已固定使用公共 DNS（`223.5.5.5` / `114.114.114.114`），不跟随运营商下发，连上即可解析域名。如需开机自动联网：`sudo nmcli connection modify <连接名> connection.autoconnect yes`。

### 2.8 镜像通用特性

- 默认配置**清华软件源**，预装简体中文语言包与中国标准时区，开箱汉化
- 内置 SSH 服务，支持 root / 普通用户远程登录；支持 USB NCM 网络共享
- **蜂窝基带开箱可用**：00161 modem 固件 + 内核 IPA 修复 + **CAMCC 驱动 + rpmhpd sync 后再 start modem** + SIM 开机自动初始化 + QRTR ModemManager（QMAPv4）
- **音频**：预装 **`alsa-xiaomi-raphael`**（K20 专属 UCM）；**jammy / bookworm** 默认 **PulseAudio**；**noble+ / trixie+** 默认 **PipeWire + soft-mixer + S16LE**（扬声器可正常音量）。GNOME 带 `raphael-rdp-audio-watch`：RDP 断开后自动拉回 **HiFi → Speaker (TFA9874)**，不会在远程会话进行中乱切/狂重启 WirePlumber
- **浏览器媒体（GNOME）**：预装 ffmpeg / openh264 等，避免「不支持 HTML5 视频」类提示
- **桌面**：GNOME / Phosh；**GNOME 电源键**短按熄/亮屏，长按约 **1s** 弹出关机菜单；服务器版开机约 15 秒自动熄屏，快捷命令 `leijun`（关屏）/ `jinfan`（点亮）
- **GNOME Remote Login（noble+ / trixie+）**：系统级 RDP（默认账号同 `user`/`1234`），首次开机自动启用；依赖 PipeWire，与会话内「桌面共享」不是同一套；客户端请关闭「远程音频」（见注意事项）
- **引导与 DTB**：rEFInd 通过 `dtb=\dtbs\qcom\sm8150-xiaomi-raphael.dtb` 加载 vendor 上固件路径正确的设备树（`.mdt`）；Plymouth 厂商开机动画

---

## 3. 如何下载源码构建 / Fork 构建

### 方式一：Fork + GitHub Actions 云端构建（推荐，无需本地环境）

1. **Fork** 本仓库到个人 GitHub 账号。
2. 进入仓库 **Actions** 页面，选择「构建系统镜像」工作流。
3. 点击 **Run workflow**，按需自定义参数：
   - **构建模式**：`parallel` 并行构建全部（默认）/ `single` 单独构建指定镜像
   - **系统类型**：多类型用逗号分隔，默认全量
   - **内核版本**：`7.0`（默认）/ `6.18`
   - **构建工具**：`mmdebstrap`（默认）/ `debootstrap`
   - **Phosh 变体**：仅 Phosh 镜像生效，`phosh-core`（默认）/ `phosh-full` / `phosh-phone`
   - **系统版本**：Debian 默认 `trixie`，Ubuntu 默认 `resolute`（可选 `noble` / `jammy`）
4. 工作流执行完成后，镜像自动打包发布到你 Fork 仓库的 **Releases**（大文件自动拆分为分卷）。

### 方式二：本地构建

适用于任何架构主机，目标始终为 arm64；x86_64 主机会自动用 `qemu-user-static` 跨架构编译。

```bash
# 1. 克隆源码
git clone https://github.com/GavinLiuOnline/xiaomi_raphael_build_rootfs.git
cd xiaomi_raphael_build_rootfs

# 2a. 交互式选择（推荐，按提示选系统/版本/内核）
sudo ./local-build.sh

# 2b. 或直接传参：<系统类型> [内核版本] [桌面环境]
sudo ./local-build.sh ubuntu-phosh 6.18 phosh-full
sudo ./local-build.sh debian-server 7.0
```

`local-build.sh` 会自动安装依赖（`mmdebstrap`/`debootstrap`、`p7zip`、`zip`、`qemu-user-static` 等）、下载内核包与 `boot.img`，再调用 `build.sh` 完成构建。产物为 `rootfs.img` / `rootfs.7z` 及卡刷包 `.zip`。

> 构建所需的内核 deb（`linux-image` / `linux-headers` / `firmware` / `alsa`）默认从内核仓库 Release 下载；也可手动放到项目根目录后离线构建。

### 内核单独更新

项目未验证第三方在线更新脚本与当前 OS4 / Recovery 的兼容性。不要在设备上执行远程下载后即运行的内核更新命令。

---

## 4. 注意事项

- ⚠️ **当前构建只供审查/测试，暂不可刷**：目标 Recovery、OS4 固件兼容性和恢复流程还未完成实机验证。
- **分卷完整性**：若下载到 `*.partXX`，须下齐并合并；先校验 SHA256，再进行任何后续操作。
- **保留现有系统**：不要清除或改写 `userdata` / `vendor` / `cust` / `dtbo` / `vbmeta` 等分区。
- **移动数据默认不自动连接**：需手动 `nmcli connection up <连接名>`，详见 2.5。
- **内核与固件依赖**：缺少 vendor 内核/DTB 或 cust EFI 会影响启动；当前 OS4 底包兼容性仍未验证，不要据此改写任何分区。
- **音频依赖 `alsa-xiaomi-raphael` + 正确音频栈**：jammy/bookworm → PulseAudio；noble+/trixie+ GNOME → **必须 PipeWire**（Remote Login / portal 依赖）。**切勿 purge PipeWire**（会拆 GNOME），也**切勿在 noble GNOME 上改装 PulseAudio 并 mask PipeWire**（RDP 投屏会报 `Couldn't connect pipewire context`）。勿随意 `autoremove`。
- **有线耳机须慢插入**：插到底并稍作停留后再松手，过快插入可能无法识别耳机；拔掉后扬声器应自动切回。
- **RDP 客户端勿开「远程音频」**：客户端若选「在此计算机上播放」，会话内会出现**虚拟输出**（`auto_null`）。请改为**在远程计算机上播放**或**不播放**：
  - Windows 远程桌面：本地资源 → 远程音频 → 设置 → **在远程计算机上播放**（或不要播放）
  - FreeRDP / Remmina：音频模式选 **Local** / 禁用重定向（勿选 Redirect）
  - 断开 RDP 后，`raphael-rdp-audio-watch` 会自动恢复 **HiFi → Speaker (TFA9874)**。若设置里只剩虚拟输出、且没有扬声器/耳机选项，说明 WCD/SlimBus 已挂，**需重启手机**才能恢复（软件切换无效）。
- **Windows 连不上设备 CDC NCM**：参考解决方案视频 [BV1tW4y1A79V](https://www.bilibili.com/video/BV1tW4y1A79V/)。
- 基带固化细节见 `基带测试/RAPHAEL-MODEM-STATUS.md`。

---

## 5. 版本更新

- **最新版本已修复老版本 UFS 造成的无法开机问题**：此前部分搭载较早批次 UFS 闪存的设备在刷入镜像后出现无法启动、卡在开机动画或进入紧急模式的情况，最新版本已针对该问题进行修复，建议相关用户升级到最新 Release。

---

## 6. 已知问题

当前镜像上仍未解决（或待验证）的问题：

- **屏幕偶发黑白颠倒**：熄屏后再亮，或重启即可恢复。
- **环境光传感器**：读数 / 自动亮度链路尚不正常。
- **近距离传感器**：尚不正常。
- **Venus 硬件加速**：视频硬解 / 编码尚不正常。
- **NPU**：尚不可用。
- **中国移动蜂窝数据**：可用（firmware 已移除 VoLTE CMCC MCFG，见 build_kernel；手动拨 `cmnet`）；上网须使用 **SIM2**；广电未测试。
- **RF / modem 稳定性**：内核 `CONFIG_SM_CAMCC_8150` + modem 等待 `rpmhpd sync_state` 后再启动；用户态仅保留 SIM 初始化与 crash 隔离（`99-raphael-modem-norecover`），不再使用 RF 延迟 / WiFi 延迟等 workaround。

---

## 7. 鸣谢

本项目基于众多开源项目与开发者成果，特此致谢。下列贡献者**不分先后，排名不代表重要性**。

| | | | |
|:---:|:---:|:---:|:---:|
| <a href="https://github.com/GengWei1997"><img src="https://github.com/GengWei1997.png" width="64" height="64" alt="GengWei1997"/></a><br/>[GengWei1997](https://github.com/GengWei1997) | <a href="https://github.com/Pc1598"><img src="https://github.com/Pc1598.png" width="64" height="64" alt="Pc1598"/></a><br/>[Pc1598](https://github.com/Pc1598) | <a href="https://github.com/ccmx200"><img src="https://github.com/ccmx200.png" width="64" height="64" alt="ccmx200"/></a><br/>[ccmx200](https://github.com/ccmx200) | <a href="https://github.com/map220v"><img src="https://github.com/map220v.png" width="64" height="64" alt="map220v"/></a><br/>[map220v](https://github.com/map220v) |

同时感谢：

- Linux 内核官方开发团队、Debian / Ubuntu 开源社区、Phosh 桌面开发团队
- [Aospa-raphael-unofficial/linux](https://github.com/Aospa-raphael-unofficial/linux)、[sm8150-mainline/linux](https://gitlab.postmarketos.org/soc/qualcomm-sm8150/linux) 等内核源码支持
- 所有开源贡献者与项目使用者
