# 4. Official builds

## Apply

1. Open a **Maintainer application** in [apply_maintainer](https://github.com/Lumora-Project/apply_maintainer).
2. If accepted, open **Maintainer details** with your `platform.x509.pem`.
3. Your record is published in [OTA](https://github.com/Lumora-Project/OTA) as `maintainers/<name>.json`.

## Release keys

Generate once and keep them private:

```
subject='/C=XX/O=YourName/CN=YourName'
mkdir -p ~/.android-certs
for k in releasekey platform shared media networkstack nfc bluetooth sdk_sandbox verifiedboot; do
  ./development/tools/make_key ~/.android-certs/$k "$subject"
done
```

Use them in the build:

```
mkdir -p vendor/lumora-priv/keys
cp ~/.android-certs/* vendor/lumora-priv/keys/
echo 'PRODUCT_DEFAULT_DEV_CERTIFICATE := vendor/lumora-priv/keys/releasekey' > vendor/lumora-priv/keys/keys.mk
```

## Build

```
export LUMORA_BUILD_TYPE=OFFICIAL
source build/envsetup.sh
breakfast <device>
m lumora
```

The build stops if your record is missing or does not list the device.

## Status in About phone

| Status | When |
|---|---|
| Official | record valid, device listed, ROM signed with your registered key, same `LUMORA_MAINTAINER` |
| Community | anything else; your name is still shown |
| Unknown | record altered, or `OFFICIAL` without passing |

## Rules

- Never share `.pk8` or `.key` files, never commit them.
- Never sign with the AOSP test keys.
- Lost or leaked key: report it in apply_maintainer; the certificate is revoked and reissued.
