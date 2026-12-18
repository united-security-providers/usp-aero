> For AI agents: this documentation is indexed at https://docs.united-security-providers.ch/usp-aero/llms.txt, and every page is available as markdown at its own address plus index.md.

# Lua Scripts

Assigns [Lua scripts](../../local-files/lua-scripts) to this route. Each assigned script runs for
every request handled by the route, in addition to any Lua scripts assigned at the
[virtual host level](../error-pages#lua-scripts). Click "Add lua script" to add an entry, and
"Manage Lua Scripts" to edit the available scripts.

### Lua Script {#localLuaScriptId}

The [Lua script](../../local-files/lua-scripts) to run.

- **Values:** one of the configured Lua scripts
- **Default:** none
- **Required:** yes

### Execution Order {#executionOrder}

When the script runs relative to the [rule engine](../rule-engine):

- **First** runs the script *before* the rule engine, so the rule engine inspects whatever the script
  changed.
- **Last** runs the script *after* the rule engine, so the script's changes are not inspected.

Each virtual host- or route-level script forms its own entry; several entries run in the order they
are listed.

- **Values:** `First`, `Last`
- **Default:** `First`
- **Required:** yes

The same script may be assigned more than once only with a different execution order; assigning it
twice with the same order is rejected.
