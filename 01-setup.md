# 1. Setup

## Machine

- Linux x86_64 (Ubuntu 22.04 or newer)
- 32 GB RAM or more, 400 GB free SSD

## Packages (Ubuntu)

```
sudo apt install bc bison build-essential ccache curl flex g++-multilib gcc-multilib \
  git git-lfs gnupg gperf imagemagick lib32readline-dev lib32z1-dev libdw-dev libelf-dev \
  lz4 libsdl1.2-dev libssl-dev libxml2 libxml2-utils lzop pngcrush rsync schedtool \
  squashfs-tools xsltproc zip zlib1g-dev python3 python-is-python3
```

`repo`:

```
mkdir -p ~/bin && curl -o ~/bin/repo https://storage.googleapis.com/git-repo-downloads/repo
chmod a+x ~/bin/repo
```

## Source

Needs a GitHub SSH key with access to Lumora-Project.

```
mkdir ~/lumora && cd ~/lumora
repo init -u ssh://git@github.com/Lumora-Project/android.git -b 17.2 --git-lfs
repo sync -c -j8 --force-sync --no-clone-bundle --no-tags
```

Vanilla only (no access to the GApps LFS storage):

```
repo init -u ssh://git@github.com/Lumora-Project/android.git -b 17.2 --git-lfs -g default,-gms
```

## ccache

```
export USE_CCACHE=1 CCACHE_EXEC=/usr/bin/ccache
ccache -M 50G
```

## Build

```
source build/envsetup.sh
breakfast <device>
m lumora
```

| Variant | How |
|---|---|
| Vanilla | default |
| GMS | `export WITH_GMS=true` before `breakfast` |
| GMS mini / pico | also `TARGET_USES_MINI_GAPPS=true` / `TARGET_USES_PICO_GAPPS=true` |

Output: `out/target/product/<device>/Lumora-v<version>-<codename>-<device>-<date>-<type>-<GMS|Vanilla>.zip`
