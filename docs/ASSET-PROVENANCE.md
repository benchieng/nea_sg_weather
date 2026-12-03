# Bundled asset provenance

NEA removed the legacy `https://www.nea.gov.sg/assets/images/...` static
paths when nea.gov.sg was rebuilt (all URLs now return 404; see issue #62).
The images below were recovered from the Internet Archive (captures from
2019–2025) and are bundled so the integration no longer depends on NEA's
website layout. Copyright Meteorological Service Singapore (MSS) / NEA.

Original URL root: `https://www.nea.gov.sg/assets/images/`

## Map overlays (`www/map/`) — archived originals

| File | Recovered from | Archive capture |
| --- | --- | --- |
| `base-853.png` | `map/base-853.png` | 2019-03-24 |
| `expressway.png` | `map/expressway.png` | 2019-03-24 |
| `Landmarks.png` | `map/Landmarks.png` | 2019-03-24 |
| `MRT.png` | `map/MRT.png` | 2019-03-24 |
| `SG-Township.png` | `map/SG-Township.png` | 2019-03-24 |
| `rain-legend.jpg` | `temp/rain-legend.jpg` | 2020-02-20 |

## Forecast condition icons (`www/icons/weather-bg/`)

64×64 white icons, same naming as the old NEA API condition codes.

**Archived originals (17):** CL, FA, FN, FW, HG, HS, HT, HZ, LR, LS, PC, PN,
PS, RA, SH, TL, WD — each from an Internet Archive capture of
`icons/weather-bg/<code>.png` (2020–2025).

**Derived stand-ins (17):** never archived at Wayback, so these reuse the
closest archived pictogram until real replacements are available:

| Missing code | Condition | Donor |
| --- | --- | --- |
| BR | Mist | HZ |
| DR | Drizzle | LS |
| FG | Fog | HZ |
| HR | Heavy Rain | HS |
| LH | Slightly Hazy | HZ |
| NA | Unknown (fallback) | CL |
| OC | Overcast | CL |
| SK | Strong Winds, Showers | HG |
| SN | Snow | SH |
| SR | Strong Winds, Rain | HG |
| SS | Snow Showers | SH |
| SU | Sunny | FA |
| SW | Strong Winds | WD |
| WC | Windy, Cloudy | PC |
| WF | Windy, Fair | FA |
| WR / WS | Windy, Rain / Showers | HG |

All Singapore-relevant current forecast texts map to codes with archived
originals; the derived codes cover legacy or never-used conditions.

## Not bundled

The 50 km rain map (`weather.gov.sg/files/rainarea/50km/v2/dpsri_*.png`) is
live data, still fetched from NEA at runtime.
