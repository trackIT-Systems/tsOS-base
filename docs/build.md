# Build System

## Overview

tsOS-base uses [pimod](https://github.com/Nature40/pimod) to build custom Raspberry Pi OS images. The build process modifies a base Raspberry Pi OS image by applying changes defined in `.Pifile` files.

## Build Files

- `tsOS-base.Pifile` - arm64 build (Raspberry Pi 3+)

## Build Process

1. **Base Image**: Downloads Raspberry Pi OS Lite image (Debian Trixie)
2. **Modifications**: Applies changes via Pifile commands:
   - Package installation (`RUN apt-get install`)
   - File installation (`INSTALL`)
   - Configuration changes (`RUN`)
   - Service enablement (`RUN systemctl enable`)
3. **Output**: Produces `tsOS-base-arm64.img`

## Pifile Structure

### Key Sections

1. **Base Image** (`FROM`): Raspberry Pi OS source
2. **OS Metadata** (`RUN tee /etc/os-release`): Version info from git tags
3. **Package Installation**: Core Debian packages
4. **Custom Files** (`INSTALL`): Copies project directories to image
5. **Git Submodules**: Installs `.git` directories for submodules
6. **Configuration**: Systemd services, permissions, hardware setup
7. **Cleanup** (`ZERO`): Zero-fills unused space

### Important Build Details

- **Image Expansion**: `PUMP 1000M` expands image by 1GB
- **Versioning**: Uses `git describe --tags --always` for version
- **Python Packages**: Installed with `--no-deps` flag (dependencies handled via apt)
- **WittyPi Driver**: Prebuilt module and overlay downloaded from a wittypi4 release; the build fails if the release has no module for an installed kernel
- **TRM200 ModemManager plugins**: `modemmanager-meig-asr` .deb downloaded from its release; the build fails if apt's `modemmanager` is not the exact version the package was built against
- **E3372 modem mode**: `modemmanager-e3372` .deb downloaded from its release (diverts Debian's ModemManager Huawei plugin); same exact `modemmanager` version requirement
- **Release downloads**: release files are downloaded with `INSTALL <url> <dest>`, on the build host, not with `curl` in the image

## Building Locally

```sh
docker-compose run --rm pimod pimod.sh tsOS-base.Pifile
```

### Download cache

[docker-compose.yml](../docker-compose.yml) mounts `~/.cache/pimod` on the host as pimod's cache (`PIMOD_CACHE=/var/cache/pimod`). tsOS-vhf, tsOS-fsk and tsOS-audio mount the same directory, so the four repositories share their downloads, and a rebuild only downloads what changed:

- `~/.cache/pimod/downloads.raspberrypi.com/...`: the base image from `FROM`
- `~/.cache/pimod/github.com/...`: release files installed with `INSTALL <url>`, and the variants' tsOS-base release from `FROM`, keyed by URL
- `~/.cache/pimod/mounts/var/cache/apt/archives`, `~/.cache/pimod/mounts/root/.cache/pip`: apt's and pip's downloads, bind mounted into the image by `CACHE` and unmounted by `UNCACHE` before the cleanup at the end of the Pifile

Cleanup steps such as `apt-get clean` must stay after `UNCACHE`, as they would otherwise clear the cache. Two builds sharing the cache must not run at the same time, in this or another tsOS repository (apt locks its archives directory). The cache grows without limit; delete `~/.cache/pimod/mounts` to clear the package cache.

In CI, the cache starts empty on every run.

## CI/CD

GitHub Actions builds on tag push:
- Uses `Nature40/pimod@v0.12.1` action
- Builds the arm64 image and its block map (`.img.bmap`, pimod's `bmap` input)
- Packages the image as a `.zip` file
- Uploads the `.zip` and the `.img.bmap` to GitHub Releases

Local builds don't create a block map: bmaptool can't see the image's holes through Docker Desktop's file sharing.

See `.github/workflows/build.yml` for details.

## Adding Components

### New Package

Add to appropriate `RUN apt-get install` section in Pifile, between `CACHE` and `UNCACHE`.

### New Service

1. Add service file to `etc/systemd/system/`
2. Enable in Pifile: `RUN systemctl enable <service>.service`
3. Add dependencies/configuration as needed

### New Python Package

1. Add as git submodule in `usr/local/src/`
2. Install in Pifile: `RUN python3 -m pip install --no-deps -e /usr/local/src/<package>`
3. Install apt dependencies separately if needed

### Custom Files

Place files in directory structure matching target filesystem:
- `etc/` → `/etc/`
- `boot/` → `/boot/`
- `usr/` → `/usr/`

Use `INSTALL` command in Pifile to copy.
