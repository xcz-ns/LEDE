<p align="center">
  <img src="./assets/readme/banner.png" width="100%" alt="LEDE 固件自动编译 —— 基于 GitHub Actions 的多设备 OpenWrt/LEDE 固件云端编译">
</p>

<div align="center">

[![CI](https://img.shields.io/badge/CI-GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)](https://github.com/xcz-ns/LEDE/actions)
[![源码](https://img.shields.io/badge/源码-coolsnowwolf%2Flede-00B65A?style=flat-square)](https://github.com/coolsnowwolf/lede)
[![设备](https://img.shields.io/badge/设备-3%20款-4D6BFE?style=flat-square)]()

[支持设备](#2-支持的设备) · [快速开始](#5-快速开始) · [配置项](#6-配置项说明) · [编译产物](#7-编译产物与发布) · [常见问题](#9-常见问题)

</div>

---

## 1. 它是什么（项目定位）

基于 GitHub Actions 与 [coolsnowwolf/lede](https://github.com/coolsnowwolf/lede) 源码的多设备 OpenWrt/LEDE 固件自动编译项目。通过云端 CI 一键编译，产物自动发布到 GitHub Releases，并可同步至 WebDAV。

适用于不想本地搭建编译环境、需要定期跟进上游源码并获取预装常用插件固件的用户；x86 固件默认按旁路由配置，同时输出虚拟机镜像。

核心能力：

- 三个设备配置目录，由 `OpenWrt_Build.yml` 手动触发，运行于 `ubuntu-22.04`，仅仓库所有者可触发。
- 通过各设备的 `custom.sh` 更新 feeds、拉取第三方插件、预集成对应架构二进制，并动态生成 `.config`。
- 使用 LVM 合并根分区与 `/mnt` 可用空间挂载 `/github-builder`，配合 `xcz-ns/cachewrtbuild` 的 ccache 与工具链缓存加速。
- 编译成功后自动发布 Release（tag：`YYYYMMDD-HHMM-<设备名>`），可选 Telegram 通知与 WebDAV 同步。

## 2. 支持的设备

| 设备目录（MODEL） | 设备型号 | 目标平台（`.config`） | 默认网络与形态 |
|---|---|---|---|
| `LEDE_Cudy` | Cudy TR3000 | `mediatek/filogic`，`cudy_tr3000-mod` | LAN `eth1` `192.168.10.1`；WAN `eth0` 静态 `192.168.11.31`；Dropbear 端口 `10002`、仅密钥登录 |
| `LEDE_R3S` | FriendlyElec NanoPi R3S | `rockchip/armv8`，`friendlyarm_nanopi-r3s`（内核由 6.18 改为 6.12） | LAN `eth1` `192.168.0.1`；WAN `eth0`；rootfs 2048 MB；含 Docker、Filebrowser、Samba4 |
| `LEDE_x86` | x86_64 通用 | `x86/64`，`Generic` | 旁路由：删除 WAN，LAN `eth0` 静态 `192.168.11.103/24`，网关与 DNS `192.168.11.1`；rootfs 2048 MB；输出 qcow2 / vhdx / vmdk |

三款设备均预装 Argon 主题、ttyd、OpenClash、Lucky 等组件；具体包列表以各设备 `custom.sh` 生成的 `.config` 为准。

## 3. 目录结构

```text
.
├── .github/workflows/
│   ├── OpenWrt_Build.yml               # 固件编译主工作流（手动触发）
│   ├── OpenWrt_Toolchain_Build.yml     # 工具链与缓存预热编译
│   ├── Export_Caches_to_Artifacts.yml  # 导出工具链与 ccache 缓存
│   ├── Action_Clean.yml                # Release 与运行记录清理
│   └── Sync Releases to WebDAV.yml     # Release 同步至 WebDAV
├── build/
│   ├── LEDE_Cudy/                      # Cudy TR3000 配置
│   │   ├── settings.ini                # 编译参数与上传开关
│   │   ├── custom.sh                   # 换源、第三方包、二进制预集成、生成 .config
│   │   ├── files/                      # 覆盖到固件根文件系统的文件
│   │   └── sources/                    # 可选：覆盖到源码树的补丁/文件
│   ├── LEDE_R3S/                       # NanoPi R3S 配置（含 sources/ 补丁）
│   ├── LEDE_x86/                       # x86_64 配置（含 sources/ 补丁）
│   └── scripts/files/                  # 三款设备共用的根文件系统文件与 uci-defaults
├── .gitignore
└── README.md
```

> `build/<MODEL>/.config` 不在仓库中（被 `.gitignore` 忽略），由对应 `custom.sh` 在编译时生成；`sources/` 目录当前仅 `LEDE_R3S` 与 `LEDE_x86` 使用（dockerd 补丁）。

## 4. 构建流程与常用命令

### 4.1 工作流一览

| 工作流 | 触发方式 | 主要输入 | 作用 |
|---|---|---|---|
| `OpenWrt_Build.yml` | 手动 | `MODEL`、`CACHE_BUILD`、`SSH_ACTION` | 按设备编译固件、上传 Artifacts 并发布 Release |
| `OpenWrt_Toolchain_Build.yml` | 手动 | `MODEL`、`CACHE_BUILD` | 按设备生成最小目标 `.config` 编译，上传 `<MODEL>_OpenWrt`，用于预热工具链与缓存 |
| `Export_Caches_to_Artifacts.yml` | 上游成功或手动 | `MODEL`、`RESTORE_CACHE` | 恢复缓存并将 `staging_dir/host*`、`tool*`、`.ccache` 打包为 `Cache_<MODEL>`（保留 7 天） |
| `Action_Clean.yml` | 上述三个工作流完成或手动 | 见 8.1 | 清理旧 Release 与工作流运行记录 |
| `Sync Releases to WebDAV.yml` | `OpenWrt_Build` 成功或手动 | `target` | 下载最新 Release 资产并上传至 WebDAV |

### 4.2 主编译流程

<p align="center">
  <img src="./assets/readme/flow.png" width="100%" alt="一次构建怎么产出固件：解析参数 → 准备环境 → 生成配置 → 执行编译 → 发布产物">
</p>

1. `prepare` 解析 `MODEL` 生成构建矩阵，并加载 `build/<MODEL>/settings.ini` 到环境变量。
2. 释放磁盘空间、安装编译依赖，用 LVM 合并 `/` 与 `/mnt` 可用空间并挂载到 `/github-builder`。
3. 按 `REPO_URL` / `REPO_BRANCH` 克隆源码（设置 `REPO_COMMIT` 时检出指定提交）；`CACHE_BUILD=true` 时启用 ccache 与工具链缓存。
4. 精简 `include/target.mk` 默认预装包，执行 `CUSTOM_SH`；依次复制 `build/scripts/files/`、`build/<MODEL>/files/` 与 `build/<MODEL>/sources/`，将 `custom.sh` 生成的 `.config` 作为固件配置并执行 `make defconfig`（`UPLOAD_SDK=true` 时追加 `CONFIG_SDK=y`）。
5. 预下载源码包后执行多线程编译，失败时单线程重试并输出详细日志。
6. 分类整理产物，上传 Actions Artifacts，按 `UPLOAD_RELEASE` 发布 Release；`TELEGRAM_BOT=true` 时发送 Telegram 通知。

### 4.3 常用命令（CI 内执行）

| 命令 | 用途 |
|---|---|
| `git clone -b "$REPO_BRANCH" --single-branch "$REPO_URL" "$BUILDER_DIR/openwrt"` | 拉取指定分支的上游源码 |
| `./scripts/feeds update -a` / `./scripts/feeds install -a -f` | 在 `custom.sh` 中更新 feeds、清除冲突包后强制安装 |
| `make defconfig` | 按 `.config` 生成完整编译配置 |
| `make download -j8` | 多线程预下载源码包，并删除小于 1024 字节的残缺文件 |
| `make -j$(nproc) \|\| make -j1 \|\| make -j1 V=s` | 多线程编译；失败时降级为单线程并输出详细日志 |

## 5. 快速开始

### 5.1 前置条件

- 一个 GitHub 账号；若 Fork 到自己的仓库运行，需开启 Actions 并配置所需 Secrets（见 8.3）。
- 无需本地编译环境，Runner 为 `ubuntu-22.04`，依赖由工作流自动安装。
- 开启 `SSH_ACTION` 或 `SSH_ACTIONS` 调试时，需配置 `TELEGRAM_BOT_TOKEN` 与 `TELEGRAM_CHAT_ID`（`db-one/debugger-action` 通过 Telegram 提供接入）。
- 刷机前确认设备型号与镜像匹配，并自行备份原配置。

### 5.2 触发编译

1. 进入仓库 **Actions** → **OpenWrt_Build** → **Run workflow**。
2. 选择 `MODEL`：`LEDE_Cudy`、`LEDE_x86` 或 `LEDE_R3S`。
3. 按需设置 `CACHE_BUILD`（默认 `true`，缓存加速）与 `SSH_ACTION`（默认 `false`，SSH 远程调试）。
4. 等待运行成功，在 **Releases** 下载对应 tag 的资产，或在 Actions 运行页下载 Artifacts。

### 5.3 定制固件

| 需求 | 修改位置 |
|---|---|
| 增删 LuCI 插件、主题、内核驱动 | `build/<MODEL>/custom.sh` 模块 3（生成 `.config`）与模块 1（feeds/第三方包） |
| 修改默认网络、Wi-Fi、防火墙、服务端口 | `build/<MODEL>/custom.sh` 模块 2 与 `build/<MODEL>/files/etc/config/` |
| 修改预置 SSH 公钥、Filebrowser 数据库等 | `build/<MODEL>/files/` 下对应文件 |
| 添加三款设备共用的根文件系统文件 | `build/scripts/files/` |
| 给源码树打补丁或覆盖源码文件 | `build/<MODEL>/sources/`（工作流会复制到源码根目录） |
| 切换源码地址/分支/提交、调整上传开关 | `build/<MODEL>/settings.ini` |

新增设备时，需同步更新 `OpenWrt_Build.yml`、`OpenWrt_Toolchain_Build.yml`、`Export_Caches_to_Artifacts.yml`、`Action_Clean.yml` 与 `Sync Releases to WebDAV.yml` 中的设备清单。

## 6. 配置项说明

### 6.1 `build/<MODEL>/settings.ini`

| 参数 | 默认值 | 说明 |
|---|---|---|
| `REPO_URL` | `https://github.com/coolsnowwolf/lede` | 固件源码仓库 |
| `REPO_BRANCH` | `master` | 源码分支 |
| `REPO_COMMIT` | 空 | 指定源码提交；为空时使用分支最新提交 |
| `CONFIG_FILE` | `.config` | `custom.sh` 生成的固件配置文件名（相对 `$WORKPATH`） |
| `CUSTOM_SH` | `custom.sh` | 自定义脚本文件名 |
| `FIRMWARE_MESSAGE` | `LEDE_Cudy` / `LEDE_R3S` / `LEDE_x86` | Release 标题与 Telegram 通知中的固件名 |
| `SSH_ACTIONS` | `false` | 是否按配置开启 SSH 远程调试 |
| `UPLOAD_FIRMWARE` | `true` | 上传固件镜像 Artifact |
| `UPLOAD_IPK` | `true` | 上传 IPK 插件包 Artifact |
| `UPLOAD_CONFIG` | `true` | 上传 `.config`、`.buildinfo`、`.manifest` Artifact |
| `UPLOAD_SDK` | `true` | 上传 SDK Artifact；为 `true` 时向 `.config` 追加 `CONFIG_SDK=y` |
| `UPLOAD_TOOLCHAIN` | `false` | 上传 Toolchain Artifact |
| `UPLOAD_RELEASE` | `true` | 发布 Release（使用 `MY_GITHUB_TOKEN`） |
| `TELEGRAM_BOT` | `true` | 编译成功后发送 Telegram 通知 |
| `UPLOAD_QCOW2` / `UPLOAD_VHDX` / `UPLOAD_VMDK` | 仅 `LEDE_x86`：`true` | 工作流读取到环境变量，但目前未作为上传条件；虚拟机镜像按文件名归入 `pvekvm/` `hyperv/` `vmware/` 并随 Release 发布 |

此外，`UPLOAD_TARGETS=true` 在主工作流中固定设置，完整 `bin/` 目录始终作为 Artifact 上传。

### 6.2 预置文件与安全提示

`files/etc/config/` 中的 UCI 配置（`network`、`firewall`、`wireless`、`dropbear`、`ttyd`、`openclash`、`lucky`、`filebrowser`、`turboacc` 等）以及 `files/etc/dropbear/authorized_keys`、`files/etc/filebrowser.db` 会直接打进固件，其中含预置的 Wi-Fi 密钥、Filebrowser 管理员密码与 SSH 公钥。公开分发或部署前请务必替换敏感信息。

## 7. 编译产物与发布

### 7.1 GitHub Releases

Release tag 为 `YYYYMMDD-HHMM-<MODEL>`（时区 `Asia/Shanghai`），标题为 `YYYY年MM月DD日-HH点MM分 「 <FIRMWARE_MESSAGE> 」`，正文包含源码与分支、内核版本、编译时间、编译耗时和已选 LuCI 插件列表。

| 资产类别 | 来源与匹配规则 | 说明 |
|---|---|---|
| 固件镜像 | `artifact/firmware/*`：`*.itb`、`*sysupgrade.tar*`、`*.bin`、`*imagebuilder*`、`*.img*`、`*rootfs*` | sysupgrade / rootfs / ImageBuilder 等，可用于刷机或二次打包 |
| SDK | `artifact/sdk/*`：`*sdk*` | 按 `UPLOAD_SDK` 生成 |
| Toolchain | `artifact/toolchain/*`：`*toolchain*` | 按 `UPLOAD_TOOLCHAIN` 生成 |
| 虚拟机镜像 | `artifact/pvekvm/*`、`hyperv/*`、`vmware/*`：`*squashfs*efi*qcow2*` 等 | 仅 `LEDE_x86` 配置启用对应镜像选项 |

### 7.2 Actions Artifacts（不随 Release 发布）

| Artifact 名称 | 内容 | 控制开关 |
|---|---|---|
| `<MODEL>_OpenWrt_bin_<MM-DD HH.MM>` | 完整 `bin/` 目录 | 固定 `UPLOAD_TARGETS=true` |
| `<MODEL>_OpenWrt_firmware_<MM-DD HH.MM>` | 固件镜像 | `UPLOAD_FIRMWARE` |
| `<MODEL>_OpenWrt_package_<MM-DD HH.MM>` | IPK 插件包 | `UPLOAD_IPK` |
| `<MODEL>_OpenWrt_buildinfo_<MM-DD HH.MM>` | `.config`、`.buildinfo`、`.manifest` | `UPLOAD_CONFIG` |
| `<MODEL>_OpenWrt_sdk_<MM-DD HH.MM>` | SDK | `UPLOAD_SDK` |
| `<MODEL>_OpenWrt_toolchain_<MM-DD HH.MM>` | Toolchain | `UPLOAD_TOOLCHAIN` |

## 8. 自动化工作流与清理策略

### 8.1 清理策略（`Action_Clean.yml`）

- 触发：`OpenWrt_Build`、`OpenWrt_Toolchain_Build`、`Export_Caches_to_Artifacts` 完成后，或手动运行。
- Release：按 tag 后缀 `-LEDE_Cudy` / `-LEDE_R3S` / `-LEDE_x86` 分组，各保留最新 `keep_releases`（默认 3）个，删除更早的 Release 及 tag。
- 运行记录：自动清除 `neutral` / `cancelled` / `skipped`；`OpenWrt_Build` 按设备各保留最新 3 条成功记录，`OpenWrt_Toolchain_Build` 与 `Export_Caches_to_Artifacts` 各保留 3 条成功记录；并清理本工作流自身的历史记录。
- 手动输入：`keep_releases`、`keep_build_runs`、`keep_toolchain_runs`、`keep_export_runs`、`retain_days`（0 为不限）、`clean_failed_runs`（勾选后额外清空失败/取消/超时记录）。

### 8.2 WebDAV 同步（`Sync Releases to WebDAV.yml`）

`OpenWrt_Build` 成功后自动运行，也可手动选择 `target`（`all` / `LEDE_x86` / `LEDE_Cudy` / `LEDE_R3S`）。按设备关键字从最近 30 个 Release 中查找最新版本，下载全部资产并 PUT 到 WebDAV 对应设备目录（位于 `https://zos.xczns.top:5006/.../Github Release/LEDE_<设备>`），完成后清理本工作流历史记录。

### 8.3 所需 Secrets

| Secret | 用途 | 涉及工作流 |
|---|---|---|
| `MY_GITHUB_TOKEN` | 创建/删除 Release 与 tag、清理运行记录 | `OpenWrt_Build`、`Action_Clean` |
| `TELEGRAM_BOT_TOKEN` | Telegram 通知与 SSH 调试接入 | `OpenWrt_Build` |
| `TELEGRAM_CHAT_ID` | Telegram 通知目标与 SSH 调试接入 | `OpenWrt_Build` |
| `WEBDAV_USER` / `WEBDAV_PASS` | WebDAV 认证 | `Sync Releases to WebDAV` |
| `GITHUB_TOKEN`（内置） | 删除工作流运行记录、清理自身历史 | `Action_Clean`、`Sync Releases to WebDAV` |

## 9. 常见问题

**为什么仓库里找不到 `.config`？** `.config` 被 `.gitignore` 忽略，由各设备的 `custom.sh` 在编译时生成；调整固件组件请编辑 `custom.sh` 模块 3。

**为什么无法触发编译？** `OpenWrt_Build.yml` 的 `prepare` 任务限制仅仓库所有者可触发；Fork 后请使用自己的账号运行。

**IPK 插件包和 `.config` 在哪里下载？** 它们作为 Actions Artifacts 上传，不在 Release 资产中；Release 包含固件、SDK、Toolchain 与虚拟机镜像。

**编译失败如何排查？** 开启 `SSH_ACTION` 进入远程终端检查，或查看日志中 `make -j1 V=s` 的详细输出，并确认上游源码与第三方 feeds 可访问。

**x86 镜像能否直接作主路由？** 默认配置为旁路由（LAN `192.168.11.103`、已删除 WAN 并配置转发规则）；作主路由需在 `LEDE_x86/custom.sh` 中调整网络与防火墙设置。

## 10. License 与致谢

- 本仓库未附带 LICENSE 文件，也未声明独立许可证；上游 [coolsnowwolf/lede](https://github.com/coolsnowwolf/lede) 及 `custom.sh` 引入的第三方软件包各自遵循其原仓库许可。
- 仓库未包含 CONTRIBUTING.md 或独立的贡献指南。
- 关联项目：[xcz-ns/LEDE_ImageBuilder](https://github.com/xcz-ns/LEDE_ImageBuilder)（基于本项目 Release 中的 ImageBuilder 进行二次定制打包）。
- 感谢 [coolsnowwolf](https://github.com/coolsnowwolf) 及所有 LEDE/OpenWrt 贡献者的无私分享！
