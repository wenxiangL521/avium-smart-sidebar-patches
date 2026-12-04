# Avium Smart Sidebar Patches

AOSP / LineageOS 23.2 / AviumUI 16.2 patches for **AviumSmartSidebar** (`topic: smart-sidebar`).

## Patch List (9 patches)

| Directory | Target AOSP Path | Base Commit | Patches |
| --- | --- | --- | --- |
| `android_frameworks_base/` | `frameworks/base` | `e5b848e33` | 4 |
| `android_packages_apps_Launcher3/` | `packages/apps/Launcher3` | `c73eeb92532` | 4 |
| `android_vendor_avium/` | `vendor/avium` | `7dd1599` | 1 |

> Notes:
> - The former `AviumSystemUIEX` master-switch patch (`#1366`) has been dropped because the Smart Multi-Window switch now lives in `Flyme-FreeForm`.
> - The legacy Lineage edge long-swipe patches (`lineage-sdk`, `LineageParts`, and `PhoneWindowManager` fallback) have been dropped; the sidebar now uses a standalone short-swipe + hold gesture in SystemUI.

## Apply

```bash
# Example for frameworks/base (apply in order):
cd <aosp>/frameworks/base
git am /path/to/avium-smart-sidebar-patches/android_frameworks_base/*.patch
```

If upstream has moved ahead, use `git am -3` for a three-way merge.

## Related Repositories

- Side panel app: [`android_packages_apps_AviumSmartSidebar`](https://github.com/wenxiangL521/android_packages_apps_AviumSmartSidebar)
- Settings / entry app: [`Flyme-FreeForm`](https://github.com/wenxiangL521/Flyme-FreeForm)
