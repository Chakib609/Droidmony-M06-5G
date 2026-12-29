# Droidmony — Samsung Galaxy M06 5G Edition (v0.2.0-m06)

Modified build of [NarYuki/Droidmony](https://github.com/NarYuki/Droidmony) (`v0.2.0`) targeting **Samsung Galaxy M06 5G** (MediaTek Dimensity 6300 / MT6835T, Arm Mali-G57 MC2, Android 15).

## Fixes & Optimizations
1. **Fixed 93% boot hang on Mali-G57 MC2 (Job Manager `kbase`)**:
   - Added `kb_is_jm()` probe (`KBASE_IOCTL_VERSION_CHECK_JM`) in `drivers/kbase.h`.
   - Added `TL_JM` fence mode in `drivers/link.h` and `drivers/display/composer.cc` so `composer_host` connects immediately instead of failing after 5 seconds trying CSF-only KCPU queues.
   - Added bounded wait (25 ms) in `GetDisplayReleaseFence()` for the previous frame's `D_DONE` signal to avoid tearing without risking deadlocks.
2. **Multi-device Vulkan semaphore fix (Mali stability)**:
   - Added per-device semaphore rings and `vkGetDeviceQueue`/`vkGetDeviceQueue2` tracking in `drivers/vulkan/icd.cc`.
3. **Performance tuning for Samsung Galaxy M06 5G**:
   - Auto-selects lightweight glass (`const.hds.immersive_material_level=2`) on `SM-M066*` / `MT6835*` when the user has not explicitly chosen a glass level.
   - Removed unnecessary 400 ms blind delay on runtime helper startup in `Main.java`.

See `m06-5g.patch` for the full source diff. Licensed under AGPL-3.0, same as upstream Droidmony.
