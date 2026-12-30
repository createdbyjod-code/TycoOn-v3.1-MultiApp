# TycoOn v3.3 Universal

Two ready-to-flash builds are available:

1. **`TycoOn-v3.3-Global-Universal.zip`** *(Recommended — fixes the v3.2 bug)*
   - Fixes the Android `toybox sed` JSON bug that caused `License required` and kept `p_uid` stuck at a single UID (`10343`).
   - Switch between **Global Kernel (`p_uid = -1`, all apps `UID >= 10000`)** and **No-Kernel (Userspace Props Only, unloads `tycoon_svc.ko`)** right inside the WebUI.
2. **`TycoOn-v3.3-NoKernel-Universal.zip`** *(Zero `.ko` files)*
   - Contains **no kernel modules (`ko/`) at all** — applies all 20 system-wide soft-reboot properties via `resetprop` only.
   - Note: pure userspace cannot modify kernel-reported `getppid()`, `/proc/*/stat`, or `/proc/*/status` `PPid:`.
