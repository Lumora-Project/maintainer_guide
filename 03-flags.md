# 3. Flags

Put these in `lumora_<device>.mk`. All are optional; what is left out is detected or hidden.

```make
# Lumora
LUMORA_MAINTAINER    := YourName
LUMORA_SOC           := Qualcomm Snapdragon 660
LUMORA_CPU           := Kryo 260
LUMORA_CPU_CLUSTERS  := 4:Gold:2.2 4:Silver:1.84
LUMORA_GPU           := Adreno 512 | OpenGL ES 3.2, Vulkan
LUMORA_PROCESS       := 14 nm | SDM660
LUMORA_MODEM         := Snapdragon X12 | 4G, up to 600 Mbps
LUMORA_CONNECTIVITY  := Wi-Fi 5 | Bluetooth 5.0
LUMORA_AI            := Hexagon 680 | DSP with HVX
LUMORA_ISP           := Spectra 160 | Dual 14-bit ISP
LUMORA_DISPLAY       := 6.3
LUMORA_BATTERY       := 4000
LUMORA_CAMERA        := 48 + 5 MP
LUMORA_KERNEL_SOURCE := https://github.com/<you>/<kernel>
```

| Flag | Format | Notes |
|---|---|---|
| `LUMORA_MAINTAINER` | letters, digits, `.` `_` `-` | Shown in About phone. Official only with a certificate. |
| `LUMORA_SOC` | `[Vendor] Name` | Vendor: Qualcomm, MediaTek, Google, Samsung |
| `LUMORA_SOC_BADGE` | up to 5 characters | Default: model number (`660`) |
| `LUMORA_CPU` | core family | |
| `LUMORA_CPU_CLUSTERS` | `count:name:GHz`, fastest first | Default: read from the device |
| `LUMORA_GPU` `_PROCESS` `_MODEM` `_CONNECTIVITY` `_AI` `_ISP` | `value` or `value \| note` | Chipset tiles |
| `LUMORA_RAM` | GB | Leave unset if the device has several RAM sizes |
| `LUMORA_BATTERY` | mAh | Default: `power_profile.xml` |
| `LUMORA_DISPLAY` | inches | |
| `LUMORA_CAMERA` | text | |
| `LUMORA_KERNEL_SOURCE` | `https://` | Must be the source of the kernel you ship (GPL) |

## Rules

- Use official specifications, not guesses.
- Use the CPU frequencies from your kernel's cpufreq tables.
- Numbers are localized by Settings; write `6.3`, not `6,3 inci`.
