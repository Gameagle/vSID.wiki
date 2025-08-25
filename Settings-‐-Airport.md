Airport settings are configured as .json file. It is recommended to have a single file per airport to keep the overview (e.g. icao.json).

## Airport ICAO Code
Airport ICAO Code.

**Caution: ICAO code need to be written in UPPER case!**

## Airport Elevation
Airport elevation to prevent the auto mode to edit flightplans in the air.

`"elevation": 156`

## Runways
Available runways to select for the runway menu.

`"runways": "07L,07R,25L,25R"`

## Approach Sector Indicators
To enable the auto mode to turn off automatically depending on the active ATC stations. This is only required for APP and CTR stations. When no APP station is defined, the ICAO_X_APP will be used with all APP stations with the same, highest priority.

`"appSI": "HMM, PADL, PADH"` (example of EDDG, where HMM is responsible for topdown service while PADL and PADH are staffed)

The SI furthest to the left has the highest priority for the airport. 

**To use the auto mode as CTR (incl. APP when the login is different than the airport ICAO) the SIs need to be defined!**

> default: {}
        
## Transition Altitude
Airport Transition Altitude.

`"transAlt": 5000`

## Maximum Initial Climb
Maximum initial climb to select in the climb menu.

`"maxInitialClimb": 7000`

> default: {}

This item is designed to have a maximum altitude for the climb menu. This setting does not need to match with the actual maximum initial climb available for the SIDs.

When you have initial climbs "by ATC" make sure to select the highest possible climb assigned with the clearance here.

## Custom Rules
All custom rules need to be defined initially in the airport settings. A name (can be choosen freely) and and the initial state (on = true/off = false) is required.

`"customRules": {"traalg": false}`

> default: {}

Example: When the restricted area (TRA/EDR) Allgäu (ALG) is active, the SID via waypoint ALG should not be assigned automatically.

## Departure Intersections
Departure intersections can be defined per runway to be selected within the intersection menu. They **limited to three characters**!

`"intersections": {"25C": "L1,L3,L4,L5,L6,L9,M6,M8,M10"}`

## Time Mode
It can be defined if the time mode for this airport is on or off by default. 

`"timeMode": true` <br>

> available settings: true | false (default)

As all times are defined in local times, the airport time zone need to be defined.

`"timezone": "Europe/Berlin"`

Official TZ identifier can be found on [Wikipedia](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones). 

## Radar Vectored SID
Radar Vectored SIDs ("xxxxxRV") can be disabled within the SID menu when not used at an airport or FIR/vACC. This feature is only for custom radar vectored SIDs and should **not be used when published vectored SIDs are available!** Published SIDs with radar vectored parts need to be defined as any other SID.

`"enableRVSids": false`

> available settings: true (default) | false