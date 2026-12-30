# TycoOn v3.1 Multi-App Universal (Private)

Download `TycoOn-v3.1-MultiApp-Universal.zip` directly from this repository (click the `.zip` file above → **Download raw file** / **View raw**).

## What's new in v3.1
- Added **Target Apps (Multi-App)** management card in WebUI (`webroot/index.html`)
- Added `bin/tycoon_apps.sh` to manage per-package kernel module clones (`tyc_000001`–`tyc_000020`) using live `p_val` / `p_ref` from `tycoon_svc`
- Original `bin/tycoon_guard` and all 7 `.ko` files are unchanged
- Preserves `apps.list` and `.forcestop` on module upgrades
- Auto-syncs on boot (`service.sh`, `boot-completed.sh`) and via Action button (`action.sh`)
