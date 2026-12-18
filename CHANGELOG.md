# Changelog

## Setup page (November 30, 2026)

- Note that live mode depends on DCS World and the home network, and that the display always works in demo mode.
  The script itself is unchanged (still 1.1).

## 1.1 (November 2026)

- Sends whether each threat is above you, below you or about level, for the SPO-15 display's
  В (above) / Н (below) lamps. A threat within 10° of your altitude counts as level (both lamps);
  change `EL_LEVEL_DEG` at the top of the file to adjust. Older displays ignore it.
- Setup page: the network address shows for a few seconds after power-up; the 2.8" display's setup network
  is RWR28-Setup; the ALQ-172 face is demo only (double press MUTE to change face).

## 1.0 (November 2026)

- First public release for the Bench Crow RWR display.
- Sends the radar warning picture from DCS World to the display over your home network (no address to enter).
- Threat symbols for common SAMs (SA-2/3/6/8/10/11/15/19, Hawk, Patriot, Roland and more), AAA,
  airborne threats (shown by aircraft number, e.g. MiG-29 → 29), ships and laser warnings.
- Works alongside other DCS export add-ons.
