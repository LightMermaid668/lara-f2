# iPhone 17 (iPhone18,3) / iOS 27.2 (24B115) notes

Goal: make RemoteCall-dependent tweaks work stably on this device/build.

## Observed (2026-12-29, on-device logs)
- v2.0.4-terminus (prerelease): signed profile fetched OK, KASLR slide pinned OK,
  then socket-carrier init fails deterministically:
  KRW error -4 (app page-table entry read failed: bulk read received an invalid
  kernel range), libkrw krw_init failed -16. Same across reboots.
- Non-prerelease build: ANE_DIRECT path, exploit success, selftest
  MTE/wide-VA read-only safe mode PASS.
- MTE hardware: socket carrier unavailable; ANE fallback active (may be unstable).

## Code findings
- docs/REMOTECALL.md: RemoteCall verified only on iPhone 16e / 24A435,
  Cyanide-derived synthetic worker thread, TRO swap helper, no direct
  thread_ro writes. Session assumes socket carrier (SOCKET_CARRIER DEINIT PASS).
- RemoteCall.m / vm.h contain 24A435-specific constants and layouts
  (e.g. blocked-helper LR, vm_map_entry layout, CpuDatap offset via profile).
- ds_supports_kcall() returns false; data-only KRW.

## Open questions / next steps
1. Does the RemoteCall session work over ANE_DIRECT carrier, or does it
   implicitly require socket-carrier properties (speed, bulk reads)?
2. Which 24A435 constants differ on 24B115, and can they come from the
   signed profile instead of hardcoding?
3. Why does socket-carrier PTE read fail on iPhone18,3/24B115
   (profile PTOV/carrier metadata vs MTE)?
4. Diagnostic build: log carrier type + each RemoteCall init stage on
   ANE_DIRECT, test on device, iterate from logs/panics.
