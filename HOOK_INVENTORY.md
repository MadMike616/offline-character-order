# Hook Inventory — Offline Character Order

## Plugin metadata

| Field | Value |
|---|---|
| Plugin name | Offline Character Order |
| Plugin ID | offline-character-order |
| Release version | 1.9.38 |
| Inventory updated | 2026-12-08 |
| Source revision | Release runtime/config SHA-256 63505efde276bd6a3f7ca1fdafcb2d86f95d42d09b5d2c283b80e85712763ae5 |
| D2R build(s) audited | D2R 3.3.93847; in-game validation reported for v0.9.36; v1.9.37 runtime not revalidated |
| D2RLoader SDK / Plugin ABI | SDK 0.4.0, ABI 5 |
| Audit status | Complete |

## Scope and method

Inspected plugin-owned files under src/ (plugin.cpp, plugin.rc, and sort_panel_layout.hpp), CMakeLists.txt, and the v0.9.36 main branch. Searched for direct hook and patch installation sites. The v1.9.37 SDK/API naming migration and Release build do not change hook sites.

## Hook sites

| Site ID | Type | Target | Address / identifier | Operation | Guard / validation | Source reference | Notes |
|---|---|---|---|---|---|---|---|
| H-01 | Inline | CharacterSelectEvent | RVA 0x61FDF0 | InstallInlineHook intercepts the character-selection panel event for list ordering and selection synchronization | Expected bytes are supplied through CharacterSelectEventExpected; live widget structures and vtables are validated before mutation | src/plugin.cpp — D2RLoaderLoadPlugin / CharacterSelectEventHook | Limited to supported Offline selector layouts; unchanged from v0.9.36. |
| H-02 | Win32 input-message | Offline selector keyboard messages, WH_KEYBOARD | N/A | SetWindowsHookExW installs CustomOrderKeyboardProc on the selector UI thread | Installed only while the Offline selector is active in Custom mode; explicitly unhooked during shutdown | src/plugin.cpp — InitializeCustomOrderKeyboardHook / ShutdownCustomOrderKeyboardHook | Captures Ctrl+W/S ordering input; unchanged from v0.9.36. |

## Known collision overlaps

| Other plugin | Shared target | Relationship | Evidence / notes |
|---|---|---|---|
| RuffDood Offline Character Order | CharacterSelectEvent, RVA 0x61FDF0 | Same inline entry | The workspace aggregate lists both plugins installing an inline hook at this event entry. |

## Audit notes

Source audit completed for v1.9.37. Release changes the SDK dependency to 0.4.0 / ABI 5 and rebuilds in Release configuration; no hook-site changes from v0.9.36. Runtime behavior has not been retested for v1.9.37. The workspace aggregate identifies RuffDood Offline Character Order as sharing CharacterSelectEvent RVA 0x61FDF0.

Release 1.9.37 review: no native hook, patch, vtable, or OS input/message hook targets changed. Existing validation limits remain applicable.

ABI 5 migration (2026-12-06): source-owned hook sites and expected-byte witnesses are retained from this plugin's own baseline. Rebuilt for D2RLoader 1.4.0-beta. Existing audit limitations remain; in-game verification is pending.


Release preparation 2026-12-08: verified against the authoritative repaired source. Native profiles, assembly adapters, interception addresses and expected byte contracts are unchanged. Only the normal-probability Release build is distributed.
