---
name: home-assistant-docs
description: Use when working with Home Assistant configuration, dashboards, automations, scripts, helpers, integrations, Lovelace cards, YAML, REST/WebSocket APIs, MCP-based Home Assistant control, HACS/custom cards, or troubleshooting HA behavior. This skill directs Codex to verify current behavior against official Home Assistant documentation and relevant GitHub repositories before making or recommending changes.
---

# Home Assistant Docs

Use official Home Assistant sources first when answering HA questions or changing HA configuration. Prefer live Home Assistant MCP tools for the user's actual instance, and use documentation/GitHub for syntax, current behavior, options, and known issues.

## Source Priority

1. Query the user's Home Assistant instance with MCP tools for actual entity IDs, dashboard config, automations, helpers, states, services, and integration names.
2. Use official Home Assistant documentation for configuration syntax and behavior:
   - https://www.home-assistant.io/docs/
   - https://www.home-assistant.io/integrations/
   - https://www.home-assistant.io/dashboards/
   - https://www.home-assistant.io/docs/automation/
   - https://www.home-assistant.io/docs/scripts/
   - https://www.home-assistant.io/docs/configuration/templating/
3. Use GitHub for source code, examples, issue context, and custom-card documentation:
   - https://github.com/home-assistant/core
   - https://github.com/home-assistant/frontend
   - https://github.com/home-assistant/home-assistant.io
   - https://github.com/home-assistant/architecture
   - https://github.com/RomRider/apexcharts-card
   - https://github.com/thomasloven/lovelace-card-mod
   - https://github.com/custom-cards

## Workflow

For current or version-sensitive HA details, browse official docs or GitHub before finalizing. This includes automation syntax, dashboard card options, integration behavior, HACS/custom cards, service schemas, helper capabilities, and breaking changes.

When changing a live HA instance:

1. Read existing configuration first.
2. Prefer exact entity IDs from `ha_search_entities`, `ha_get_state`, `ha_deep_search`, or dashboard/automation getter tools.
3. Make narrow changes with optimistic locking when tools provide `config_hash`.
4. Verify the changed card, automation, helper, or state after writing.
5. Explain in plain language what changed and whether a reload, restart, or browser refresh is needed.

For dashboards:

- Prefer modern `sections` views and `tile`, `entities`, `statistics-graph`, `history-graph`, and established custom cards already installed in the user's HA.
- Do not guess custom-card options. Check the card's GitHub README or docs.
- For ApexCharts-card, verify `group_by`, `statistics`, `show`, `header`, `annotations`, and `apex_config` options against the upstream README.

For automations/scripts:

- Prefer native triggers, conditions, and actions over complex templates when possible.
- Test Jinja templates with HA template evaluation before saving complex logic.
- Use descriptions that state the user's intent so future edits are safer.

## Reference

Read `references/sources.md` when source URLs or search targets are needed.
