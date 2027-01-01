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

## Supported Devices

| Device | Product | SoC Repo | Device Repo |
| --- | --- | --- | --- |
| Xiaomi Pad 6S Pro (`sheng`) | `uni_sheng` | `UniXNU/UniXNU-sm8550-common` | [`YouNiXNU/device_xiaomi_sheng`](https://github.com/YouNiXNU/device_xiaomi_sheng) |

## License

BSD-2-Clause-Patent. See [LICENSE](LICENSE).
