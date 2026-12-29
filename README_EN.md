# ZMesh Agent — EasyMesh R2 + ZMesh-Ext v1 Micro-Agent for Standard OpenWrt & Heterogeneous Routers

[简体中文](README.md) | **English**

[![License: GPL-2.0-only](https://img.shields.io/badge/License-GPL--2.0--only-blue.svg)](LICENSE)
[![OpenWrt](https://img.shields.io/badge/OpenWrt-23.05%20%7C%2024.10%20%7C%2025.12-00B5E2.svg)](https://openwrt.org/)
[![C11 POSIX](https://img.shields.io/badge/C-POSIX%20C11-555555.svg)](#architecture--backend-compatibility-matrix-v120)

**`zmesh-agent`** is a zero-dependency, strictly statically compiled (`-DZMESH_STATIC_ONLY`), pure POSIX C11 controlled-node micro-agent **designed as the next-generation lightweight native replacement for [`zmesh-prplmesh`](https://github.com/fxfall/zmesh-prplmesh)**. It serves both as a full-featured satellite agent for **standard OpenWrt / ImmortalWrt routers (`mac80211`/`UCI`/`ubus`/`hostapd`)** and as a unified hardware compatibility agent for **proprietary-driver and heterogeneous router platforms** that cannot join standard Mesh networks cleanly (Qualcomm QSDK 12.x, MediaTek `mtwifi`/`mt_dbdc`, and Airoha `AN7581`).

The open-source release **completely removes proprietary NPU offload dependencies**; all datapath flushing and roaming cleanup run exclusively over standard Linux/OpenWrt kernel and wireless driver interfaces:

1. **Native Interoperability with Any Commercial EasyMesh Controller**: Ships with standard **IEEE 1905.1a / WFA EasyMesh R2 + WSC 2.0 M1–M2** (multi-radio `0x0003` / `0x8003` / `0x8007` / `0x800C` / `0x8014` / `0x8016` / `0x000A`), allowing any commercial EasyMesh router, `zmeshd`, or `prplMesh` controller to discover and onboard the node out of the box.
2. **Automatic Upgrade to `ZMesh-Ext v1` with `zmeshd`**: Embeds **`ZMesh-Ext v1` (IEEE LAA `OUI 02:5A:4D`)** vendor TLVs inside standard 1905.1 frames. When paired with `zmeshd`, it automatically upgrades to enhanced mode — surpassing traditional `prplMesh` / EasyMesh limitations with Canonical IR incremental configuration sync, 802.11k exact-SSID neighbor injection (`0x0A`), 802.11r deterministic FT-SAE key distribution (`0x0B`), 802.11v BTM steering, cross-node `0x09 ROAM_FLUSH` ghost-STA and FDB eviction, detached `setsid()` 2PC dead-man rollback, HMAC-SHA256 replay protection, and UDP `19051` (`"ZM19"`) L3 traversal.

---

## Why `zmesh-agent` Replaces `zmesh-prplmesh`

The legacy [`zmesh-prplmesh`](https://github.com/fxfall/zmesh-prplmesh) feed (built on upstream `prplMesh 6.2.0`) imposes heavy toolchain and runtime overhead on standard OpenWrt targets: large C++14/OpenSSL binaries, mandatory replacement of `wpad-basic-*` with a full `wpad` variant, `mac80211`-only support, and no cross-node 802.11k/v/r FT-SAE coordination or 2PC rollback protection. **`zmesh-agent` re-architects the satellite agent in pure C11 to supersede `zmesh-prplmesh` while unlocking broader capabilities:**

| Dimension | `zmesh-prplmesh` (Legacy Baseline) | `zmesh-agent` (Recommended Replacement, v1.2.0) |
| :--- | :--- | :--- |
| **Binary Footprint & Dependencies** | C++14 + OpenSSL + `libnl` + multi-daemon stack (~**20 MB+**); requires `python3/host` and `python-yaml/host` at build time | Single pure POSIX C11 static binary (~**130 KiB** stripped, ~**73 KiB** gzipped); **zero external shared libraries**, zero `dlopen`, zero `system()`/`popen()` |
| **`wpad` Variant Compatibility** | Requires removing default `wpad-basic-*` and installing full `wpad-openssl` / `wpad-mbedtls` / `wpad-wolfssl` | **Works out of the box with both stock `wpad-basic-*` and full `wpad-*`** — no wireless daemon swap required when managed by `zmeshd` |
| **Protocol Stack & Extensions** | Standard EasyMesh R2 + WSC M1–M2 only | **EasyMesh R2 + WSC M1–M2 (prunable via `-DZMESH_NO_WSC`) + unified `ZMesh-Ext` (`OUI 02:5A:4D`, SubType `0x01..0x1F` / Capability `bits 0..25`, `zmesh_wire_defs.h` single source of truth) + UDP `19051` (`"ZM19"`) traversal** |
| **802.11k/v/r Roaming Coordination** | Basic WSC SSID/passphrase provisioning only; no cross-node FT-SAE key sync or post-roam stale-state cleanup | Native **802.11k `0x0A` exact-SSID neighbor injection**, **802.11r `0x0B` deterministic `HMAC-SHA256` FT-SAE `r0kh`/`r1kh` sync & fallback cleanup**, **802.11v BTM steering**, and **`0x09 ROAM_FLUSH` FDB + ghost-STA eviction** |
| **Config Safety & Lockout Protection** | Direct config write and reload; bad parameters or power loss can sever wireless access | **Detached `setsid()` 2PC dead-man automatic rollback** + `/etc/zte-mesh-net-pending` power-loss recovery sentinel + zero-side-effect `--dry-run-intent` |
| **Configuration Scope** | Basic primary SSID sync | Full Canonical IR delta sync: primary SSID, band-steering/unified SSID, Guest/IoT multi-SSID, MAC ACL, per-node radio channel/Tx-power/disable overrides |
| **Hardware & Firmware Coverage** | Standard OpenWrt `mac80211` only | **Standard OpenWrt (`mac80211`/`mt76`/`ath11k`/`brcm`) + full QWRT multi-SoC (Qualcomm QSDK 12.x / MediaTek `mtwifi`/`mt_dbdc` / Airoha `AN7581`) + optional FTTR sub-ONT adoption** |
| **Coexistence with Local `zmeshd`** | Manual role toggling via `prplmesh-ctl` | **Automatic bidirectional mutual-exclusion yield** when local `zmeshd` runs in `controller` mode, enabling conflict-free local Wi-Fi self-management |

---

## Architecture & Backend Compatibility Matrix (`v1.2.0`)

| Module / Backend | Supported Firmware & SoC Platforms | Core Mechanisms & Hardening Guards | Status |
| :--- | :--- | :--- | :--- |
| **Core + Net (`zmesh_agent_*`)** | Linux `AF_PACKET` (`0x893A` + 4-insn Classic BPF) + UDP `19051` (`"ZM19"`) | Automatic real bridge `AL-MAC` binding, 5 s dual-band WSC `0x0008` re-entrancy guard, `ops->detect_backhaul` real-time uplink truth telemetry, automatic 2PC commit on commercial controller liveness, atomic `/tmp/zmesh-agent/status.json`, automatic yield to local `zmeshd` controller | ✅ Complete |
| **`openwrt` Native Backend (aliases: `generic` / `mac80211` / `zwrt`)** | **Any standard OpenWrt / ImmortalWrt router** (OpenWrt 23.05 / 24.10 / 25.12 with `mac80211` / `mt76` / `ath11k` / `brcm`, **zero proprietary NPU coupling**) | Idempotent UCI wireless sync, 802.11k `rrm_nr_set` exact-SSID neighbor injection, 802.11r deterministic `HMAC-SHA256` FT-SAE `r0kh`/`r1kh` provisioning and non-11r cleanup, 16-byte `/sys/class/net/<br>/brforward` backhaul truth detection, post-roam standard `bridge fdb del` + `hostapd` ghost-STA eviction, `setsid()` 2PC dead-man rollback (optional FTTR adoption only when `fttr0` exists) | ✅ Complete |
| **`qwrt` Unified Compatibility Layer (aliases: `qwrt-qcom` / `qwrt-mtk`)** | **QWRT R25/R26 Multi-SoC Platforms**:<br>1. **Qualcomm QSDK 12.x** (`IPQ60xx`, `IPQ807x`, `IPQ50xx`, `IPQ53xx`, `IPQ95xx`)<br>2. **MediaTek `mtwifi` / `mt_dbdc`** (`MT7981`, `MT7986`, `MT7988`)<br>3. **Airoha + MTK Hybrid** (`AN7581` + PCIe `MT7916`/`MT7992`) | 16-byte `brforward` FDB + 4-platform wired backhaul truth detection, PPE-safe wired/wireless loop prevention (`path_cost=1000` + STP-free automatic `ApCli` silencing on `mt7916_ap`/`an7581`), all-radio `samessid_disable=1`, 3-path global `wpa_supplicant` discovery, zero-`fork` `AF_UNIX` direct `hostapd` control, surgical freeze of competing 15-char daemons, zero-drop MTK `SSID=` tail-commit hot apply + dual-stack `setsid()` 2PC rollback, QCOM `ecm_db/defunct_all` + MTK `hnat_clear=1` synchronized flush | ✅ Complete |
| **`miwifi` Native Backend** | **Xiaomi / Redmi MiWiFi** (`CR880x`, `AX3000T`, `AX6000`, `BE6500`, etc.) | SSH/watchdog adoption (`--psk-file`, `--eth-wan-adopt`, `--open-pair`), `lanap_mode.sh` WAN-bridge adoption & standalone restore with 2PC dead-man rollback, competing MiWiFi service quiescing while bound | ✅ Complete |

For full firmware reverse-engineering evidence and verification ledgers, see:
- [`docs/QWRT-QCOM-DEDUCTION-AND-PLAN.md`](docs/QWRT-QCOM-DEDUCTION-AND-PLAN.md)
- [`docs/QWRT-QMESH-UNIFIED-DEDUCTION.md`](docs/QWRT-QMESH-UNIFIED-DEDUCTION.md)

---

## Build & Static Cross-Compilation

### 1. Standard OpenWrt Package Integration

Place `zmesh-agent` inside your OpenWrt `package/` tree and select `Network -> Wireless -> zmesh-agent` in `make menuconfig`:
- `CONFIG_ZMESH_AGENT_MOD_ZWRT=y` (enabled by default): builds the standard OpenWrt (`openwrt`/`generic`/`mac80211`/`zwrt`) native backend;
- `CONFIG_ZMESH_AGENT_MOD_QWRT` (optional): builds the unified QWRT Qualcomm/MediaTek/Airoha hardware compatibility layer;
- `CONFIG_ZMESH_AGENT_NO_WSC` (optional): strips WSC M1–M2 DH-1536/AES-CBC for ultra-small flash targets using `ZMesh-Ext v1` only.

> By default, the init script selects `backend="openwrt"`. If `zmesh` is installed on the same router and configured in `controller` mode (`role='controller'`), `zmesh-agent` yields automatically so it never contends with local Wi-Fi control. It also yields automatically if `prplmesh.config.enabled='1'`.

### 2. Standalone Host Build, ASan/UBSan Test Matrix & AArch64 Static Cross-Build

```sh
# 1. Host build + full 8-suite ASan/UBSan test matrix
#    (0-backend baseline, WSC-stripped, QCOM tri-band, QMesh/MTK DBDC/4-SoC, L2/UDP E2E, Standard OpenWrt, FT-SAE 0x0B)
make -C zmesh-agent -f Makefile.standalone clean all

# 2. Build with Standard OpenWrt backend only (excluding QWRT)
make -C zmesh-agent -f Makefile.standalone ZMESH_MOD_ZWRT=1 ZMESH_MOD_QWRT=0 bin

# 3. Build pure 0-preset-backend base
make -C zmesh-agent -f Makefile.standalone ZMESH_MOD_ZWRT=0 ZMESH_MOD_QWRT=0 bin

# 4. Cross-compile zero-dependency static AArch64 binary (pass CROSS_PREFIX and optional STAGING_DIR)
make -C zmesh-agent -f Makefile.standalone \
  CROSS_PREFIX=/path/to/toolchain/bin/aarch64-openwrt-linux-musl- \
  STAGING_DIR=/path/to/staging_dir \
  cross-aarch64
```

Reference AArch64 static binary metrics (`qwrt` `v1.2.0`, `aarch64-openwrt-linux-musl-gcc 14.3.0 -Os -static`):
- Stripped ELF size: **`132,624 B` (`129.52 KiB <= 160 KiB`)**, Gzipped **`74,852 B` (`73.10 KiB`)**
- Maximum stack frame (`.su` including callee-saved registers): **`1,184 B` (`<= 1,536 B`)**
- Dynamic libraries / `dlopen` / `system()` / `popen()` / soft-float symbols: **all `0`**, ELF segment alignment **`0x10000` (64 KB, compatible with 4K/16K/64K kernels)**

---

## Live SSH Debugging Guide (Zero-Brick / Zero Flash Pollution)

### Step 1: Deploy & Verify Backends

```sh
# On a standard OpenWrt node (/usr/sbin/zmesh-agent if installed via ipk) or staged in /tmp
scp /tmp/zmesh-agent-build/aarch64/zmesh-agent root@<ROUTER_IP>:/tmp/zmesh-agent
ssh root@<ROUTER_IP> "chmod +x /tmp/zmesh-agent && /tmp/zmesh-agent --version && /tmp/zmesh-agent --list-backends"
```

### Step 2: Read-Only Probe of Multi-Radio Topology, Backhaul Truth & Associated STAs

```sh
# Standard OpenWrt node probe (replace --backend openwrt with --backend qwrt on QWRT proprietary-driver nodes)
/tmp/zmesh-agent --backend openwrt --probe

# Dump associated STA link rates and calibrated RSSI/RCPI across all VAPs
/tmp/zmesh-agent --backend openwrt --dump-stas

# Single-step verification of 16B brforward FDB backhaul truth and wired/wireless loop reconciliation
/tmp/zmesh-agent --backend openwrt --reconcile-backhaul <CONTROLLER_BR_MAC>
```

### Step 3: Dry-Run Simulation & Single-Step Apply with 2PC Dead-Man Rollback

```sh
# 1. Pure dry-run (modifies zero files, executes zero commands)
/tmp/zmesh-agent --backend openwrt --dry-run-intent --ssid "ZMesh-Test" --psk "TestMesh#2026" --akm psk2-sae --ch2g 6 --ch5g 149

# 2. Live apply (arms a detached 60 s setsid() 2PC auto-rollback watchdog; QWRT defaults to zero flash writes)
/tmp/zmesh-agent --backend openwrt --apply-intent --ssid "ZMesh-Test" --psk "TestMesh#2026" --akm psk2-sae --deadman-sec 60 -v

# 3A. Confirm 2PC transaction after verifying connectivity (disarms the 60 s watchdog)
/tmp/zmesh-agent --confirm

# 3B. Or trigger instant rollback to the pre-apply snapshot at any time
/tmp/zmesh-agent --rollback
```

### Step 4: Verify 802.11v BTM Steering, FDB Eviction & Wireless Backhaul Attachment

```sh
# Send an 802.11v BTM steering request (OpenWrt: phy0-ap0; QCOM: ath0; MTK: ra0/rax0)
/tmp/zmesh-agent --backend openwrt --test-btm <STA_MAC> <TARGET_BSSID> <TARGET_CH> phy0-ap0

# Flush standard Linux bridge FDB and stale local wireless association for a roamed STA (QWRT also flushes ECM/HNAT)
/tmp/zmesh-agent --backend openwrt --flush-sta <STA_MAC> phy0-ap0

# QWRT wireless backhaul bring-up (QCOM auto samessid_disable=1 + 4addr WDS; MTK auto MWDS ApCli + path_cost=1000)
/tmp/zmesh-agent --backend qwrt --setup-bsta wifi1 ath_bsta0 "ZMesh-Test" "TestMesh#2026" psk2-sae
```

### Step 5: Run Daemon & Pair with Controller

```sh
# Foreground run on a standard OpenWrt satellite node
/tmp/zmesh-agent --bridge br-lan --backend openwrt -v

# Foreground run on a QWRT heterogeneous satellite node (aliases: qwrt-qcom / qwrt-mtk)
/tmp/zmesh-agent --bridge br-lan --backend qwrt -v

# Cross-L3 or isolated-bridge debugging with explicit Controller IP and ZMesh-Ext pairing secret
/tmp/zmesh-agent --bridge br-lan --backend openwrt --controller-ip <CTRL_IP> --pair-psk "<SECRET>" -v

# Inspect live daemon state, backhaul link_tier, and multi-radio telemetry JSON
cat /tmp/zmesh-agent/status.json
```

> **Note**: All QWRT compatibility-layer operations remain strictly in `/tmp` and `/var/run` by default, guaranteeing 100% stock recovery across reboots. Pass `--persist-uci` only after live verification confirms full stability.

---

## ZMesh Open-Source Ecosystem

| Repository | Role & Responsibilities | Status |
| :--- | :--- | :--- |
| **[fxfall/zmesh](https://github.com/fxfall/zmesh)** | **Controller + Seamless Roaming Engine + OpenWrt LuCI**: `zmeshd` (with local Wi-Fi self-management & L0/L1/L2 roaming engine), `zmeshd-ir` (7 prunable modules), `zmesh-ctl`, and `luci-app-zmesh`. | Feature Complete / v1.2.0 |
| **[fxfall/zmesh-agent](https://github.com/fxfall/zmesh-agent)** (this repo) | **Next-Gen Lightweight Micro-Agent (replaces `zmesh-prplmesh`)**: zero-dep static C11 supporting standard OpenWrt (`mac80211`) and unified `qwrt` (QCOM/MTK/AN7581) with EasyMesh R2 + `ZMesh-Ext v1`. | Ready / v1.2.0 |
| **[fxfall/zmesh-prplmesh](https://github.com/fxfall/zmesh-prplmesh)** | **Legacy prplMesh 6.2.0 Compatibility Feed**: retained for strict upstream `prplMesh` compatibility; new deployments should prefer `zmesh-agent`. | Compatibility Only |

---

## License

This project is licensed under [GPL-2.0-only](LICENSE).
