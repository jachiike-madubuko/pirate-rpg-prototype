# Iterative Slices

Each slice ships to GitHub Pages from `main`. Each slice gets a Git tag. Revert by checking out a tag, then pushing that state to `main` when approved.

## Slice 0 — v2 story runner
- Tag: `slice-0-v2-story-runner`
- Proves: story runner, one island arc, recruitment gate, captain fight, bounty reaction, route unlock, local save/load, Three.js sea scene.

## Slice 1 — Sail + Dock
- Tag: `slice-1-sail-dock`
- Proves: controllable ship, dock proximity gate, first success through play, perf HUD, save_version 2.
- Gate: player can sail to Driftwood Cay, dock, and start the arc without reading a manual.

## Completed slices
- Slice 2 — Walkable Island: avatar movement, dock sign, Mira interaction.
- Slice 3 — Bond Choice: Mira vs Bram paths.
- Slice 4 — Tactical Fight: intent, Guard, Crew Combo.
- Slice 5 — Liberate Outcome: Liberate vs Plunder.

## Next slices
- Slice 6 — Playtest instrumentation.
- Slice 7 — Data-driven island JSON.
- Slice 8 — Perf pass.

## Revert
```bash
git fetch --tags
git checkout slice-0-v2-story-runner
# inspect, then if approved:
git checkout main
git reset --hard slice-0-v2-story-runner
git push --force-with-lease origin main
```

See `DEVLOG.md` for dates, commits, tags, and reproduction steps.
