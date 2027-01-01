<!-- SPDX-License-Identifier: BSD-2-Clause-Patent -->
<!-- Copyright (C) 2026 The YouNiXNU Project -->

<p align="center">
  <a href="README.md">English</a> | 简体中文
</p>

# YouNiXNU Manifest

YouNiXNU 的 Repo 清单、共享 OS 配置与发布策略。

## 内容

| 路径 | 内容 |
| --- | --- |
| `default.xml` | 公共平台仓库（`build`、`kernel/common`、`external/unixnu`） |
| `profiles/os/` | 共享 OS 配置与系统级补丁清单 |
| `release-policy.toml` | 发布目标策略 |

## 同步

```sh
repo init -u https://github.com/YouNiXNU/manifest -b main -m default.xml
repo sync
```

## 接入设备

直接克隆设备与 SoC 仓库：

```sh
git clone "${DEVICE_REPO_URL:?}" device/<vendor>/<codename>
git clone "${SOC_REPO_URL:?}" hardware/<vendor>/<soc>
```

示例（`sheng`，macOS 内核构建）：

```sh
mkdir -p .repo/local_manifests
curl -fsSL https://raw.githubusercontent.com/YouNiXNU/device_xiaomi_sheng/main/local_manifests/sheng-kernel.xml \
  -o .repo/local_manifests/sheng-kernel.xml
repo sync
```

仅做 `sheng` 配置、DTB 与 ADT 检查时，将 `sheng-kernel.xml` 替换为 `sheng.xml`。

示例（`pong`，Nothing Phone (2) / SM8475）：

```sh
mkdir -p .repo/local_manifests
curl -fsSL https://raw.githubusercontent.com/YouNiXNU/device_nothing_pong/main/local_manifests/pong-kernel.xml \
  -o .repo/local_manifests/pong-kernel.xml
repo sync
```

仅做 `pong` 配置、DTB 与 ADT 检查时，将 `pong-kernel.xml` 替换为 `pong.xml`。

示例（`kebab`，OnePlus 8T / SM8250）：

```sh
mkdir -p .repo/local_manifests
curl -fsSL https://raw.githubusercontent.com/chizuki67889/device_oneplus_kebab/main/local_manifests/kebab-kernel.xml \
  -o .repo/local_manifests/kebab-kernel.xml
repo sync
```

仅做 `kebab` 配置、DTB 与 ADT 检查时，将 `kebab-kernel.xml` 替换为 `kebab.xml`。

> **Native UCK 提示：** kebab 目标正在切到 `kernel/common` 的 `uck-10063` base。在该 branch 与 device 仓库被 YouNiXNU 收錄前，请使用 `chizuki67889/manifest` 的 `kebab-uck` branch；上面的官方 main 命令会解析到 `kernel_common` `uck-12377`。

## 已接入设备

| 设备 | Product | SoC 仓库 | 机型仓库 |
| --- | --- | --- | --- |
| Xiaomi Pad 6S Pro (`sheng`) | `uni_sheng` | `UniXNU/UniXNU-sm8550-common` | [`YouNiXNU/device_xiaomi_sheng`](https://github.com/YouNiXNU/device_xiaomi_sheng) |
| Nothing Phone (2) (`pong`) | `uni_pong` | [`YouNiXNU/sm8475_common`](https://github.com/YouNiXNU/sm8475_common) | [`YouNiXNU/device_nothing_pong`](https://github.com/YouNiXNU/device_nothing_pong) |
| OnePlus 8T (`kebab`) | `uni_kebab` | [`chizuki67889/sm8250_common`](https://github.com/chizuki67889/sm8250_common) | [`chizuki67889/device_oneplus_kebab`](https://github.com/chizuki67889/device_oneplus_kebab) |

> **待转入 YouNiXNU org：** OnePlus 8T（`kebab`）的 device 与 SoC 仓库目前暂由 [`chizuki67889`](https://github.com/chizuki67889) 托管，待转入 YouNiXNU 组织后会更新链接。

## 许可证

BSD-2-Clause-Patent，详见 [LICENSE](LICENSE)。
