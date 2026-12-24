# 2. Bring-up

Start from a working LineageOS 24 device tree.

## Device repos

Add your trees in `.repo/local_manifests/<device>.xml`:

```xml
<manifest>
  <project path="device/<vendor>/<device>" name="<you>/android_device_<vendor>_<device>" remote="github" revision="<branch>" />
  <project path="vendor/<vendor>/<device>" name="<you>/proprietary_vendor_<vendor>_<device>" remote="github" revision="<branch>" />
  <project path="kernel/<vendor>/<soc>" name="<you>/android_kernel_<vendor>_<soc>" remote="github" revision="<branch>" />
</manifest>
```

Then `repo sync`.

## Product makefile

Rename `lineage_<device>.mk` to `lumora_<device>.mk`:

```make
$(call inherit-product, vendor/lumora/config/common_full_phone.mk)

PRODUCT_NAME := lumora_<device>
```

`AndroidProducts.mk`:

```make
PRODUCT_MAKEFILES := $(LOCAL_DIR)/lumora_<device>.mk
```

Replace every `vendor/lineage/` path with `vendor/lumora/`, for example in `BoardConfig.mk`:

```make
-include vendor/lumora/config/BoardConfigReservedSize.mk
```

## Required

- `TARGET_SCREEN_WIDTH` and `TARGET_SCREEN_HEIGHT` match the panel (boot animation size).
- SELinux enforcing; fix denials, do not set permissive.
- Do not set `TARGET_BOOTANIMATION` (it replaces the Lumora animation).

## Keep as is

LineageOS module and package names (`*.lineage` HALs, `org.lineageos.*`, `device/lineage/sepolicy`, `lineage_health`) are real modules. Do not rename them.

## First build

```
source build/envsetup.sh
breakfast <device>
m lumora
```

`breakfast` falls back to `lineage_<device>` if no Lumora product exists; finish the port before releasing.
