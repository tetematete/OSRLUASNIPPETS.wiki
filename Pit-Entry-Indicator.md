# Pit Entry Indicator 
Does what it says on the tin really, scans the pit spline to find the pit entry. Requires MINIMUM csp version `4053` (0.3.0-preview520)

Useful for when tracks have poorly marked pit entries, especially if you happen to have Real Penalty/ACSM/CSP Speeding Penalties enabled.
```ini
[SCRIPT_0_PITINDICATOR]
SCRIPT="https://raw.githubusercontent.com/tetematete/OSRLUASNIPPETS/refs/heads/main/Server%20Scripts/pitIndicator.lua"

[PITINDICATOR] ;Optional Customization
COLOR = 10,0,0,1 ;Red, Green, Blue, Mult Colour of the indicator. Default 10,0,0,1
SIZE = 7, 2 ;Width, Height of the indicator in metres(?). Default 7,2
EXIT = 1; Set to 1 to mark pit exit as well
```

<img width="878" height="537" alt="image" src="https://github.com/user-attachments/assets/6cbf5a81-432e-4f55-ba15-25878fcb025c" />
