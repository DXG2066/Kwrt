---
name: cudy-tr3600-kwrt
description: 为 Cudy TR3600 v1 维护和云编译 Kwrt 25.12 主线固件（DXG2066/Kwrt）的完整工作流。涵盖 TR3600 EEE 丢包修复补丁维护、单机型精简云编译（保留风扇控制 luci-app-fan + kmod-hwmon-pwmfan、VXLAN、主路由 kmods、CONFIG_ALL_KMODS 与工具链缓存）、与上游 kiddin9/Kwrt 同步更新、opkg 插件扩展与 VXLAN AP 配置。当用户需要修改、同步、编译、刷入或排查 DXG2066/Kwrt 的 Cudy TR3600 v1 固件时使用。
---

# Cudy TR3600 v1 — Kwrt 25.12 主线维护与编译指南

本仓库（`DXG2066/Kwrt`，`25.12` 分支，Fork 自 `kiddin9/Kwrt`）是 **Cudy TR3600 v1** 的长期主力固件仓库：复用 Kwrt 的国内优化与 `dl.openwrt.ai` 插件生态，同时修复了上游 Kwrt 缺失的 TR3600 网口 EEE 补丁。

## 关键架构与定制点（改动前必读）

1. **EEE 丢包修复位置**：`devices/mediatek_filogic/patches/tr3600.patch`
   - 在 `mt7987b-cudy-tr3600-v1.dts` 的 `phy1: phy@1`（WAN RTL8221B）与 `phy15: phy@15`（LAN 内置 PHY）下均添加了：
     ```dts
     eee-broken-100tx;
     eee-broken-1000t;
     ```
   - **补丁行号注意**：修改 `tr3600.patch` 的新文件 hunk 时，必须同步保持 hunk 头 `@@ -0,0 +1,296 @@` 与实际行数严格一致，否则 `patch` 步骤会报错失败。
   - 仓库另保留仅含这 4 行改动的干净分支 `fix-tr3600-eee`，用于向上游提 PR。
2. **最小侵入原则（便于 `Sync fork`）**：
   - 不要修改上游的 `.github/workflows/Openwrt-AutoBuild.yml`、`devices/common/` 及 `devices/mediatek_filogic/.config`。
   - 所有 TR3600 专属编译配置全部放在独立工作流 `.github/workflows/build-tr3600.yml` 中，通过后置覆盖 `.config` 生效。
3. **风扇控制不可精简**：
   - `build-tr3600.yml` 必须保留 `CONFIG_PACKAGE_kmod-hwmon-pwmfan=y`（驱动）和 `CONFIG_PACKAGE_luci-app-fan=y`（Kwrt 风扇控制 UI），配合 DTS 四档温控曲线工作。
4. **单机型覆盖项（防止编译超时）**：
   - 上游 `devices/common/.config` 开启了多机型与 ImageBuilder，必须在 `build-tr3600.yml` 中先删除再关闭 `CONFIG_TARGET_MULTI_PROFILE`、`CONFIG_TARGET_ALL_PROFILES`、`CONFIG_ALL_NONSHARED`、`CONFIG_IB`、`CONFIG_IB_STANDALONE`，并锁定 `CONFIG_TARGET_mediatek_filogic_DEVICE_cudy_tr3600-v1=y` 及 `CONFIG_PACKAGE_wifi-scripts=y`。
5. **Kwrt 特有机制**：
   - 包管理器为 **`opkg`**（`CONFIG_USE_APK=n`），不是 `apk`。
   - `devices/common/diy.sh` 将内核 `vermagic` 固定为 `'1'` 并配置 `dl.openwrt.ai/releases/25.12`，因此在线安装 Kwrt 插件库兼容度极高；同时我们仍开启 `CONFIG_ALL_KMODS=y` 并归档全套 `.ipk` 到 Release 做双保险。
   - 默认管理地址为 **`10.0.0.1`**（由 `devices/common/diy.sh` 设定）。

## 阶段一：云编译（GitHub Actions）

- 工作流文件：`.github/workflows/build-tr3600.yml`（`Build Kwrt 25.12 for Cudy TR3600 v1`）。
- 已集成 `cachewrtbuild` 工具链缓存：首次全编约 45–70 分钟，后续重编约 15–20 分钟。
- 触发命令：
  ```powershell
  # 常规触发（复用工具链缓存）
  gh workflow run build-tr3600.yml -R DXG2066/Kwrt --ref 25.12

  # 强制清空缓存全新编译
  gh workflow run build-tr3600.yml -R DXG2066/Kwrt --ref 25.12 -f nocache=true
  ```
- 若本地修改了 `.github/workflows/build-tr3600.yml`，推送前确保 `gh` 具备 `workflow` 权限：
  ```powershell
  gh auth refresh -h github.com -s workflow; gh auth setup-git
  ```
- 产物自动发布至 `https://github.com/DXG2066/Kwrt/releases`：`*tr3600*sysupgrade.bin`、`sha256sums`、`profiles.json`、`kwrt-tr3600-v1-kmods.tar.gz` / `kwrt-tr3600-v1-packages.tar.gz`。

## 阶段二：同步上游 `kiddin9/Kwrt` 更新

1. 在 GitHub 页面点击 **Sync fork** 或本地合并上游 `kiddin9/Kwrt` 的 `25.12` 分支。
2. 若合并 `devices/mediatek_filogic/patches/tr3600.patch` 出现冲突：
   - 检查上游是否已合入 `eee-broken-100tx;` 和 `eee-broken-1000t;`；
   - 若上游已合入，直接采用上游版本；若未合入，保留上述 4 行并核对 `@@ -0,0 +1,<行数> @@`。
3. 重新触发 `build-tr3600.yml` 即可生成同步后的新版固件。

## 阶段三：刷机与常用配置

### 刷入与验证
1. 在现有 OpenWrt/Kwrt 后台 → 系统 → 备份与升级 → 上传 `*tr3600*sysupgrade.bin`（跨分支切换**取消勾选保留配置**）。
2. 重启后访问 `http://10.0.0.1` 登录，核对：
   - **风扇控制**：后台可见风扇控制菜单（`luci-app-fan`），SSH 中 `lsmod | grep pwm_fan` 有输出；
   - **WAN 口大包不丢包**：`ping <上级网关> -f -l 1372 -n 50` 与 `-l 1472 -n 50` 均 0% 丢包；
   - **VXLAN 可用**：网络 → 接口 → 添加新接口中可选 `VXLAN (RFC7348)`。

### VXLAN 无线 AP 恢复参考
1. **WAN 静态底层地址**：`192.168.3.76/24`，网关与 DNS 填上级路由 `192.168.3.1`。
2. **新建 VXLAN 接口 `vx_ap`**：对端 IP `192.168.3.75`（主路由底层地址），绑定 `wan`，VNI 与端口同主路由 `vx_main`（默认端口 `4789`）。
3. **桥接与 LAN AP 模式**：将 `vxlan-vx_ap` 加入 `br-lan`；LAN IP 设为 `10.10.10.250/24`，网关与 DNS 指向主路由 `10.10.10.252`；勾选忽略 LAN DHCP，关闭 RA / DHCPv6 / NDP 代理。
4. **Wi-Fi**：绑定 `lan`，按需开启 802.11r 与其他 AP 保持同一移动域实现漫游。

### 未来转主路由扩展软件
- Kwrt 使用 `opkg`，可直接从 Kwrt 软件源安装应用（底层 `tun` / `nft-tproxy` / `wireguard` / `usb3` / `fs-*` / `ksmbd` / `cake` 等 `kmod-*` 已预置进固件）：
  ```sh
  opkg update
  opkg install <软件包名>
  ```
- 若遇冷门内核模块缺失，从对应版本 Release 下载 `kwrt-tr3600-v1-kmods.tar.gz` / `packages.tar.gz` 离线安装：
  ```sh
  opkg install /tmp/kmod-xxx.ipk
  ```
