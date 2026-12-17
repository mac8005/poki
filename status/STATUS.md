# Status
Updated: 2026-12-17

## In flight
- Poki 0.5.5 (3046.1) external edition is ready for private installation. The physical Duo update and data retention remain unverified.

## Decisions
- Keep main aligned with upstream. Use dev/duo-screen-repair for local builds.
- Keep the clipboard tool, sequential sharing, failed plan indicators and display diagnostics alongside upstream's idle return and display fixes.

## Next
1. After installation, verify build 3046.1, retained conversations and settings, screenshots and Split View on the Duo.

## Gotchas
- A tag-only clone needs an explicit fetch refspec for origin/main.
- Generate assets and the external project before building. MLX requires the matching Metal toolchain.
- After reruns, 524 of 525 core tests passed. The upstream launch failure receipt measures 728 bytes against a 655-byte assertion.
- Five of six selected simulator tests passed. The Split View pair replacement test missed the expected first Notes activation on both runs.

## Log
- 2026-12-17: Signed 0.5.5 (3046.1) from ec62ee3b. Verified both bundle identities, shared group, device provisioning, signatures and the complete private download from a second host.
- 2026-12-17: Merged upstream 5d37f720 and resolved conflicts for the Duo build.
