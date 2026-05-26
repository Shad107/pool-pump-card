# Pool Pump Card

[![HACS Custom](https://img.shields.io/badge/HACS-Custom-orange.svg)](https://hacs.xyz/)
[![License](https://img.shields.io/github/license/Shad107/pool-pump-card.svg)](LICENSE)

Custom Lovelace card for the
[Shad107/ha-pool_pump](https://github.com/Shad107/ha-pool_pump) integration.

Reads the pool sensor's inline SVG attribute and renders the visual along
with the schedule, current state, and Auto/On/Off/Refresh action buttons.

## Requirements

Install the integration first:
[Shad107/ha-pool_pump](https://github.com/Shad107/ha-pool_pump). Pick a
pool model in the integration options so the SVG is generated.

## Install

### Via HACS (recommended)

1. HACS → **Frontend** → top-right menu → *Custom repositories*.
2. Add `https://github.com/Shad107/pool-pump-card` as category **Plugin**.
3. Search **Pool Pump Card** → install.
4. Reload your dashboard (Ctrl+F5).

The card auto-registers — HACS handles the JS resource for you.

### Manual

1. Copy `pool-pump-card.js` and `pool-pump-card-editor.js` to
   `/config/www/community/pool-pump-card/`.
2. *Settings → Dashboards → Resources → +Add resource*:
   - URL `/local/community/pool-pump-card/pool-pump-card.js`
   - Type `JavaScript Module`
3. Reload your dashboard.

## Use

In your dashboard:

1. **Edit dashboard → Add card → Pool Pump Card**.
2. Pick the integration's pool sensor (defaults to
   `sensor.pool_pump_manager_piscine` / `…_pool`).
3. Save.

The visual editor takes care of the rest. No YAML required.

### YAML config (for power users)

```yaml
type: custom:pool-pump-card
pool_entity: sensor.pool_pump_manager_piscine
# Optional overrides — autodetected from the same prefix if omitted:
title: "Piscine"                     # default = preset name
mode_entity: select.pool_pump_manager_mode
status_entity: sensor.pool_pump_manager_statut
start_entity: sensor.pool_pump_manager_heure_de_debut
end_entity: sensor.pool_pump_manager_heure_de_fin
duration_entity: sensor.pool_pump_manager_duree_journaliere
temperature_entity: sensor.pool_pump_manager_temperature_utilisee
heatwave_entity: binary_sensor.pool_pump_manager_mode_canicule
pump_target_entity: binary_sensor.pool_pump_manager_pompe_doit_tourner
```

The autodetection tries both French and English entity naming, so a
fresh install in either locale should just work without overrides.

## What you see

- **Header**: pool model name, heatwave badge if active, current mode pill
- **Visual**: SVG of the pool at correct shape and proportions, gentle
  shimmer animation when the pump is running
- **Schedule strip**: start / end / duration / water temp / status
- **Actions**: Marche / Auto / Arrêt buttons (call `select.select_option`
  on the mode entity) + Refresh (calls `pool_pump.refresh`)

## License

MIT — see [LICENSE](LICENSE).
