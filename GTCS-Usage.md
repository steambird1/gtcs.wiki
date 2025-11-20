# GTCS Usage

*More introductions are coming soon...*

## Get Started

To get started, you need either

- A GTCS web server, and you need to use `ip [web ip address]` in GTCS client console to connect to it; or
- Use `server_transition.py` which connects to public database.

## Client Keyboard

- Use arrows to control thrust (arrow up = accelerate; arrow down = deflect).
- Key `9`: Suppress GTCS.
- Key `8`: Dismiss shunting order.
- Key `7`: Recall shunting order.
- Key `6`: Query current location.
- Key `5`: Suppress emergency brakes.
- Key `4`: Update location (the same as `at` command).
- Key `3`: Update maximum speed restriction.
- Key `,`: Input `_` (for signal names).
- Key `.`: Discard changes.
- Key `/`: Confirm changes.
- Key `G`: Start AFB, the automation system.
- Thrust display control:
  - Key `Q`: Return to empty page.
  - Key `W`, `E`, `R`, `T`, `Y` are respectively for Anemo, Electro, Pantograph, Geo, Dendro-Pyro.
  - Key `O`/`P` is for anemo charge/discharge.
  - Key `K`/`L` is for electro charge/discharge. Notice that Electro configuration is also determined by battery system.
  - Key `Shift`+`O`/`Shift`+`P` is for dendro charge/discharge.
  - Key `Shift`+`K`/`Shift`+`L` is for pyro charge/discharge.
  - Key `M` is for additional display and `N` is for page switching (Anemo, Electro or carriages) in it.
- Key `Z`: Enter Passing Mode (pass danger signal at 40 km/h).
- Key `V`: Upgrade current system to GTCS-3.

To input uppercased letters use Shift + letters.