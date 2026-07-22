# Holdbrakes
TeTeMaTeTe's awesome hold brakes reminder online script!

Is your server populated by people who don't know how to hold their brakes after a spin?
Worry no more! This online script gives them a gentle reminder to hold their brakes shortly after losing control of their 2 ton death machine.

IMPORTANT CONFIG STUFF
Put the following into your AC server CSP EXTRA OPTIONS:
```ini
[SCRIPT_...]
SCRIPT = "https://raw.githubusercontent.com/tetematete/OSRLUASNIPPETS/refs/heads/main/Server%20Scripts/holdbrakes.lua"

[HOLDBRAKES]
TARGET_RATE_OF_CHANGE=100 ;Sensitivity of the script, lower numbers display warning earlier. rate of change graph avaliable in lua debug app to help with picking the right value
DISPLAY_WARNING_FOR=5 ;Time in seconds to display warning for
FORCE_VICTIM_BRAKES=0 ;0 off, 1 on | automatically holds brakes for warning duration. Ensure the Target rate of change is tuned well. Or don't. lmao.
```