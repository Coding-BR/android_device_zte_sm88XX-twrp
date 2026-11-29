# TWRP 4.0.0 · ZTE SM88XX

**红魔 11 Pro+（NX809J） / 努比亚 Z80 Ultra 的 TWRP Recovery 设备树**

简体中文 | [English](README.en.md)

本仓库是 ZTE SM88XX（高通 SM8850、`canoe` 平台）的 TWRP 设备树，用于从源码编译 TWRP 4.0.0 的 `recovery` 分区镜像。
TWRP 源码取自 [TWRP-Test/platform_manifest_twrp_aosp](https://github.com/TWRP-Test/platform_manifest_twrp_aosp)。

## 设备信息

| 项目 | 参数 |
| --- | --- |
| 平台 | Qualcomm SM8850（`canoe`，Adreno 840） |
| 架构 | arm64 / armv8-a，CPU variant `oryon` |
| 机型 | 红魔 11 Pro+（NX809J）；努比亚 Z80 Ultra 硬件相近 |
| 屏幕 | 1216 × 2688，`portrait_hdpi`，120Hz |
| Recovery | TWRP 4.0.0，设备版本号 `KSN` |
| 分区布局 | super 分区 18907922432 字节，动态分区文件系统 erofs |
| 加密 | FBE + metadata 解密（fscrypt policy v2） |
| 内核 | Recovery 镜像**不包含内核**（`BOARD_EXCLUDE_KERNEL_FROM_RECOVERY_IMAGE := true`） |

## 测试状态

- **红魔 11 Pro+（NX809J）**：实机测试通过
- **努比亚 Z80 Ultra**：未测试。两者硬件相近，可以尝试，但风险自负

## 已验证的功能

1. 触控
2. Fastboot（fastbootd）
3. 电量显示
4. data 分区解密
5. TWRP 原生备份与还原
6. 文件管理器
7. 一键 Root
8. 分区备份
9. 分区还原
10. 一键进入 9008（EDL）模式
11. 一键关闭 Magisk 模组（模组装坏了可以用它救回来）
12. OTA 更新 —— 未测试，手上没有可用的 OTA 包

## 内置功能脚本

自定义功能都放在 `recovery/root/system/bin/nf/`，进 TWRP 后在终端执行即可：

| 脚本 | 用途 |
| --- | --- |
| `nf_menu.sh` | 文本菜单入口，逐项选择下面的功能 |
| `nf_backup.sh` | 按分区 `dd` 备份成 `.img`，写完自动做 MD5 回读校验；默认输出到 `/sdcard/TWRP/BF<时间戳>/` |
| `nf_restore.sh` | 把备份的 `.img` 写回对应分区 |
| `nf_magisk_install.sh` | 用 Magisk v31.1 修补**当前槽**的 `init_boot` 并写回 |
| `nf_magisk_off.sh` | 关闭全部 Magisk 模组 |
| `nf_edl.sh` | 一键切到 9008（EDL）下载模式 |
| `nf_ota.sh` | 从 OTA 包中按分区提取并刷入（依赖 `payload-dumper-go`） |
| `nf_selftest.sh` | 一次性自检备份／还原／Magisk 补丁链路 |

## 使用须知

- **Root 不内置安装包。** `nf_magisk_install.sh` 只负责把 Magisk v31.1 打进 `init_boot`，安装包本身不进 ramdisk（避免体积膨胀）。请先把 `Magisk-v31.1.apk` 放到 `/sdcard/Magisk-v31.1.apk`，脚本会把它复制到内置存储根目录，重启进系统后手动安装即可。
- **备份是整分区 `dd` 镜像。** 默认落在 `/sdcard/TWRP/`，属于 userdata 所在分区，**格式化 data 会一并清掉**，重要备份请及时拷到电脑。基带、校准类分区（`persist`、`modemst1`、`modemst2`、`fsg` 等）不在默认清单里，需要时自己指定。
- **OTA 脚本只处理物理分区。** `nf_ota.sh` 按 `/dev/block/by-name` 写裸分区，super 里的逻辑分区（system、product、vendor 等）会被跳过，因此它不能整包刷入完整 OTA，只适合单独补 `boot`、`init_boot`、`vendor_boot`、`dtbo` 这类分区。
- **镜像不带内核。** 刷入 `recovery` 分区后，启动仍依赖原厂 `boot`／`vendor_boot`，请不要同时改动它们，否则会起不来。

## 编译

### 方式一：GitHub Actions（推荐）

仓库已配置工作流 `TWRP 16 Builder`，在 Actions 页面点 **Run workflow** 即可，默认参数已经适配本设备：

| 参数 | 默认值 |
| --- | --- |
| `TWRP_MANIFEST_URL` | `https://github.com/TWRP-Test/platform_manifest_twrp_aosp` |
| `TWRP_MANIFEST_BRANCH` | `twrp-16.0` |
| `DEVICE_PATH` | `zte/sm88XX` |
| `DEVICE_NAME` | `sm88XX` |
| `LUNCH_TARGET` | `sm88XX-aosp_current-eng` |
| `BUILD_PARTITION` | `recovery` |

产物：`recovery.img`（工作流会作为 artifact 上传）。

### 方式二：本地编译

推荐 Ubuntu 22.04，至少 16 GB 内存、200 GB 磁盘，并装好 `git`、`repo` 与常规编译依赖。

```bash
repo init -u https://github.com/TWRP-Test/platform_manifest_twrp_aosp -b twrp-16.0
repo sync -c -j8

git clone https://github.com/yztyq/android_device_zte_sm88XX-twrp.git device/zte/sm88XX

source build/envsetup.sh
lunch twrp_sm88XX-aosp_current-eng
mka recoveryimage
```

输出路径：`out/target/product/sm88XX/recovery.img`

## 刷入

> ⚠️ 前提是 bootloader 已解锁。刷错分区可能导致无法开机，请先确认自己手里有可回退的原厂镜像。

本设备 TWRP 装在 **`recovery` 分区（B 槽）**，对应的脚本是 `flash_test_twrp_touch_recovery_b.bat`：

```bash
fastboot flash recovery_b recovery.img
fastboot reboot recovery
```

需要回到原厂状态时，用 `restore_nx809j_slot_b_stock.bat`，它只写 B 槽的这 7 个分区，不动 userdata、metadata、persist、super、modem 和 EFS：

```
boot_b  vendor_boot_b  init_boot_b  recovery_b  dtbo_b  vbmeta_b  vbmeta_system_b
```

回退前请把 ZTEToolBox 备份出来的 `images` 目录准备好，并确认当前活动槽是 B（脚本会先执行 `fastboot --set-active=b`）。

## 目录结构

```
BoardConfig.mk                平台、分区、加密、显示与 TWRP 功能开关
twrp_sm88XX.mk                产品定义（PRODUCT_NAME := twrp_sm88XX）
device.mk / AndroidProducts.mk / Android.bp / Android.mk
libinit/                      平台专属 libinit（libinit_zte_sm88XX）
recovery/root/system/bin/nf/   进阶功能脚本（备份、还原、Magisk、EDL、OTA）
recovery/root/lib/firmware/    触控与马达固件
recovery/root/init.recovery.*  recovery 启动脚本
prebuilt/                     预编译组件
.github/workflows/build.yml   CI 编译流程
*.bat                         刷入与回退脚本
```

## 反馈

Bug 反馈请到酷安联系 **@倚窗听雨潜**。后续大概率只修 bug，不再加新功能。

## 致谢

- [Team Win Recovery Project](https://twrp.me/)
- [TWRP-Test/platform_manifest_twrp_aosp](https://github.com/TWRP-Test/platform_manifest_twrp_aosp)
- SebaUbuntu's TWRP device tree generator
- OrangeFox Recovery Project
- 高通开源与努比亚／红魔内核、设备相关贡献者

## 许可

```
SPDX-License-Identifier: Apache-2.0
```
