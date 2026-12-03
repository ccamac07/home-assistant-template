# Traps: what has already bitten

Approaches that looked reasonable and misled. Read before structural work. Add yours.

## A passing request is not a valid configuration

The configuration check endpoint answers success even when the configuration is
invalid; the answer is in the body. `bin/ha-api check-config` reads it and exits
non-zero. A check piped into `tail` or `grep` loses that exit code.

## Dashboards are not in the YAML

UI-managed dashboards, helpers and registries live in `.storage`. Editing those
files by hand can be overwritten or corrupt the system, and the Git mirror does
not cover them. Use `bin/ha-dashboard` or the UI.

## A missing share looks like an empty folder

Never create a local folder where the mounted share should be: tools then succeed
against the wrong files.

## A new feature can collide with an old one

Before adding a mode, helper or schedule, search for existing ones that drive the
same devices. Two controllers for one device fight each other.
