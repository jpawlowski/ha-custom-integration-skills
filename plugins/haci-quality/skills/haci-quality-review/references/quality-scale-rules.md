# Integration Quality Scale — the rule list, and where it differs here

The authoritative list is `script/hassfest/quality_scale.py` in `home-assistant/core`, and every rule has its own page
at `https://contributors.home-assistant.io/core/quality-scale/<rule-id>/` — fetch that page for the rule you are
judging rather than working from a paraphrase. The index of all of them, with the current count per tier, is
[the rules page](https://contributors.home-assistant.io/core/quality-scale/rules/). Tiers are cumulative: Silver
requires all of Bronze, Gold all of Silver, Platinum all of Gold.

**The scale has no tiers for custom integrations.** The `quality_scale` key in `manifest.json` is optional and is not
shown in the Home Assistant UI: Home Assistant reports every custom integration's tier as `custom`, whatever the
manifest says. A claimed tier is therefore a self-assessment that documents the bar the project set itself, never
something Home Assistant or the Marketplace checks. The project's `AGENTS.md` may name the tier it targets; that
target is the one to audit against.

## The rules, per tier

Walk these ids. Below, only the rules whose answer differs for a custom integration, or that carry a trap, are spelled
out; for every other id the upstream rule page is the description.

**Bronze** — `action-setup`, `appropriate-polling`, `brands`, `common-modules`, `config-flow`,
`config-flow-test-coverage`, `dependency-transparency`, `docs-actions`, `docs-conditions`,
`docs-high-level-description`, `docs-installation-instructions`, `docs-removal-instructions`, `docs-triggers`,
`entity-event-setup`, `entity-unique-id`, `has-entity-name`, `runtime-data`, `test-before-configure`,
`test-before-setup`, `unique-config-entry`

**Silver** — `action-exceptions`, `config-entry-unloading`, `docs-configuration-parameters`,
`docs-installation-parameters`, `entity-unavailable`, `integration-owner`, `log-when-unavailable`,
`parallel-updates`, `reauthentication-flow`, `test-coverage`

**Gold** — `devices`, `diagnostics`, `discovery`, `discovery-update-info`, `docs-data-update`, `docs-examples`,
`docs-known-limitations`, `docs-supported-devices`, `docs-supported-functions`, `docs-troubleshooting`,
`docs-use-cases`, `dynamic-devices`, `entity-category`, `entity-device-class`, `entity-disabled-by-default`,
`entity-translations`, `exception-translations`, `icon-translations`, `reconfiguration-flow`, `repair-issues`,
`stale-devices`

**Platinum** — `async-dependency`, `inject-websession`, `strict-typing`

## Where this differs from the upstream wording

| Rule                      | What it takes here                                                                                                                                                                                 |
| ------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `appropriate-polling`     | An interval that fits the data for most users — coordinator `update_interval`, or `SCAN_INTERVAL` in the platform when `_attr_should_poll`. **Never a config field**                                |
| `brands`                  | Icon and logo ship in `custom_components/<domain>/brand/`, not in the brands repository Core integrations use                                                                                      |
| `common-modules`          | Upstream says `coordinator.py` and `entity.py`; a `coordinator/` and an `entity/` package are an accepted equivalent in a custom integration                                                       |
| `dependency-transparency` | Four separate checks: source under an OSI-approved licence, published on PyPI, built and published by a public CI pipeline, and every PyPI version matching a tagged commit                        |
| `has-entity-name`         | `_attr_has_entity_name = True`. Required for new integrations; leaving it unset is legacy naming, not a style choice                                                                                |
| `entity-unavailable`      | A fetch that succeeded but lacks one value is `unknown`, not unavailable                                                                                                                           |
| `log-when-unavailable`    | Once at **`info`** on the way down and once on recovery, never per poll. With a coordinator this is automatic; without one it needs an explicit flag                                                |
| `test-coverage`           | Above 95% in **every** module, not just in total                                                                                                                                                   |
| `dynamic-devices`         | A listener diffs `set(coordinator.data)` against a `known_devices` set and adds the new ones — not a one-off filter at setup                                                                       |
| `entity-translations`     | Names come from `translation_key`. Exceptions: `name=None` for the device's main feature, and a device-class name on the platforms that produce one                                                 |
| `icon-translations`       | Icons come from `icons.json`, never `EntityDescription(icon=...)`. Do **not** override an icon the device class already gives                                                                       |
| `repair-issues`           | Actionable problems raise an issue and resolved ones are deleted. Do not raise one for something the user cannot fix themselves                                                                    |
| `stale-devices`           | Devices that disappear upstream are removed: `async_get_device_by_identifier((DOMAIN, id), entry.entry_id)`, then `async_remove_device(device.id)`                                                  |
| `inject-websession`       | Home Assistant's shared `aiohttp`/`httpx` session is injected. Exception: when cookies must not be shared, create an isolated one with `async_create_clientsession` / `create_async_httpx_client` |

## Where the `docs-*` rules are met

In the integration's own documentation — the README and any user documentation the repository ships — not on
home-assistant.io. Which file covers which rule is the project's choice; where it has none, follow Home Assistant's
[integration page order](https://contributors.home-assistant.io/writing/reference/integration-page/), which already
names a section for most of them.
