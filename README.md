<!-- SPDX-License-Identifier: BSD-2-Clause-Patent -->
<!-- Copyright (C) 2026 The YouNiXNU Project -->

<p align="center">
  English | <a href="README.zh-CN.md">简体中文</a>
</p>

# YouNiXNU Manifest

Repo manifest, shared OS profiles, and release policy for YouNiXNU.

## Contents

| Path | Contents |
| --- | --- |
| `default.xml` | Common platform repositories (`build`, `kernel/common`, `external/unixnu`) |
| `profiles/os/` | Shared OS profiles and OS-scope patch lists |
| `release-policy.toml` | Release target policy |

## Sync

```sh
repo init -u https://github.com/YouNiXNU/manifest -b main -m default.xml
repo sync
```

## Adding a Device

Clone your device and SoC repositories directly:

```sh
git clone "${DEVICE_REPO_URL:?}" device/<vendor>/<codename>
git clone "${SOC_REPO_URL:?}" hardware/<vendor>/<soc>
```

Example (`sheng`, macOS kernel build):

```sh
mkdir -p .repo/local_manifests
curl -fsSL https://raw.githubusercontent.com/YouNiXNU/device_xiaomi_sheng/main/local_manifests/sheng-kernel.xml \
  -o .repo/local_manifests/sheng-kernel.xml
repo sync
```

For lightweight config, DTB, and ADT checks on `sheng`, use `sheng.xml` instead of `sheng-kernel.xml`.

Example (`pong`, Nothing Phone (2) / SM8475):

```sh
mkdir -p .repo/local_manifests
curl -fsSL https://raw.githubusercontent.com/YouNiXNU/device_nothing_pong/main/local_manifests/pong-kernel.xml \
  -o .repo/local_manifests/pong-kernel.xml
repo sync
```

For lightweight config, DTB, and ADT checks on `pong`, use `pong.xml` instead of `pong-kernel.xml`.

Example (`kebab`, OnePlus 8T / SM8250):

```sh
mkdir -p .repo/local_manifests
curl -fsSL https://raw.githubusercontent.com/chizuki67889/device_oneplus_kebab/main/local_manifests/kebab-kernel.xml \
  -o .repo/local_manifests/kebab-kernel.xml
repo sync
```

For lightweight config, DTB, and ADT checks on `kebab`, use `kebab.xml` instead of `kebab-kernel.xml`.

> **Native UCK note:** the kebab target is being moved to `kernel/common` with an `uck-10063` base. Until that branch and the device repositories are adopted by YouNiXNU, use the `chizuki67889/manifest` `kebab-uck` branch; the official-main commands above resolve `kernel_common` `uck-12377`.

## Supported Devices

| Device | Product | SoC Repo | Device Repo |
| --- | --- | --- | --- |
| Xiaomi Pad 6S Pro (`sheng`) | `uni_sheng` | `UniXNU/UniXNU-sm8550-common` | [`YouNiXNU/device_xiaomi_sheng`](https://github.com/YouNiXNU/device_xiaomi_sheng) |
| Nothing Phone (2) (`pong`) | `uni_pong` | [`YouNiXNU/sm8475_common`](https://github.com/YouNiXNU/sm8475_common) | [`YouNiXNU/device_nothing_pong`](https://github.com/YouNiXNU/device_nothing_pong) |
| OnePlus 8T (`kebab`) | `uni_kebab` | [`chizuki67889/sm8250_common`](https://github.com/chizuki67889/sm8250_common) | [`chizuki67889/device_oneplus_kebab`](https://github.com/chizuki67889/device_oneplus_kebab) |

## License

BSD-2-Clause-Patent. See [LICENSE](LICENSE).
