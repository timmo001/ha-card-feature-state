# State card feature

> [!WARNING]
> This card feature is experimental, and breaking changes may occur.

A custom Home Assistant tile card feature that renders the state of an entity
using `state-display`. Supports selecting any state content item including attributes.

<img width="1431" height="481" alt="image" src="https://github.com/user-attachments/assets/e80b2bfa-d317-42f3-af2d-1d951d1ac89d" />

<!-- ha-marketplace:exclude-start -->

## Installation

### Marketplace (Recommended)

[![Open your Home Assistant instance and open a repository in the Marketplace.](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=timmo001&repository=ha-card-feature-state&category=plugin)

1. Open the repository in the Marketplace with the button above, or add `https://github.com/timmo001/ha-card-feature-state` as a custom repository of the type **Dashboard**
2. Select **Install**
3. Reload your browser

The Marketplace adds the dashboard resource for you.

### Manual

1. Download `ha-card-feature-state.js` from the [latest release](https://github.com/timmo001/ha-card-feature-state/releases/latest)
2. Put it in the `www` folder of your configuration
3. Add `/local/ha-card-feature-state.js` as a dashboard resource of the type **JavaScript module**

### Publish to a running Home Assistant (SSH)

Copy `.env.example` to `.env`, set `PUBLISH_TARGET` (and optional `PUBLISH_PORT`), then run:

```bash
pnpm publish-to-local
```

This builds and syncs `dist/ha-card-feature-state.js` to `/config/www/community/ha-card-feature-state/` on the remote.

<!-- ha-marketplace:exclude-end -->

## Usage

Add the feature to a tile card in YAML:

```yaml
type: tile
entity: sensor.living_room_temperature
features:
  - type: custom:hui-state-card-feature
    state_content: state
    target_font_size: 24
    font_weight: 500
```

### Options

- `state_content` (`string`, optional): which state content key to render.
  Defaults to `state`. Examples: `state`, `last_changed`, `last_updated`,
  `device_name`, `area_name`, `floor_name`, or any attribute name.
- `target_font_size` (`number`, optional): target font size in pixels. Clamped
  between 12 and 28. Defaults to 24.
- `font_weight` (`number`, optional): font weight. One of `300`, `400`, `500`,
  or `700`. Defaults to `500`.
