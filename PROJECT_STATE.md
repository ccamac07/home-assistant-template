# Home Assistant state and intentions

Last reviewed: TEMPLATE_DATE

What cannot be read safely from YAML. Decision-oriented, not a list of entities.
Mark each claim as verified, historical or intended.

## Working model

- Home Assistant: TEMPLATE_VERSION and install type, at TEMPLATE_URL (no credentials)
- Live configuration: `TEMPLATE_LIVE_CONFIG_DIR`
- Validation: `bin/ha-api check-config`
- Reload and restart: TEMPLATE who does it and how (the helpers cannot)
- Backups: TEMPLATE where they go and who holds the key

## Current operating intentions

- TEMPLATE: how the house should behave, in plain words

## Managed in the UI (not in Git)

- TEMPLATE: helpers, dashboards and integrations that matter

## Known broken or deferred

- TEMPLATE
