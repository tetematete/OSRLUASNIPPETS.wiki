# ACSR Tags
Changes the driver tags ingame to display Driver Safety and Skill Rating from [ACSR](https://acsr.assettocorsaservers.com/). Requires [ACSM 2.4.13+](https://emperorservers.com/products/assetto-corsa-server-manager)

Displays events remaining for provisional drivers. Uses championship endpoint, so will only work for drivers registered in ACSR-enabled championship. Races should also be started from said championship, or using the start practice session button.

It can be disabled from the chat app.
```ini
[SCRIPT_...]
SCRIPT = "https://raw.githubusercontent.com/tetematete/OSRLUASNIPPETS/refs/heads/main/Server%20Scripts/acsrtags.lua"

[ACSRTAGS]
CHAMPIONSHIP_URL="http://127.0.0.1:8772/championship/000000000000-0000-0000-0000-000000000000" ;Replace this with the link of the championship the race is taking place in.
```