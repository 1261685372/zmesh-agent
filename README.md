# ZMesh Agent — 面向标准 OpenWrt 与异构路由器的 EasyMesh R2 + ZMesh-Ext v1 受控微代理

**简体中文** | [English](README_EN.md)

[![License: GPL-2.0-only](https://img.shields.io/badge/License-GPL--2.0--only-blue.svg)](LICENSE)
[![OpenWrt](https://img.shields.io/badge/OpenWrt-23.05%20%7C%2024.10%20%7C%2025.12-00B5E2.svg)](https://openwrt.org/)
[![C11 POSIX](https://img.shields.io/badge/C-POSIX%20C11-555555.svg)](#架构与后端兼容矩阵-v120)

**`zmesh-agent`** 是一个零外部库依赖、严格静态编译（`-DZMESH_STATIC_ONLY`）的纯 POSIX C11 受控端微代理，**定位为取代 [`zmesh-prplmesh`](https://github.com/fxfall/zmesh-prplmesh) 的下一代轻量化原生 Mesh Agent**。它既可作为 **任意标准 OpenWrt / ImmortalWrt 路由器（`mac80211`/`UCI`/`ubus`/`hostapd`）** 的全功能子节点代理，也完整支持 **无法通过原厂协议或 `prplMesh` 纳管的闭源驱动与异构平台**（Qualcomm QSDK 12.x / MediaTek `mtwifi`/`mt_dbdc` / Airoha `AN7581`）。

开源版本已**完全移除专有 NPU 卸载依赖**，全部数据面与漫游清理均基于标准 Linux/OpenWrt 内核与无线驱动接口实现：

1. **被任意第三方 EasyMesh 控制器原生识别**：默认内置标准 **IEEE 1905.1a / WFA EasyMesh R2 + WSC 2.0 M1–M2**（支持多射频 `0x0003` / `0x8003` / `0x8007` / `0x800C` / `0x8014` / `0x8016` / `0x000A`），任何商业 EasyMesh 主路由、`zmeshd` 或 `prplMesh` 控制器均可直接发现并纳管。
2. **对接 `zmeshd` 自动升级 `ZMesh-Ext v1` 增强模式**：在标准 1905.1 帧中携带 **`ZMesh-Ext v1`（IEEE LAA `OUI 02:5A:4D`）**；`zmeshd` 识别后自动启用完整增强能力，突破传统 `prplMesh` / EasyMesh 的协议与平台限制，提供 Canonical IR 增量配置同步、802.11k 精确邻区注入 (`0x0A`)、802.11r 确定性 FT-SAE 密钥协同 (`0x0B`)、802.11v BTM 漫游引导、跨节点 `0x09 ROAM_FLUSH` 幽灵终端与 FDB 即时清理、脱离式 `setsid()` 2PC 死人开关防失联自动回滚、HMAC-SHA256 防重放与 UDP `19051` (`"ZM19"`) 跨网段穿透。

---

## 为何推出 `zmesh-agent` 取代 `zmesh-prplmesh`

早期基于上游 `prplMesh 6.2.0` 的 [`zmesh-prplmesh`](https://github.com/fxfall/zmesh-prplmesh) 在标准 OpenWrt 上存在编译链笨重、运行时体积庞大、强依赖完整版 `wpad`、仅支持 `mac80211` 以及缺乏跨节点 802.11k/v/r FT-SAE 协同与 2PC 防失联回滚等瓶颈。**`zmesh-agent` 以纯 C11 单二进制重构受控端，全面取代 `zmesh-prplmesh` 并扩展出更多生产级特性：**

| 对比维度 | `zmesh-prplmesh`（旧基线） | `zmesh-agent`（推荐替代，v1.2.0） |
| :--- | :--- | :--- |
| **二进制体积与运行依赖** | C++14 + OpenSSL + `libnl` + 多进程守护（约 **20 MB+**），编译需 `python3/host` 与 `python-yaml/host` | 纯 POSIX C11 单一静态二进制（Stripped **~130 KiB**，Gzip **~73 KiB**），**零外部动态库依赖**、零 `dlopen`、零 `system()`/`popen()` |
| **`wpad` 变体兼容性** | 必须移除默认 `wpad-basic-*` 并替换为完整 `wpad-openssl`/`wpad-mbedtls`/`wpad-wolfssl` | **原生兼容默认 `wpad-basic-*` 与完整 `wpad-*`**，无需替换系统无线认证栈即可接入 `zmeshd` |
| **协议栈与扩展能力** | 仅标准 EasyMesh R2 + WSC M1–M2 | **EasyMesh R2 + WSC M1–M2（支持 `-DZMESH_NO_WSC` 裁剪）+ 统一 `ZMesh-Ext` (`OUI 02:5A:4D`, SubType `0x01..0x1F` / Capability `bits 0..25`, `zmesh_wire_defs.h` 单一真源) + UDP `19051` (`"ZM19"`) 穿透** |
| **802.11k/v/r 无缝漫游协同** | 仅支持基础 WSC SSID/密码下发，缺少跨节点 FT-SAE 密钥同步与漫游后残留清理 | 原生支持 **802.11k `0x0A` exact-SSID 邻区注入**、**802.11r `0x0B` 确定性 `HMAC-SHA256` FT-SAE `r0kh`/`r1kh` 下发与退化清理**、**802.11v BTM 引导**、**`0x09 ROAM_FLUSH` FDB 与幽灵 STA 即时清理** |
| **配置变更安全性与防失联** | 直接写入配置并热重载，异常配置或断电易导致无线失联 | **脱离式 `setsid()` 2PC 死人开关自动回滚** + `/etc/zte-mesh-net-pending` 断电自恢复哨兵 + `--dry-run-intent` 零副作用预演 |
| **配置范围（多网与单机覆写）** | 仅基础主 SSID 同步 | 完整 Canonical IR 增量同步：主网、双频合一、Guest/IoT 多 SSID、MAC ACL、按节点射频信道/功率/禁用覆写 |
| **硬件与固件覆盖范围** | 仅限标准 OpenWrt `mac80211` | **标准 OpenWrt (`mac80211`/`mt76`/`ath11k`/`brcm`) + QWRT 全平台（Qualcomm QSDK 12.x / MediaTek `mtwifi`/`mt_dbdc` / Airoha `AN7581`）+ 按需 FTTR 子猫纳管** |
| **与本机主控 `zmeshd` 共存** | 需手工通过 `prplmesh-ctl` 切换角色 | 内置与本机 `zmeshd`（`role='controller'`）的**双向自动互斥退让**，主控路由可无缝自管本机 Wi-Fi |

---

## 架构与后端兼容矩阵 (`v1.2.0`)

| 模块 / 后端 | 适用固件与芯片平台 | 核心机制与关键反证保护 | 状态 |
| :--- | :--- | :--- | :--- |
| **Core + Net (`zmesh_agent_*`)** | Linux `AF_PACKET` (`0x893A` + 4 指令 Classic BPF) + UDP `19051` (`"ZM19"`) | 真实网桥 `AL-MAC` 自动绑定、WSC 双频 `0x0008` 5s 防重入锁、`ops->detect_backhaul` 实时上联真值遥测、商业控制器存活自动 Commit 2PC、原子 `/tmp/zmesh-agent/status.json`、与本机主控 `zmeshd` 启动自动互斥退让 | ✅ 已完成 |
| **`openwrt` 原生后端（兼容 `generic` / `mac80211` / `zwrt` 别名）** | **任意标准 OpenWrt / ImmortalWrt 路由器**（OpenWrt 23.05 / 24.10 / 25.12，`mac80211` / `mt76` / `ath11k` / `brcm` 等标准驱动，**零专有 NPU 耦合**） | 幂等 UCI 无线配置同步、802.11k `rrm_nr_set` 精准 exact-SSID 邻区注入、802.11r 确定性 `HMAC-SHA256` FT-SAE `r0kh`/`r1kh` 密钥下发与非 11r 自动清理、16B `/sys/class/net/<br>/brforward` 回程真值探测、漫游后标准 `bridge fdb del` + `hostapd` 幽灵 STA 清理、`setsid()` 2PC 防失联自动回滚（`fttr0` 存在时按需启用 FTTR 自动纳管） | ✅ 已完成 |
| **`qwrt` 统一硬件兼容层（兼容 `qwrt-qcom` / `qwrt-mtk` 别名）** | **QWRT R25/R26 全平台**：<br>1. **Qualcomm QSDK 12.x** (`IPQ60xx`, `IPQ807x`, `IPQ50xx`, `IPQ53xx`, `IPQ95xx`)<br>2. **MediaTek `mtwifi` / `mt_dbdc`** (`MT7981`, `MT7986`, `MT7988`)<br>3. **Airoha + MTK 混合** (`AN7581` + PCIe `MT7916`/`MT7992`) | 16B `brforward` FDB + 四平台有线驱动真值检测、PPE 安全的有线/无线防环（`path_cost=1000` + `mt7916_ap`/`an7581` 免 STP 自动静默 `ApCli`）、全射频 `samessid_disable=1`、3 路径全局 `wpa_supplicant` 探测、零 `fork` `AF_UNIX` 直连 `hostapd` 控制面、15 字符竞争守护进程外科手术式冻结、MTK `SSID=` 末尾提交零断流热下沉 + 双栈 `setsid()` 2PC 自动回滚、QCOM `ecm_db/defunct_all` + MTK `hnat_clear=1` 同步刷新 | ✅ 已完成 |

完整固件逆向取证、多轮推演与反证台账见：
- [`docs/QWRT-QCOM-DEDUCTION-AND-PLAN.md`](docs/QWRT-QCOM-DEDUCTION-AND-PLAN.md)
- [`docs/QWRT-QMESH-UNIFIED-DEDUCTION.md`](docs/QWRT-QMESH-UNIFIED-DEDUCTION.md)

---

## 编译与静态交叉构建

### 1. 标准 OpenWrt 包集成

将 `zmesh-agent` 放入 OpenWrt `package/` 目录，在 `make menuconfig` 中选中 `Network -> Wireless -> zmesh-agent`：
- `CONFIG_ZMESH_AGENT_MOD_ZWRT=y`（默认开启）：编入标准 OpenWrt (`openwrt`/`generic`/`mac80211`/`zwrt`) 原生后端；
- `CONFIG_ZMESH_AGENT_MOD_QWRT`（可选）：按需编入 QWRT 高通/联发科/Airoha 统一兼容层；
- `CONFIG_ZMESH_AGENT_NO_WSC`（可选）：极小 Flash 目标可裁剪 WSC M1–M2，仅保留 `ZMesh-Ext v1`。

> 默认 init 脚本在 `backend` 未指定时自动选择 `openwrt`；若本机同时安装了 `zmesh` 且已作为主控路由器启用（`role='controller'`），`zmesh-agent` 将自动退让不与本机 Wi-Fi 主控冲突；若检测到 `prplmesh.config.enabled='1'` 也会安全退让避免冲突。

### 2. 主机独立构建、ASan/UBSan 测试与 AArch64 静态交叉编译

```sh
# 1. 主机编译 + 全套 8 组 ASan/UBSan 测试矩阵
#    (0 后端基线 + WSC 裁剪 + QCOM 三频 + QMesh/MTK DBDC/4-SoC + L2/UDP E2E + 标准 OpenWrt + FT-SAE 0x0B)
make -C zmesh-agent -f Makefile.standalone clean all

# 2. 仅编入标准 OpenWrt 后端（裁剪 QWRT）
make -C zmesh-agent -f Makefile.standalone ZMESH_MOD_ZWRT=1 ZMESH_MOD_QWRT=0 bin

# 3. 纯 0 预置后端底座构建（不编译具体硬件后端）
make -C zmesh-agent -f Makefile.standalone ZMESH_MOD_ZWRT=0 ZMESH_MOD_QWRT=0 bin

# 4. 交叉编译零依赖静态 AArch64 二进制（按需传入 CROSS_PREFIX 与 STAGING_DIR）
make -C zmesh-agent -f Makefile.standalone \
  CROSS_PREFIX=/path/to/toolchain/bin/aarch64-openwrt-linux-musl- \
  STAGING_DIR=/path/to/staging_dir \
  cross-aarch64
```

统一 `qwrt` (`v1.2.0`) AArch64 静态产物参考实测指标（`aarch64-openwrt-linux-musl-gcc 14.3.0 -Os -static`）：
- Stripped ELF 体积：**`132,624 B`（`129.52 KiB <= 160 KiB`）**，Gzip 体积 **`74,852 B`（`73.10 KiB`）**
- 最大函数栈帧（`.su` 含寄存器保存区）：**`1,184 B`（`<= 1,536 B`）**
- 动态库 / `dlopen` / `system()` / `popen()` / 软浮点符号：**全部为 `0`**，ELF 段页对齐 **`0x10000`（64 KB，兼容 4K/16K/64K 内核）**

---

## 实机 SSH 调试手册（零刷砖 / 零 Flash 污染）

### 第 1 步：部署与后端核验

```sh
# 面向标准 OpenWrt 子节点（已安装 ipk 时路径为 /usr/sbin/zmesh-agent）或临时上传至 /tmp
scp /tmp/zmesh-agent-build/aarch64/zmesh-agent root@<ROUTER_IP>:/tmp/zmesh-agent
ssh root@<ROUTER_IP> "chmod +x /tmp/zmesh-agent && /tmp/zmesh-agent --version && /tmp/zmesh-agent --list-backends"
```

### 第 2 步：只读探测多射频拓扑、有线/无线回程真值与关联终端

```sh
# 标准 OpenWrt 节点探测（QWRT 闭源驱动节点请将 --backend openwrt 替换为 --backend qwrt）
/tmp/zmesh-agent --backend openwrt --probe

# 采集当前各 VAP 下的关联 STA 速率与校准后 RSSI/RCPI
/tmp/zmesh-agent --backend openwrt --dump-stas

# 单步校验 brforward 16B FDB 回程真值与有线+无线防环对账
/tmp/zmesh-agent --backend openwrt --reconcile-backhaul <CONTROLLER_BR_MAC>
```

### 第 3 步：Dry-Run 预演与带 2PC 死人开关的单步配置下发测试

```sh
# 1. 纯预演（不修改任何文件、不执行任何命令）
/tmp/zmesh-agent --backend openwrt --dry-run-intent --ssid "ZMesh-Test" --psk "TestMesh#2026" --akm psk2-sae --ch2g 6 --ch5g 149

# 2. 实机热下发（自动挂载 60 秒脱离式 setsid() 2PC 自动回滚守护，QWRT 默认零 Flash 写入）
/tmp/zmesh-agent --backend openwrt --apply-intent --ssid "ZMesh-Test" --psk "TestMesh#2026" --akm psk2-sae --deadman-sec 60 -v

# 3A. 确认无线连接正常后手动提交 2PC 事务（解除 60 秒自动回滚）
/tmp/zmesh-agent --confirm

# 3B. 或随时一键秒级回滚至修改前快照
/tmp/zmesh-agent --rollback
```

### 第 4 步：单步验证 802.11v BTM 漫游、FDB 清理与无线回程挂载

```sh
# 向指定 STA 发送 802.11v BTM 漫游请求（OpenWrt: phy0-ap0；QCOM: ath0；MTK: ra0/rax0）
/tmp/zmesh-agent --backend openwrt --test-btm <STA_MAC> <TARGET_BSSID> <TARGET_CH> phy0-ap0

# 刷新漫游离开 STA 的标准网桥 FDB 与本地无线残留关联（QWRT 同时刷新 ECM/HNAT）
/tmp/zmesh-agent --backend openwrt --flush-sta <STA_MAC> phy0-ap0

# QWRT 无线回程子节点挂载测试（QCOM 自动 samessid_disable=1 + 4addr WDS；MTK 自动 MWDS ApCli + path_cost=1000）
/tmp/zmesh-agent --backend qwrt --setup-bsta wifi1 ath_bsta0 "ZMesh-Test" "TestMesh#2026" psk2-sae
```

### 第 5 步：启动守护进程与主路由控制器联调

```sh
# 标准 OpenWrt 子节点前台启动
/tmp/zmesh-agent --bridge br-lan --backend openwrt -v

# QWRT 异构子节点前台启动（兼容 qwrt-qcom / qwrt-mtk 别名）
/tmp/zmesh-agent --bridge br-lan --backend qwrt -v

# 若跨三层或网桥隔离调试，可指定主路由 Controller IP 与 ZMesh-Ext 配对密钥
/tmp/zmesh-agent --bridge br-lan --backend openwrt --controller-ip <CTRL_IP> --pair-psk "<SECRET>" -v

# 实时查看运行态、回程 link_tier 与多射频遥测 JSON
cat /tmp/zmesh-agent/status.json
```

> **注意**：QWRT 兼容层所有操作默认仅驻留 `/tmp` 与 `/var/run`，断电重启即 100% 恢复原厂固件初始状态；仅在实机验证全部稳定、确需跨重启保留 UCI 配置时，才附加 `--persist-uci` 参数。

---

## ZMesh 开源生态仓库

| 仓库 | 定位与职责 | 状态 |
| :--- | :--- | :--- |
| **[fxfall/zmesh](https://github.com/fxfall/zmesh)** | **主控端 + 无缝漫游引擎 + OpenWrt LuCI**：包含 `zmeshd`（含本机 Wi-Fi 纳管与 L0/L1/L2 漫游引擎）、`zmeshd-ir`（7 个可裁剪模块）、`zmesh-ctl` 与 `luci-app-zmesh`。 | 核心功能完备 / v1.2.0 |
| **[fxfall/zmesh-agent](https://github.com/fxfall/zmesh-agent)**（本仓库） | **下一代轻量化受控微代理（取代 `zmesh-prplmesh`）**：零依赖静态 C11，原生支持标准 OpenWrt (`mac80211`) 与统一 `qwrt` (QCOM/MTK/AN7581)，输出 EasyMesh R2 + `ZMesh-Ext v1`。 | 已就绪 / v1.2.0 |
| **[fxfall/zmesh-prplmesh](https://github.com/fxfall/zmesh-prplmesh)** | **传统 prplMesh 6.2.0 兼容基线**：仅在需严格复用上游 `prplMesh` 生态时使用，新部署推荐直接采用 `zmesh-agent`。 | 维护兼容 |

---

## 开源协议

本项目基于 [GPL-2.0-only](LICENSE) 许可协议开源。
