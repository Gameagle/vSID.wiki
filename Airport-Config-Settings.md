rwy <br>

`"rwy": "26L",` `"rwy": "07C,07R",`

**initial** <br>
Initial climb in feet.

`"initial": 7000`

**climbvia** <br>
SID has specific altitude or speed restrictions that requires a special phraseology. Initial climb is colored (see general settings) based on this setting. It could also be used for anything that need special attention if there is not such a difference for the phraseology in other countries.

`"climbvia": true`

> available settings: true | false

**prio** <br>
SIDs are assigned based on the priority (1 - 98). If all restrictions are met, the SID with the highest priority will be assigned. SIDs with **prio 99** will never be assigned automatically and need to be selected manually.

`"prio": 1`

**pilotfiled** <br>
SID will only be assigned if filed by the pilot. If not filed, it will not be assigned by the plugin and need to be selected manually.

`"pilotfiled": false`

> available settings: true | false


