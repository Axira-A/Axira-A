# Axira-A GitHub Profile — V5 maintenance guide

This repository is the source of the public GitHub profile for `Axira-A`.

## Architecture

The pink PC-98 profile uses the self-contained SVGs in `assets/pc98/`. The wide and narrow
illustrations contain outlined display type. Keep their alt text and the plain-text section
in README.md synchronized when changing the introduction or project copy. The project cards
link to GitHub and the two download buttons link to the official CurseForge pages.

The existing automation continues to maintain its three layers:

1. **Static vector UI** — `scripts/build_visuals.py` maintains the earlier hero, footer, divider and icons for compatibility. It leaves the new PC-98 files untouched.
2. **Manual project state** — `profile-status.json` is the single source of truth for the `CURRENTLY FORGING` panel.
3. **Live public GitHub data** — `scripts/update_profile.py` queries GitHub's public API, generates the dashboard/activity SVGs, and updates the marker-delimited public repository table in `README.md`.

The main README does not depend on a third-party statistics renderer. External images are limited to small enhancement badges; if they fail, the core profile remains readable.

## Routine edits

### Change the active development focus

Edit `profile-status.json` only. Keep 1–4 items, each with:

```json
{
  "project": "MaplesAdventure",
  "status": "ACTIVE BUILD",
  "detail": "short human-readable focus line"
}
```

Update the top-level `updated` date when the roadmap changes.

### Change projects, featured repositories, or toolchain

Keep the two lists in `profile-config.json` in the same order. Update the project links and illustrations in `README.md` as well.

- `projects` controls the portfolio/project definition.
- `featured_repositories` controls the live table order.
- `tools` documents the local tool icons and labels.

If a new tool is added, create a matching local SVG icon or extend `write_icons()` in `scripts/build_visuals.py`.

## Automation

### Profile refresh

`.github/workflows/profile-refresh.yml`

Runs:

- daily at 03:17 UTC;
- manually with **Run workflow**;
- after edits to the config/status/generator files.

It rebuilds vector UI, refreshes public GitHub metadata, validates the result, then commits only when generated output actually changed.

### Validate profile

`.github/workflows/validate-profile.yml`

Runs on profile changes and pull requests. It checks:

- configuration JSON;
- local README references;
- required SVGs;
- SVG XML validity;
- unsupported `<script>` / `foreignObject` constructs;
- accidental local raster UI regressions;
- Python syntax;
- accidental email exposure in the public README.

## Failure behavior

`update_profile.py` is deliberately conservative. If the GitHub API is temporarily unavailable, it keeps the last valid dashboard and timeline rather than overwriting them with an error state. The cached featured repository metadata lives at `data/live-cache.json`.

## GitHub Actions permissions

The refresh workflow needs repository **Contents: write** permission. The workflow declares this with:

```yaml
permissions:
  contents: write
```

If organization/account policy overrides workflow permissions, enable read/write workflow permissions in repository settings.

## Cache busting

Use fresh asset names for substantial redesigns. Preview both layouts at the 760px media breakpoint.

## Design constraints

Keep these rules unless there is a deliberate redesign:

- Core UI remains SVG/vector.
- No JavaScript in SVG.
- No `foreignObject`.
- Use self-contained SVG animation with a readable static frame and respect reduced motion.
- No invented project completion percentages.
- Dynamic public data must come from GitHub itself.
- Maintenance/debug explanations belong here, not in the public profile README.
