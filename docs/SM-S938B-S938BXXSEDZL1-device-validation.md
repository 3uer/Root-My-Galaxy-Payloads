# Galaxy S25 Ultra SM-S938B — S938BXXSEDZL1 device validation

**Validation date:** 2026-12-29  
**Scope:** one physical SM-S938B device, CSC EUX. This is a device-specific observation, not a claim that every regional S25 Ultra variant or firmware behaves identically.

## Device identity

| Field | Observed value |
| --- | --- |
| Model | `SM-S938B` |
| CSC / sales code | `EUX` |
| AP / bootloader build | `S938BXXSEDZL1` |
| Android | 17 |
| One UI | 9.0 |
| Kernel release | `6.6.127-android15-8-p51d15ae-abogkiS938BXXSEDZL1-4k` |
| KernelSU-Next userspace | `ksud 3.4.2 (uapi: 5)` |

The exact kernel release matches the S938B firmware-specific profile family already represented in `support/targets-v3.json`:

- `pa3q-S938BXXSEDZL1-cve-2026-98260-ksun`
- `pa3q-S938BXXSEDZL1-cve-2026-98260-ksu`
- `pa3q-S938BXXSEDZL1-cve-2026-98260-rsksu`

This report records device-side validation and OEM-lock observations; it does not add or change payload artifacts.

## Root state observed

During the tested boot, KernelSU-Next 3.4.2 was present and a root shell returned:

```text
uid=0(root) gid=0(root) groups=0(root) context=u:r:ksu:s0
```

SELinux was enforcing. The root session on this device is temporary for the current boot and should not be confused with an unlocked bootloader or a persistent modification of the boot chain.

## Boot and OEM-lock properties

The following read-only property queries returned:

```text
ro.oem_unlock_supported=1
ro.boot.flash.locked=1
ro.boot.other.locked=1
ro.boot.vbmeta.device_state=locked
ro.boot.verifiedbootstate=green
ro.frp.pst=/dev/block/bootdevice/by-name/frp
knox.kg.state=Completed
ro.boot.kg=0x4
ro.boot.kg.bit=0
```

The global setting query:

```sh
settings get global oem_unlock_allowed
```

returned:

```text
null
```

This means the setting was not present in the queried Settings database. It is not evidence that OEM unlocking is either allowed or denied.

The Android services were present:

```text
service check settings       -> Service settings: found
service check oem_lock       -> Service oem_lock: found
service check knoxguard_service -> Service knoxguard_service: found
```

The presence of these services does not establish that the bootloader will accept an unlock request.

## SecSettings controller analysis

The device's installed `SecSettings.apk` contains `com.android.settings.development.OemUnlockPreferenceController`.

Inspection of its Smali implementation showed that `isAvailable()` requires, among other checks:

1. `ro.frp.pst` to be non-empty;
2. `ro.boot.other.locked` not to equal `1`;
3. `KnoxGuardManager.shouldBlockCustomRom()` to return false;
4. an available `OemLockManager`.

On this device, condition 2 fails because `ro.boot.other.locked=1`. The controller therefore returns unavailable before reaching the later Knox Guard and OemLockManager checks. This is a concrete explanation for why this controller does not expose the preference on the observed build.

The controller's separate enablement logic also checks carrier/user restrictions and Samsung enterprise policy. Those checks were not established as the cause on this device.

## Knox Guard observations and limits

`dumpsys knoxguard_service` reported:

```text
kgState : Completed
ADB blocked : false
DO blocked : false
```

The state `Completed` alone does not prove that `KnoxGuardManager.shouldBlockCustomRom()` returns false. The method's implementation/result was not established during this investigation. No guessed Binder transaction IDs or state-changing Knox Guard calls were used.

## Conclusions

- KernelSU-Next root was observed in the running Android session.
- The bootloader remained locked: `ro.boot.flash.locked=1` and `ro.boot.vbmeta.device_state=locked`.
- Verified Boot reported `green`.
- Firmware reports OEM-unlock support with `ro.oem_unlock_supported=1`, but the global `oem_unlock_allowed` setting was unset.
- The SecSettings OEM-unlock controller is unavailable on this build because `ro.boot.other.locked=1`.
- No successful bootloader unlock was performed or demonstrated. Temporary root is not bootloader unlock.

All commands used for the property and service checks were read-only. No bootloader-unlock confirmation, partition write, firmware flash, property modification, or Knox Guard state change was performed.

## Reproduction checks

These checks only read state:

```sh
su -c 'getprop ro.oem_unlock_supported'
su -c 'getprop ro.boot.flash.locked'
su -c 'getprop ro.boot.other.locked'
su -c 'getprop ro.boot.vbmeta.device_state'
su -c 'getprop ro.boot.verifiedbootstate'
su -c 'settings get global oem_unlock_allowed'
su -c 'service check oem_lock'
su -c 'dumpsys knoxguard_service'
```

Please treat the results as specific to the firmware and device listed above. Re-check after any firmware update.
