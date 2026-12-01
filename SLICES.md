# Iterative Slices

Each slice ships to GitHub Pages from `main`. Each slice gets a Git tag. Revert by checking out a tag, then pushing that state to `main` when approved.

## Slice 0 — v2 story runner
- Tag: `slice-0-v2-story-runner`
- Proves: story runner, one island arc, recruitment gate, captain fight, bounty reaction, route unlock, local save/load, Three.js sea scene.

## Slice 1 — Sail + Dock
- Tag: `slice-1-sail-dock`
- Proves: controllable ship, dock proximity gate, first success through play, perf HUD, save_version 2.
- Gate: player can sail to Driftwood Cay, dock, and start the arc without reading a manual.

## Next slices
- Slice 2 — Walkable island zone: dock to town path, Mira interaction point, objective marker.
- Slice 3 — Bond choice: two crew options, visible consequence, recruitment state.
- Slice 4 — Tactical fight: captain + 2, two abilities, retry, juice.
- Slice 5 — Liberate outcome: alliance/plunder choice, bounty ticker, route unlock, save/load test.

## Revert
```bash
git fetch --tags
git checkout slice-0-v2-story-runner
# inspect, then if approved:
git checkout main
git reset --hard slice-0-v2-story-runner
git push --force-with-lease origin main
```
