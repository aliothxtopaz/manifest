# aliothxtopaz manifest

Custom [AOSPA Topaz (Android 13)](https://github.com/AOSPA) manifest for the
Xiaomi alioth (Poco F3 / Redmi K40), carrying aliothxtopaz changes on top of
upstream AOSPA.

Everything that is not listed in `forks.xml` or `alioth.xml` is synced straight
from upstream AOSPA/CLO/AOSP, so upstream stays easy to merge.

## Sync

```bash
mkdir aliothxtopaz && cd aliothxtopaz
repo init --depth=1 -u https://github.com/aliothxtopaz/manifest -b topaz
repo sync -j$(nproc) --no-clone-bundle --current-branch --no-tags
```

## Build

```bash
source build/envsetup.sh
lunch aospa_alioth-userdebug
rom-build.sh alioth
```

## Layout

| file | purpose |
| --- | --- |
| `default.xml` | upstream AOSPA remotes + includes |
| `aosp.xml`, `aospa.xml`, `system.xml`, `vendor.xml`, `obsolete.xml` | upstream AOSPA manifest (unchanged) |
| `alioth.xml` | device tree, kernel and vendor blob projects for alioth |
| `forks.xml` | projects that carry aliothxtopaz changes (this is where our work lives) |

Branch: `topaz` (AOSPA 13).