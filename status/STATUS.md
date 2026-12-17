# Status
Updated: 2026-12-17

## In flight
- Building and testing the external-connection edition of Poki 0.5.5 (3046.1) for Duo.

## Decisions
- Keep main aligned with upstream. Use dev/duo-screen-repair for local builds.
- Keep the clipboard tool, sequential sharing, failed plan indicators and display diagnostics alongside upstream's idle return and display fixes.

## Next
1. Verify the device build, signing continuity and private install page.

## Gotchas
- A tag-only clone needs an explicit fetch refspec for origin/main.
- Generate both assets and the external project before building. MLX requires the matching Metal toolchain.

## Log
- 2026-12-17: Merged upstream 5d37f720 and resolved conflicts for the Duo build.
