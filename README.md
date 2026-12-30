# TycoOn v3.2 Global Universal

Download `TycoOn-v3.2-Global-Universal.zip` directly from this repository (click the `.zip` file → **Download raw file**).

## What changed in v3.2
- Removed per-app package targeting and `.ko` cloning from v3.1
- Uses `tycoon_svc.ko`'s built-in **`p_uid = -1`** global mode (confirmed across all 7 GKI `.ko` binaries: `android12-5.10` through `android16-6.12`), matching **every user app (`UID >= 10000`)** automatically (including dual/cloned apps & work profiles)
- Soft-reboot properties continue to apply system-wide
- Preserves original `bin/tycoon_guard`, Ed25519 licensing, and all 7 `.ko` files byte-for-byte
- Automatically cleans up any leftover v3.1 files/modules (`tyc_*`, `apps.list`, `run/`)
- WebUI shows live global status (`p_uid`, `p_val`, `p_ref`, `GLOBAL` pill)
