# Pirate RPG Dev Log

Live: https://jachiike-madubuko.github.io/pirate-rpg-prototype/
Repo: https://github.com/jachiike-madubuko/pirate-rpg-prototype

## Reproducible slice order

| Order | When (MST) | Slice | Commit | Tag | Proves |
|---:|---|---|---|---|---|
| 0 | 2026-11-30 21:36 | v2 story runner | `1a36ff8` | `slice-0-v2-story-runner` | Three.js sea scene, one island arc, recruitment gate, simple captain fight, bounty reaction, route unlock, local save/load |
| 1 | 2026-12-01 12:29 | Sail + Dock | `e640bd2` | `slice-1-sail-dock` | Controllable ship, dock proximity gate, perf HUD, save_version 2 |
| 2 | 2026-12-01 13:40 | Walkable Island | `1d9f868` | `slice-2-walkable-island` | Avatar movement after landing, dock sign interaction, Mira interaction point |
| 3 | 2026-12-01 13:41 | Bond Choice | `f5eca20` | `slice-3-bond-choice` | Mira vs Bram bond choice, trust/respect paths, recruitment gate accepts either path |
| 4 | 2026-12-01 13:42 | Tactical Fight | `e267775` | `slice-4-tactical-fight` | Turn intent, Guard vs Sluice Charge, Crew Combo unlock, hit shake |
| 5 | 2026-12-01 13:43 | Liberate Outcome | `cb48965` | `slice-5-liberate-outcome` | Liberate vs Plunder outcome, bounty difference, route unlock keeps outcome |

## How each slice was made

1. Start from previous tag on `main`.
2. Patch `index.html` only for the slice goal.
3. Run JS syntax check on extracted scripts.
4. Commit with `Slice N: name`.
5. Create annotated tag `slice-N-name`.
6. Push `main` and the tag.
7. Wait for GitHub Pages, verify live title contains the slice name.

## Revert to any slice

```bash
git fetch --tags
git checkout slice-2-walkable-island
# inspect locally first
git checkout main
git reset --hard slice-2-walkable-island
git push --force-with-lease origin main
```

## Dock rule

Dock stays maintained in every slice: ship must sail near Driftwood Cay, Dock button enables, landing starts the island arc. Slice 2 adds walking after docking; later slices keep the dock gate intact.

## Next slices

- Slice 6: stranger playtest instrumentation: FTUE timestamps, completion funnel, export log.
- Slice 7: data-driven island JSON: move Driftwood content out of hard-coded scene text.
- Slice 8: perf pass: draw-call budget, mobile frame check, loading budget.
