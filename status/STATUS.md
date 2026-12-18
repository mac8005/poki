# Status
Updated: 2026-12-18

## In flight
- Private Duo build 0.5.5 (3047.1) is available for installation. The phone version and live typed task latency remain unverified.

## Decisions
- Keep main aligned with upstream. Use dev/duo-screen-repair for local builds.
- Keep the clipboard tool, sequential sharing, failed plan indicators and display diagnostics alongside upstream's idle return and display fixes.

## Next
1. Confirm build 3047.1 and compare chat-timing entries for model requests and phone actions on the Duo.

## Gotchas
- A tag-only clone needs an explicit fetch refspec for origin/main.
- Generate assets and the external project before building. MLX requires the matching Metal toolchain.
- All 20 targeted core tests passed on 3047.1, including the previous launch failure receipt length check.
- Ten of eleven selected simulator tests passed, including the Terra request and Quick Requests checks. The Split View pair replacement test still missed the first Notes activation.

## Log
- 2026-12-18: Signed private build 3047.1 from 25f2ef55 using the local development toolchain. Verified app and widget identities, Duo profiles and a full private download from a second host.
- 2026-12-18: Merged ad04b166. App sources match stable build 3047 before local Duo changes. Only the version file moved to 0.5.6 in the iOS app after the stable tag.
- 2026-12-17: Signed 0.5.5 (3046.1) from ec62ee3b. Verified both bundle identities, shared group, device provisioning, signatures and the complete private download from a second host.
- 2026-12-17: Merged upstream 5d37f720 and resolved conflicts for the Duo build.
