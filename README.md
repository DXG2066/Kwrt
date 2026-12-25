# Kwrt 25.12 — Cudy TR3600 v1 专属主线（EEE 丢包修复版）

本仓库 Fork 自 [kiddin9/Kwrt](https://github.com/kiddin9/Kwrt)（`25.12` 分支），作为 **Cudy TR3600 v1** 的长期维护主线，在保持与上游 Kwrt 高度兼容（便于一键 `Sync fork` 同步更新）的前提下，修复了 TR3600 v1 的网口 EEE 丢包问题，并新增了单机型精简云编译工作流。

---

## 本 Fork 相对上游 `kiddin9/Kwrt` 的修改清单

### 1. 修复 Cudy TR3600 v1 100M/1G 网口 EEE 丢包问题
- **修改文件**：`devices/mediatek_filogic/patches/tr3600.patch`
- **具体改动**：在 `mt7987b-cudy-tr3600-v1.dts` 的两个 PHY 节点下补充禁用 100M/1G EEE 节能模式的属性（并同步更新补丁行号 `@@ -0,0 +1,296 @@`）：
  - `phy1: phy@1`（WAN 口外置 RTL8221B PHY）：新增 `eee-broken-100tx;`、`eee-broken-1000t;`
  - `phy15: phy@15`（LAN 口内置 PHY）：新增 `eee-broken-100tx;`、`eee-broken-1000t;`
- **解决问题**：根治原版 Kwrt 在 TR3600 v1 100M/1G 链路下发送大包（如 `ping -f -l 1372 / 1472`）出现 50%~100% 丢包及链路异常中断的问题（参考上游 [openwrt/openwrt#25996](https://github.com/openwrt/openwrt/pull/25996)）。
- **独立 PR 分支**：仓库内另保留了仅包含上述 4 行补丁的干净分支 `fix-tr3600-eee`（不含个人工作流），方便随时向上游提交 PR。

### 2. 新增 TR3600 v1 专属单机型精简云编译工作流
- **新增文件**：`.github/workflows/build-tr3600.yml`（不改动上游 `Openwrt-AutoBuild.yml` 及 `devices/common/`，后续同步上游几乎零冲突）
- **核心特性**：
  - **单机型精准编译**：覆盖关闭 `CONFIG_TARGET_MULTI_PROFILE`、`CONFIG_TARGET_ALL_PROFILES`、`CONFIG_ALL_NONSHARED` 及 `CONFIG_IB`（ImageBuilder），仅编译 `cudy_tr3600-v1`，避免全平台编译超时。
  - **完整保留风扇控制与无线支持**：明确保留 `kmod-hwmon-pwmfan`（配合 DTS 四档温控曲线）、Kwrt 自带的 **`luci-app-fan`** 风扇控制界面及 `wifi-scripts`。
  - **应用层精简 + 预置主路由常用内核模块**：在 Kwrt 精简默认包基础上，内置 VXLAN（`kmod-vxlan`、`vxlan`、`luci-proto-vxlan`）、`ethtool`，以及未来转主路由常用的 `kmod-*` 底层驱动（`kmod-tun`、`kmod-nft-tproxy`、`kmod-nft-socket`、`kmod-nft-nat`、`kmod-inet-diag`、`kmod-netlink-diag`、`kmod-wireguard`、`kmod-usb3`、`kmod-usb-storage`、`kmod-usb-storage-uas`、`kmod-fs-ext4/vfat/exfat/ntfs3/ksmbd`、`kmod-sched-cake`、`kmod-ifb`）。
  - **开启 `CONFIG_ALL_KMODS=y` 并自动发布 Release**：编译全部配套 `kmods`（`.ipk`）并打包为 `kwrt-tr3600-v1-kmods.tar.gz` / `kwrt-tr3600-v1-packages.tar.gz`，随 `*tr3600*sysupgrade.bin`、`sha256sums`、`profiles.json` 自动发布至 [Releases](https://github.com/DXG2066/Kwrt/releases) 永久保存。
  - **兼容 Kwrt 在线插件源**：保留 Kwrt 原生 `vermagic='1'` 与 `opkg` 配置，既可离线安装 Release 里的 `kmods`，也可通过后台 / SSH 直接使用 `dl.openwrt.ai` 插件源。
  - **集成工具链缓存（`cachewrtbuild`）**：首次编译约 45–70 分钟；后续微调或同步上游重编仅需约 15–20 分钟（手动触发时可勾选 `nocache` 执行全新编译）。

---

## 使用方法

### 触发在线编译
1. 打开仓库 **Actions** → 选择 **`Build Kwrt 25.12 for Cudy TR3600 v1`** → 点击 **Run workflow**（默认启用工具链缓存；如需清空缓存重编，勾选 `nocache`）。
2. 编译完成后在 [Releases](https://github.com/DXG2066/Kwrt/releases) 下载 `*tr3600*sysupgrade.bin`。

### 刷入与默认配置
- 在路由器现有 OpenWrt/Kwrt 后台 → **系统 → 备份与升级** 上传 `*sysupgrade.bin`（跨分支切换建议**取消勾选保留配置**）。
- Kwrt 默认管理地址为 **`http://10.0.0.1`**，默认包管理器为 **`opkg`**。

### 同步上游 Kwrt 更新
1. 在 GitHub 仓库首页点击 **Sync fork → Update branch** 同步 `kiddin9/Kwrt` 的 `25.12` 最新提交。
2. 如上游尚未合并 EEE 修复，检查 `tr3600.patch` 中的 4 行 `eee-broken-*` 仍在即可重新触发 `Build Kwrt 25.12 for Cudy TR3600 v1` 编译新版。

---

## 上游 Kwrt 原版说明

#### 固件下载与在线定制: [openwrt.ai](https://openwrt.ai)

### openwrt 软路由固件

#### 基于官方openwrt-25.12最新稳定分支, 并基于国内使用喜欢做大量优化

#### 原生极致纯净, 固件默认只包含基础上网功能, 后台在线选装插件, 或在线定制包含指定插件的固件

#### 自建在线插件仓库 [dl.openwrt.ai](https://dl.openwrt.ai), 额外收录三方插件1000+, 插件库日更

##### TG群: [Kwrt交流群](https://t.me/opkwrt)

<img src="assets/p1.png" alt="" width="800">

<img src="assets/p2.png" alt="" width="800">

<img src="assets/p3.png" alt="" width="800">

<img src="assets/p4.png" alt="" width="800">

<img src="assets/p5.png" alt="" width="800">


## Acknowledgments

- [Kwrt (kiddin9/Kwrt)](https://github.com/kiddin9/Kwrt)
- [OpenWrt](https://github.com/openwrt/openwrt)
- [Lean's OpenWrt](https://github.com/coolsnowwolf/lede)
- [ImmortalWrt](https://github.com/immortalwrt/immortalwrt)
- [iStoreOS](https://github.com/istoreos)
- [unifreq](https://github.com/unifreq/openwrt_packit)
- [ophub](https://github.com/ophub/amlogic-s9xxx-openwrt)
- [hanwckf](https://github.com/hanwckf/immortalwrt-mt798x)
- [aparcar](https://github.com/openwrt/asu)
- [GitHub](https://github.com)
- [GitHub Actions](https://github.com/features/actions)
