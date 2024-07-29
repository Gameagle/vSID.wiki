## How the plugin is working
Initially the restrictions per designator are checked. If a designator mets all conditions, it is internally stored. If not, the designator will be ignored. After that the designator with the highest priority is choosen as assigned SID. If later another designator with a lower priority is found it is the new internally stored one.

Settings are in "key:value" pairs. If no setting is set in config the plugin falls back to the default value.

## Airport Settings
Airport settings are configured as .json file. It is recommended to have a single file per airport to keep the overview (e.g. icao.json). An example setting can be found below. 

#### ICAO
Airport ICAO Code

Caution: ICAO code need to be written in UPPER case!

#### Airport Elevation
Airport elevation to prevent the auto mode to edit flightplans in the air.

`"elevation": 156`

#### Runways
Available runways to select for the runway menu.

`"runways": "07L,07R,25L,25R"`

#### Approach Sector Indicators
To enable the auto mode to turn off automatically depending on the active ATC stations. This is only required for APP and CTR stations. When no APP station is defined, the ICAO_X_APP will be used with all APP stations with the same, highest priority.

`"appSI": "HMM, PADL, PADH"` (example of EDDG, where HMM is responsible for topdown service while PADL and PADH are staffed)

The SI furthest to the left has the highest priority for the airport.

> default: {}
        
#### Transition Altitude
Airport Transition Altitude.

`"transAlt": 5000`

#### Maximum Initial Climb
Maximum initial climb to select in the climb menu.

`"maxInitialClimb": 7000`

#### Custom Rules
All custom rules need to be defined initially in the airport settings. A name (can be choosen freely) and and the initial state (on = true/off = false) is required.

`"customRules": {"traalg": false}`

> default: {}

Example: When the restricted area (TRA/EDR) Allgäu (ALG) is active, the SID via waypoint ALG should not be assigned automatically.

#### Time Mode
It can be defined if the time mode for this airport is on or off by default. 

`"timeMode": true` <br>

> available settings: true | false (default)

As all times are defined in local times, the airport time zone need to be defined.

`"timezone": "Europe/Berlin"`

Official TZ identifier can be found on [Wikipedia](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones). 

## Designator/SID Settings
A designator can be defined multiple times with different settings. This option enables a lot of possibilities to have a working setup for almost every special case at the airport. A sequential number per SID waypoint is always required as "key" due to the .json format (see example).

#### Designator
SID designator used to create the SID name.

`"designator": "F"` 

> default: ""

#### Waypoint
If the last waypoint of the SID deviates of the waypoint/name used in the SID name (the one used in the setting above), it need to specified here to match the correct SID. 

`"wpt": "ZELTI"` 

"XXX" is used when all waypoints should be accepted for this SID.

> default: ""

#### Runway
Corresponding runway for the SID designator. If a designator is used for multiple runways, they can be specified here as well. The first active runway will be assigned. 

`"rwy": "26L",` `"rwy": "07C,07R",` 

> default: ""

#### Priority (mandatory)
SIDs are assigned based on the priority (1 - 98). If all restrictions are met, the SID with the highest priority will be assigned. 

SIDs with **prio 99** (lowest prio, e.g. if a designator will not be assigned generally) and **prio 0** (highest prio, e.g. if a designator should be deactived with a rule/area) will never be assigned automatically and need to be selected manually. 

It is possible to define the same prio multiple times. If there are no further restrictions that will lead to ignore a designator and there are multiple matches with the same prio, the first match found will be assigned.

`"prio": 1` 

> default value: 99

#### Initial Climb
Initial climb in feet.

`"initial": 7000` 

> default value: 0 | no initial climb will be displayed or set by the plugin

#### Climb via SID | Altitude Highlight
SID has specific altitude or speed restrictions that requires a special phraseology. Initial climb is colored (see general settings) based on this setting. It could also be used for anything that need special attention if there is not such a difference for the phraseology in other countries.

`"climbvia": false`

> available settings: true | false (default)

#### Pilotfiled SID
SID will only be assigned if filed by the pilot. If not filed, it will not be assigned by the plugin and need to be selected manually.

`"pilotfiled": true`

> available settings: true | false (default)

If the SID should also be assigned if not filed, a second designator without this option is required.

#### Aircraft Type
If TRUE, SID is only assigned to defined aircraft. If FALSE, SID is not assigned to defined aircraft.

`"acftType": {"B744": true, "B748": true}`

> available settings: true | false <br> default: {}

#### Destination
If TRUE, SID is only assigned to defined destination, all other destinations will be skipped. If FALSE, SID is not assigned to defined destination.

`"dest": {"EDDN": true}`

> available settings: true | false <br> default: {}

#### Wake Turbulence Category (WTC)
By default all wake turbulence categories are accepted. If the SID should be assigned to a specific or multiple specific WTCs, this can be set here.

`"wtc": "LM"` 

> available settings: LMHJ <br> default: ""

#### Enginetype
If the SID should be used for a specific enginetype only.

`"engineType": "PT"` 

> available settings: J (jet), T (turbo-prop), P (piston) <br> default: ""

#### Amount of Engines
If the SID should be used for a specific amount of engines only (e.g. 2 or 3 engined heavies).

`"engineCount": 3,` 

> default value: 0 (disabled)

If not specified any amount is accepted.

#### Maximum Take-Off Weight (MTOW)
If the SID should be used for a aircraft below a maximum take-off weight only.

`"mtow": 130000` (value in kg) 

> default value: 0 (disabled)

#### Custom Rules
Custom rules are used as all other item and can activated or deactibated. The specific SID will only by assigned if a cutom rule is active. Priority "0" should be used if a rule should deactivate the automatic assignment for this designator. 

`"customRule": "traalg"`

> default: ""

When a custom rule is activated while the auto mode is in use, all outbounds without clearance received flag will get the new SID automatically if the rule applies.

#### Areas
SID will only be assigned to outbounds in the specified area.

`"area": "cargo"`

> available settings: "" | a matching name defined in areas section <br> default: ""

Priority "0" should be used if a rule should deactivate the automatic assignment for this designator. 

#### Equipment
ICAO flightplan equipment including PBN codes can be defined wether they need to be available or not. When pilots file FAA equipment the plugin will transform this into the ICAO equipment codes internally. It's also possible to define if "RNAV" or "NON-RNAV" is required for a SID.  

`"equip": {"RNAV": true, "NON-RNAV": true, "T": false}`

> default: "equip": {"RNAV": true"}

By default all aircraft with NO equipment or PBN filed at all are assumed to be RNAV capable (this will results in less false NON-RNAV as the other way around). NON-RNAV traffic need to file the equipment without ICAO RNAV equipment codes (A, B, G, R) and PBN!

> FAA Codes: T, U = SF | A, B, D = SDF | M, N, P = DFILTUV | **C, I, Y** = SDFIRY | **G, S, V** = SDFGRY | W = SDFWY | ****Z = SDE2E3FIJ1RWY | **L, X** = SDE2E3FGIJ1RWY (bold = RNAV)

Due to some network/plugin issues with equipment codes, FAA code "X" (NON-RNAV, no transponder) is considered as "L" (RNAV) as this will result in less misinterpretations.

#### Low Visibility Procedures (LVP)
Used if there is a specific SID assignment for low visibility operations. When the LVP mode is active, only designators with the LVP on setting will be assigned. If a waypoint has no LVP mode in the settings, SID will be assigned the same way as the mode is off. 

`"lvp": 1,` 

> available settings: 1 (on) | 0 (off) | -1 (disabled) <br> default value: -1 (disabled)

#### Active Arrival/Departure Runways
Used if a SID is only used during specific runway configurations.

`"actArrRwy": {"all": "07L,07R"},` <br>
`"actArrRwy": {"any": "07L,07R"},` <br>
`"actDepRwy": {"all": "07L,07R"},` <br>
`"actDepRwy": {"any": "07L,07R"},` <br>

> default: {}

ALL = All specified runways need to be active. <br>
ANY = At least one of the specified runways need to be active.

#### Time Settings
For SIDs only available during specific times (e.g. noise abatement SIDs during night).

`"timeFrom": 22,` <br> `"timeTo": 06,`

> available settings: 0-24 (24h clock) | -1 (disabled) <br> default: -1 (disabled)

## Area Settings
If areas shall be used the "areas" keyword is needed, but can be ommitted if no areas are used at an airport.
Each area needs at least three coordination identifier (to create a triangle at minimum).
Coordination identifiers to not have to enclose the entire area. The last coordination identifier will be connected to the first.

#### Active by default
`"active": true,`
> available settings: true | false (default)

#### Coordination Identifier
Anything name that describes a point (p1, p2, ... is suitable).
Each coordination identifier consists of a pair of coordinates in "Euroscope" format (e.g. "N050.02.51.447", "E008.33.25.848")

`"p1": {"lat": "N050.02.20.342", "lon": "E008.35.26.388"},`

> no default value, mandatory setting when used

#### Arrival Runway as Departure Runway
When arrival runways can be used as departure runway even if only active as arrival runway. This setting is only available in combination with areas.

`"arrAsDep": true`

> available settings: true | false (default)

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