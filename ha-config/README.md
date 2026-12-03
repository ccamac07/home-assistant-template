# Tracked mirror of the live YAML

The mounted live Home Assistant configuration is authoritative. This folder is a
copy of the files named in [allowlist.txt](allowlist.txt), refreshed only after
the live configuration passes validation. Editing here changes nothing in the
house.

```sh
bin/snapshot-ha-config YOUR_LIVE_CONFIG_DIR          # refresh
bin/snapshot-ha-config --check YOUR_LIVE_CONFIG_DIR  # report drift only
```
