# Status
Updated: 2026-12-18

## In flight
- Testing the private Duo build 0.5.5 (3047.1) with the latest Terra and screen handling changes.

## Decisions
- Keep main aligned with upstream. Use dev/duo-screen-repair for local builds.
- Keep the clipboard tool, sequential sharing, failed plan indicators and display diagnostics alongside upstream's idle return and display fixes.

## Next
1. Verify signing, download and typed chat behavior for 3047.1.

## Gotchas
- A tag-only clone needs an explicit fetch refspec for origin/main.
- Generate assets and the external project before building. MLX requires the matching Metal toolchain.
- After reruns, 524 of 525 core tests passed. The upstream launch failure receipt measures 728 bytes against a 655-byte assertion.
- Five of six selected simulator tests passed. The Split View pair replacement test missed the expected first Notes activation on both runs.

## Log
- 2026-12-18: Merged ad04b166. App sources match stable build 3047 before local Duo changes. Only the version file moved to 0.5.6 in the iOS app after the stable tag.
- 2026-12-17: Signed 0.5.5 (3046.1) from ec62ee3b. Verified both bundle identities, shared group, device provisioning, signatures and the complete private download from a second host.
- 2026-12-17: Merged upstream 5d37f720 and resolved conflicts for the Duo build.
