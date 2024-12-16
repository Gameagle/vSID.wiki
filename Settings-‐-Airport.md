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

## Custom Rules
All custom rules need to be defined initially in the airport settings. A name (can be choosen freely) and and the initial state (on = true/off = false) is required.

`"customRules": {"traalg": false}`

> default: {}

Example: When the restricted area (TRA/EDR) Allgäu (ALG) is active, the SID via waypoint ALG should not be assigned automatically.

## Time Mode
It can be defined if the time mode for this airport is on or off by default. 

`"timeMode": true` <br>

> available settings: true | false (default)

As all times are defined in local times, the airport time zone need to be defined.

`"timezone": "Europe/Berlin"`

Official TZ identifier can be found on [Wikipedia](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones). 

## Example config
```json
{
    "ICAO": {
        "elevation": 123,
        "runways": "36,18",
        "transAlt": 5000,
        "maxInitialClimb": 7000,
        "customRules": {"rule1": false},
        "timeMode": true,
        "timezone": "Europe/Berlin",
        "sids": {
            "SID_WAYPOINT_NAME": {
                "1":{
                    "designator":"A",
                    "rwy": "36",
                    "initial": 4000,
                    "climbvia": true,
                    "prio": 1,
                    "pilotfiled": false,
                    "wtc": "",
                    "engineType": "",
                    "engineCount": 0,
                    "mtow": 0,
                    "customRule": "rule1",
                    "area": "",
                    "equip": "0",
                    "lvp": -1,
                    "timeFrom": -1,
                    "timeTo": -1
                    "actArrRwy": {},
                    "actDepRwy": {}
                },
                "2":{
                    "designator":"B",
                    "rwy": "18",
                    "initial": 4000,
                    "climbvia": true,
                    "prio": 1,
               }
        },
        "areas": {
            "south": {
                "active": false,
                "arrAsDep": true,
                "p1": {"lat": "N050.02.20.342", "lon": "E008.35.26.388"},
                "p2": {"lat": "N050.01.27.003", "lon": "E008.31.40.647"},
                "p3": {"lat": "N050.00.55.348", "lon": "E008.31.57.202"},
                "p4": {"lat": "N050.01.49.291", "lon": "E008.35.43.550"}
            }
        }
    }
}
```