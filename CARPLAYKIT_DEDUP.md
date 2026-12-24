# CarPlayKit 去重与精简索引（Deduplication Index）

为了便于后续 AI 检索、减少上下文噪音并提升二次开发效率，本仓库在保留完整 Git 历史的前提下，对工作树执行了 **零唯一数据丢失** 的精简去重（清理前快照标签：`pre-cleanup-3700ad7`）。

## 精简统计

| 指标 | 清理前（`pre-cleanup-3700ad7`） | 清理后 | 变化 |
| :--- | ---: | ---: | ---: |
| 跟踪文件数 | 20,871 | 11,729 | **-9,142**（-43.8%） |
| 工作区总大小 | 624.33 MB | 408.20 MB | **-216.14 MB**（-34.6%） |
| 唯一非空源/数据/证据 SHA256 丢失 | — | **0** | 100% 保留 |

> 任意被精简路径仍完整保存在 Git 历史中，可随时通过以下方式恢复：
> ```bash
> git checkout pre-cleanup-3700ad7 -- <原路径>
> ```

---

## 一、已合并/去重的重复项（均保留唯一权威副本）

| 已移除路径 | 保留的唯一权威路径 | 说明 |
| :--- | :--- | :--- |
| `flash_dumps/c2air_v821_2026.05.14/{flash_dump_c2air_2026.05.14_FEL,xt25f128f_dump1,xt25f128f_dump2}.bin` | `flash_dumps/c2air_v821_2026.05.14/flash_dump_c2air_2026.05.14.bin` | 4 份 16 MB 字节完全相同（`sha256: e9e8424ce1ed...`），省 **48.00 MB** |
| `flash_dumps/c2air_v821_2026.05.14/xt25f128f_dump{1,2}.eeprom.bin` | `flash_dumps/c2air_v821_2026.05.14/security_regs_c2air_2026.05.14.bin` | 3 份 3 KB 字节完全相同（`sha256: c85d3a7fb0e7...`），省 **6 KB** |
| `custom/firmware/2025.10.15.1127/NCM/scripts_changed/*.sh`（39 个） | `custom/scripts/live_snapshot_2026-06-29/`（已放 `README.md` 指针） | 39/39 字节完全相同（后者还多出 11 个脚本/文件） |
| `carlinkit/autokit/original/unpacked/jadx_deobf/`（1,215 个） | `carlinkit/autokit/original/unpacked/sources/` | 100% SHA 集合相同（多一层 `sources/` 目录） |
| `carlinkit/autokit/original/unpacked/jadx_raw/`（1,215 个） | `carlinkit/autokit/original/unpacked/sources_raw/` | 100% SHA 集合相同 |
| `carlinkit/autokit/original/unpacked/resources/`（908 个） | `carlinkit/autokit/original/unpacked/repackageable/res/` | 908/908 完全相同 |
| `carlinkit/autokit/original/unpacked/native/`（19 个） | `carlinkit/autokit/original/unpacked/repackageable/lib/` | 19/19 完全相同 |
| `carlinkit/autokit/reconstruction/rework/native_libs/`（38 个） | `unpacked/assets/` + `repackageable/lib/` | 38/38 完全子集 |
| `carlinkit/autokit/reconstruction/rework/apktool_out/`（1,020 个） | `carlinkit/autokit/original/unpacked/repackageable/` | 1,019/1,020 完全相同（`apktool.yml` 保留在 `autokit_repack/apktool.yml`） |
| `carlinkit/autokit/original/decompiled/autokit_decrypted.dex`、`repackageable/classes.dex`、`rework/dumped_real_classes.dex` | `carlinkit/autokit/original/unpacked/classes_decrypted.dex` | 4 份 3.39 MB 完全相同，省 **10.16 MB** |
| `carlinkit/autokit/original/decompiled/TRANSLATION_DICTIONARY.md` | `carlinkit/autokit/original/unpacked/TRANSLATION_DICTIONARY.md` | 完全相同 |
| `carlinkit/autokit/reconstruction/rework/base.apk` | `carlinkit/autokit/original/AutoKit_2025.03.19.1126.apk` | 完全相同，省 **9.58 MB** |
| `carlinkit/autokit/reconstruction/rework/dumped_stub_classes.dex` | `carlinkit/autokit/reconstruction/rework/classes.dex` | 完全相同，省 **1.15 MB** |
| `carlinkit/autokit/reconstruction/rework/dump/{full_elf_info,native_lib_analysis}.txt` | — | 0 字节空文件 |
| `carlinkit/autokit/reconstruction/rework/autokit_repack/{res,assets,original,unknown,smali_classes2}/` + 2,811 个重复 `.smali` + `build/`（794 个编译缓存） | 见下方 **Overlay 说明** | 移除重复与可重新生成的 apktool 编译缓存 |

### `carlinkit/autokit/reconstruction/rework/autokit_repack/` 补丁叠加层说明

去重后，`autokit_repack/` 从 4,694 个文件精简为 **仅 20 个真正的修改/新增文件**（直接对应相对于 `unpacked/repackageable/` + `rework/smali_real/` 的全部补丁）：
- `AndroidManifest.xml`（已修改）
- `apktool.yml`
- `smali/` 下 18 个已改动/新增类（含 `BoxInterface/f.smali`、`JniTools.smali`、`StubApp.smali`、`AudioProcess.smali`、`MainActivity.smali` 等）

如需重新打包：从 `repackageable/`（资源/lib）+ `unpacked/assets/` + `rework/smali_real/` + `rework/smali_extra/` 复制底包，再用 `autokit_repack/` 覆盖这 20 个文件即可执行 `apktool b`。

---

## 二、可一键无损重建的 3 个整片 16 MB NOR 镜像（省 48.00 MB）

经逐字节 SHA256 校验，以下 3 个整片镜像**完全等于**同目录 `mtd0 + mtd1 + mtd2` 直接拼接：

```bash
# 1. nor_backup/full_nor.bin (sha256: f591e3d44ae93921...)
zcat nor_backup/mtd0.bin.gz nor_backup/mtd1.bin.gz nor_backup/mtd2.bin.gz > nor_backup/full_nor.bin

# 2. flash_dumps/CCPA_stripped/CPC200-CCPA_full_nor_16MB.bin (sha256: edd024536c6f71d8...)
cat flash_dumps/CCPA_stripped/mtd0.bin flash_dumps/CCPA_stripped/mtd1.bin flash_dumps/CCPA_stripped/mtd2.bin > flash_dumps/CCPA_stripped/CPC200-CCPA_full_nor_16MB.bin

# 3. flash_dumps/2026.06.07.ncm/on-device_dd/full_spi_16mb.bin (sha256: 44433c3aed13b027...)
cat flash_dumps/2026.06.07.ncm/on-device_dd/mtd0.bin flash_dumps/2026.06.07.ncm/on-device_dd/mtd1.bin flash_dumps/2026.06.07.ncm/on-device_dd/mtd2.bin > flash_dumps/2026.06.07.ncm/on-device_dd/full_spi_16mb.bin
```

---

## 三、有意保留（未误删）的项

1. `flash_dumps/c2air_v821_2026.05.14/runtime_evidence/.!59077!device_control_sysfs.txt`：虽文件名像临时残留，但经逐行比对含有正式文件中没有的 **42 行独有信息**（如 `blue_gpio`、`ly_sdcard_mode`、`chipid` 等）。
2. `web_interface/website_backup.tar.gz` 与 `web_interface/new_website.tar.gz`：被 `web_interface/cpc200_website.sh` 直接引用。
3. `custom/binaries/` 与 `ocbm/binaries/`：合计 1.37 MB，`ocbm/` 为带独立 `SHA256SUMS` 与 `README.md` 的自包含模块。
4. `documentation/_evidence/` 中的 3 份 476 KB 内存转储：均被 `documentation/_evidence/README.md` 作为取证比对记录引用。
5. `custom/scripts/etc_mdev_udisk_hotplug.sh`（825 B）：历史参考脚本，从原 fork 保留。

---

## 四、后续跟进上游更新提示

本仓库未改写 Git 历史。当需要跟随 `lvalen91/CPC200-CCPA_resources` 更新时，直接拉取 `upstream` 合并，并注意保留唯一副本与上述重建规则即可。
