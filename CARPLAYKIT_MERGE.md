# CarPlayKit 融合说明（Merge Notes）

本仓库（`qqlikegi/CarPlayKit`，**Private**）将以下两个仓库的完整文件无损融合在一起，并保留上游完整 Git 提交历史，以便后续继续拉取上游更新并再次融合：

| 来源仓库 | 分支 | 基线提交 | 标签 |
| :--- | :--- | :--- | :--- |
| [lvalen91/CPC200-CCPA_resources](https://github.com/lvalen91/CPC200-CCPA_resources) | `main` | `e7635b81c5e383a496c2caf6145ac0821e7854f9`（120 commits） | `upstream-e7635b8` |
| [qqlikegi/CPC200-CCPA_resourcesF](https://github.com/qqlikegi/CPC200-CCPA_resourcesF) | `main` | `951780eb856b879b60c02a7d2c3112229eba1eac`（87 commits，为上游纯祖先提交） | `fork-base-951780e` |

## 文件统计

- 上游 `e7635b8` 原有文件：**20,857**（含相对 `951780e` 新增的 **270** 个、更新的 **42** 个）
- 从 `951780e` 恢复保留的被删文件：**13**
- 本说明文件（`CARPLAYKIT_MERGE.md`）：**1**
- 融合初始工作区文件总数：**20,871**（后续精简与去重索引见 [`CARPLAYKIT_DEDUP.md`](CARPLAYKIT_DEDUP.md)，快照标签 `pre-cleanup-3700ad7`）

> **隐私提示**：以下 12 个闪存/rootfs 镜像在上游提交 `a3fd57f` 中因内含设备凭据（dropbear 私钥、root 密码哈希、hostapd/wpa_supplicant 配置）被移除，因此本仓库必须保持 **Private** 状态。

## 恢复保留的 13 个文件

| 路径 | 大小（bytes） | Git Blob SHA | 上游删除原因 |
| :--- | ---: | :--- | :--- |
| `custom/scripts/etc_mdev_udisk_hotplug.sh` | 825 | `62f6be22ea09875fb469ff691dc95dbbc4929272` | `ed9b4f4`：由 `etc_mdev_usb_mount.sh` 替代（两者当前共存） |
| `flash_dumps/2025.02.25.1521/A15W_2025.02.25.1521_SSH.bin` | 16,777,216 | `dbbaab0e18fbabbc0de5d2eb419faaecda50234e` | `a3fd57f`：移除含设备凭据的镜像 |
| `flash_dumps/2025.02.25.1521/flash_dump_2025.02.25.1521.bin` | 16,777,216 | `27656acc0544b4ad647de4205a3c18766df16fe1` | `a3fd57f`：移除含设备凭据的镜像 |
| `flash_dumps/2025.02.25.1521/rootfs_2025.02.25.1521.zip` | 10,433,893 | `4e00ad43b95d39b1c2f53487fde608d8499c0e56` | `a3fd57f`：移除含设备凭据的镜像 |
| `flash_dumps/2025.10.15.1127/flash_dump_2025.10.15.1127.bin` | 16,777,216 | `c8c4eea8fc761a345240d3aecb49f532ab33c53d` | `a3fd57f`：移除含设备凭据的镜像 |
| `flash_dumps/2026.06.07.ncm/XGecu_dump/A15W_rt8822cs_xgecu.bin` | 16,777,216 | `f2e2e6d4f9b28ef4ad9ac65ea401955847a7ac48` | `a3fd57f`：移除含设备凭据的镜像 |
| `flash_dumps/2026.06.07.ncm/on-device_dd/full_spi_16mb.bin` | 16,777,216 | `aa25d0c7fb460dde6aec5331e910247aed70710f` | `a3fd57f`：移除含设备凭据的镜像 |
| `flash_dumps/2026.06.07.ncm/on-device_dd/mtd2.bin` | 13,107,200 | `f5708cd5a7c08733e2dc967b86c59916b0cbc455` | `a3fd57f`：移除含设备凭据的镜像 |
| `flash_dumps/CCPA_stripped/CPC200-CCPA_full_nor_16MB.bin` | 16,777,216 | `b5c26b1ec40835f61cd53337651497504ac61b4a` | `a3fd57f`：移除含设备凭据的镜像 |
| `flash_dumps/CCPA_stripped/mtd2.bin` | 13,107,200 | `6a2ef2cb06d6d83063f84bb0a1a40d133992033a` | `a3fd57f`：移除含设备凭据的镜像 |
| `flash_dumps/CCPA_stripped/rootfs.tar.gz` | 5,457,831 | `6cd20228b75d37c08f78e9c05608922b483d3176` | `a3fd57f`：移除含设备凭据的镜像 |
| `nor_backup/full_nor.bin` | 16,777,216 | `c2b6258931244cd4d2945a207da0b5dfde03a21e` | `a3fd57f`：移除含设备凭据的镜像 |
| `nor_backup/mtd2.bin.gz` | 11,766,846 | `11edfd84f2280403b746711627ca54c4faa72490` | `a3fd57f`：移除含设备凭据的镜像 |

## 后续再次融合上游更新

因为本仓库保留了上游完整历史且未修改上游 `README.md` / `SHA256SUMS`，后续只需：

```bash
git remote add upstream https://github.com/lvalen91/CPC200-CCPA_resources.git  # 若未添加
git fetch upstream

# 记录本次合并前所有受跟踪文件列表，防止任何文件被上游删除
git ls-files > /tmp/before_merge.txt

# 合并上游最新更改（若有删除冲突，保留本仓库文件）
git merge upstream/main

# 如上游又删除了某些文件（非重命名或需要全部保留），可对比恢复：
git ls-files > /tmp/after_merge.txt
comm -23 <(sort /tmp/before_merge.txt) <(sort /tmp/after_merge.txt) | xargs -r -I{} git checkout HEAD~1 -- "{}"
```

如上游与原 fork 有各自新增的提交，也可同步 `fork-source`（`qqlikegi/CPC200-CCPA_resourcesF`）并按相同方式合入。
