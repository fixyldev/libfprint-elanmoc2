# Patched libfprint for Surface Laptop Go Devices on Ubuntu Noble Numbat

This patch adds support for the ELAN Match-on-Chip 2 devices:

- `04f3:0c5a` (Surface Laptop Go 1)
- `04f3:0c80` (Surface Laptop Go 2)
- `04f3:0c8a` (Surface Laptop Go 3)

The official unpatched version can be found at [https://salsa.debian.org/ubuntu-dev-team/libfprint](https://salsa.debian.org/ubuntu-dev-team/libfprint).

The upstream patch can be found at [https://github.com/xerootg/libfprint](https://github.com/xerootg/libfprint) and [https://github.com/Stormzady/libfprint](https://github.com/Stormzady/libfprint).

This README contains instructions on how to install and patch the following version of libfprint on Ubuntu Noble Numbat: `1:1.94.7+tod1-0ubuntu5~24.04.9`

Check your installed version with:

```bash
sudo apt policy libfprint-2-2 libfprint-2-tod1
```

## Branches

- `noble` contains the original unpatched version of libfprint for Ubuntu Noble Numbat
- `noble-elanmoc2-patch` contains the patched version of libfprint for Ubuntu Noble Numbat
- `upstream-elanmoc2-patch` contains a patched non-Ubuntu version of libfprint

## Installation

### 1. Clone the repository

```sh
mkdir build-patch && cd build-patch \
  && git clone https://github.com/fixyldev/libfprint-elanmoc2.git -b noble-elanmoc2-patch \
  && cd libfprint-elanmoc2
```

### 2. Install build dependencies

```bash
sudo apt update \
  && sudo apt install devscripts \
  && sudo apt build-dep libfprint
```

### 3. Update the Debian changelog

```bash
DEBFULLNAME='Local Builder' \
DEBEMAIL='builder@localhost' \
dch -v '1:1.94.7+tod1-0ubuntu5~24.04.9+elanmoc2' \
  'Patched version with elanmoc2 support'
```

### 4. Build the Debian packages

```bash
DEB_BUILD_OPTIONS=nocheck dpkg-buildpackage -b -uc -us
```

### 5. Install the patched version

```bash
sudo apt install \
  ../libfprint-2-2_*+elanmoc2_amd64.deb \
  ../libfprint-2-tod1_*+elanmoc2_amd64.deb
```

### 6. Unhold the packages in case they are held

```bash
sudo apt-mark unhold libfprint-2-2 libfprint-2-tod1
```

This enables regular updates from the official Ubuntu apt repo to replace this patched version in case they push an update.

### 7. Confirm the installed version

```bash
sudo apt policy libfprint-2-2 libfprint-2-tod1
```

For both packages, the installed version should be:

```text
1:1.94.7+tod1-0ubuntu5~24.04.9+elanmoc2
```

## Uninstallation

```sh
sudo apt install --reinstall \
  libfprint-2-2=1:1.94.7+tod1-0ubuntu5~24.04.9 \
  libfprint-2-tod1=1:1.94.7+tod1-0ubuntu5~24.04.9
```

This downgrades the packages `libfprint-2-2` and `libfprint-2-tod1` to the original unpatched version.

## Applying the patch yourself

The `upstream-elanmoc2-patch` branch holds the commits that represent the patch.
Take the `noble` branch as your base and apply the necessary commits:

```sh
git cherry-pick fb214669a1a04debaa6386809af1cb9dc75b5a1f^..9f169dcc16da037c081cf588a1652d541602e09c \
  && git cherry-pick fe9d84198253d4aa7be256f96e603596cdbfb6d2
```
