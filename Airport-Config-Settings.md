## How the plugin is working
Initially the restrictions per designator are checked. If a designator mets all conditions, it is internally stored. If not, the designator will be ignored. After that the designator with the highest priority is choosen as assigned SID. If later another designator with a lower priority is found it is the new internally stored one.

## Airport Settings

## Designator/SID Settings
##### Settings are in key:value pairs
##### If no setting is set in config the plugin falls back to the default value
**rwy** <br>

`"rwy": "26L",` `"rwy": "07C,07R",` `default: ""`

**prio** (mandatory) <br>
SIDs are assigned based on the priority (1 - 98). If all restrictions are met, the SID with the highest priority will be assigned. SIDs with **prio 99** will never be assigned automatically and need to be selected manually. 

It is possible to define the same prio multiple times. If there are no further restrictions that will lead to ignore a designator and there are multiple matches with the same prio, the first match found will be assigned.

`"prio": 1` `default: 99`

**initial** <br>
Initial climb in feet.

`"initial": 7000` `default: 0`

**climbvia** <br>
SID has specific altitude or speed restrictions that requires a special phraseology. Initial climb is colored (see general settings) based on this setting. It could also be used for anything that need special attention if there is not such a difference for the phraseology in other countries.

`"climbvia": false` `default: false`

> available settings: true | false (default)

**pilotfiled** <br>
SID will only be assigned if filed by the pilot. If not filed, it will not be assigned by the plugin and need to be selected manually.

`"pilotfiled": false` `default: false`

> available settings: true | false

If the SID should also be assigned if not filed, a second designator without this option is required.

**acftType**<br>
If TRUE, SID is only assigned to defined aircraft. If FALSE, SID is not assigned to defined aircraft.

`"acftType": {"B744": true, "B748": true}`  `default: {} (empty)`

> available settings: true | false

**wtc**<br>
 `default: ""`

**engineType**<br>
 `default: ""`

**engineCount** <br>
 `default: 0`

**mtow** <br>
 `default: 0`

**customRule** <br>
 `default: ""`

**area**<br>
 `default: _not yet configured_`

**equip** <br>
 `default: "" _still in validation_`

**lvp** <br>
 `default: -1 (= disabled)`
> available settings: 1 (on) | 0 (off) | -1 (disabled)

**timeFrom** <br>
 `default: -1 (= disabled)`
> available settings: 0-24 (24h clock) | -1 (disabled)

**timeTo** <br>
 `default: -1 (= disabled)`
> available settings: 0-24 (24h clock) | -1 (disabled)
