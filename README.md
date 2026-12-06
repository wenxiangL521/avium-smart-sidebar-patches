# Avium Smart Sidebar Patches

AOSP / LineageOS 23.2 / AviumUI 16.2.3 platform patches for **AviumSmartSidebar** (`topic: smart-sidebar`).
All patches are authored by `wenxiangL521`.

## Patch List (12 patches)

| Directory | Target Path | Base Commit | Patches |
| --- | --- | --- | --- |
| `android_frameworks_base/` | `frameworks/base` | `95ee70c56` (Gerrit `#1453` tip) | 5 |
| `android_packages_apps_Launcher3/` | `packages/apps/Launcher3` | `c73eeb9` | 4 |
| `android_vendor_avium/` | `vendor/avium` | `d6c33f1` (Gerrit `#1427` tip) | 2 |
| `android_packages_apps_AviumSystemUIEX/` | `packages/apps/AviumSystemUIEX` | `6f122d8` (Gerrit `#1420` tip) | 1 |

## Contents

- `frameworks/base` `0001`–`0004`: sidebar bridge, split-screen hook, short-swipe + hold trigger, popup bounds fix (rebased on AviumUI 16.2.3).
- `frameworks/base` `0005`: Avium orb morph on the back arrow, 3-button visual edge swipe (strictly when Smart Sidebar is enabled), and LineageOS edge long-swipe conflict guard.
- `Launcher3` `0001`–`0004`: recents mini-window option, edge gesture exclusion, cloned apps drawer filter, and popup mode for recents shortcuts.
- `vendor/avium` `0001`–`0002`: ship `AviumSmartSidebar` and drop `AviumFreeWindow` from `PRODUCT_PACKAGES`.
- `AviumSystemUIEX` `0001`: route global sidebar entry to `AviumSmartSidebar` (`SidebarSettingsActivity`).

## Apply

```bash
cd <aosp>/frameworks/base
git am /path/to/patches/android_frameworks_base/*.patch   # apply in order
```

If upstream has moved ahead, use `git am -3`.

## Companion Repository

- Side panel & settings app (4 rewritten commits, `a913ae4`): [`android_packages_apps_AviumSmartSidebar`](https://github.com/wenxiangL521/android_packages_apps_AviumSmartSidebar)
