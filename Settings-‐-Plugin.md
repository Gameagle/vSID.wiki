# Example File
> **configured paths are relative to the .dll path**

## Request + Landing Clearance Values
* "requests"
  * caution defaults to 2 (minutes)
  * warning defaults to 5 (minutes)
* "clrf" (this entry is mandatory - empty brackets {} suffice to use the default values)
  * distCaution defaults to 10.0 (miles from airport)
  * distWarning defaults to 2.0 (miles from airport)
  * altCaution defaults to 1500 (feet AGL - depends on set airport elevation in airport config)
  * altWarning defaults to 500 (feet AGL - depends on set airport elevation in airport config)

## Request, Pushback + Intersection Indicator
This feature is tested with vSMR or Groundradar Plugin (it is set to work on any already available radar screens which can be seen when opening the plugins dialog in Euroscope - draw on types section). To show the requests, the pushback or the intersection indicator the following settings are required:

**Groundradar Plugin:**
>"showPbIndicatorOn": "Ground Radar display" <br>
"showRequestOn": "Ground Radar display" <br>
"showIntIndicatorOn": "Ground Radar display"

**vSMR Plugin:**
>"showPbIndicatorOn": "vSMR display" <br>
"showRequestOn": "vSMR display" <br>
"showIntIndicatorOn": "vSMR display"

## Indicator reference values
The reference values are used to calculate further indicator positioning on the radar screens. For the "default view" you can zoom your Euroscope view to your best liking as a starting point for the configuration. You can then use the values below to "save" the view you selected. You can reposition the indicator with "indicatorRefOffset" and reload the main config with ".vsid reload" to see the changes. When you change your zoom level or screen size (e.g. use Euroscope on only half of your monitor) you should adapt the other config values as well. Dynamic indicator position is (as of now) done on the y-axis.

> "indicatorRefOffset": 20

Sets the offset of the indicator from the radar targets position in pixels (as of now all dynamic positioning is done on the y-axis)

> "indicatorRefZoom": 417

Sets the reference zoom (see your current zoom level with ".vsid display config")

> "indicatorRefDiagPx": 2144.40

Sets the reference radar screen diagonal in pixels (not the actual monitor diagonal, but the Euroscope area without any menus or chat area - see your current diagonal with ".vsid display config"). You can round the number to two decimal places if you like.

> "indicatorShowBelowZoom": 600

Sets the zoom level below (and equal) which the indicators are shown. If the zoom level is greater the indicators will not be displayed anymore (see your current zoom level with ".vsid display config")

## Plugin Config

```json
{
    "airportConfigs": "../vSID Airportconfig",
    "colors": {
        "sidSuggestion": {"r": 255,"g": 255,"b": 255},
        "suggestedSidSet": {"r": 0,"g": 255,"b": 0},
        "customSidSuggestion": {"r": 255,"g": 255,"b": 180},
        "customSidSet": {"r": 255,"g": 120,"b": 30},
        "noSid": {"r": 220,"g": 30,"b": 20},
        "sidHighlight": {"r": 240,"g": 90,"b": 190},
        "suggestedClmb": {"r": 255,"g": 255,"b": 255},
        "customClmbSet": {"r": 255,"g": 120,"b": 30},
        "clmbSet": {"r": 50,"g": 240,"b": 210},
        "clmbViaSet": {"r": 0,"g": 255,"b": 0},
        "clmbHighlight": {"r": 240,"g": 90,"b": 190},
        "rwyNotSet": {"r": 255,"g": 255,"b": 255},
        "rwySet": {"r": 0,"g": 255,"b": 0},
        "notDepRwySet": {"r": 230,"g": 230,"b": 60},
        "squawkSet": {"r": 255,"g": 255,"b": 255},
        "squawkNotSet": {"r": 230,"g": 230,"b": 60},
        "requestNeutral": {"r": 128,"g": 128,"b": 128},
        "requestCaution":  {"r": 230,"g": 230,"b": 60},
        "requestWarning": {"r": 220,"g": 30,"b": 20},
        "clrfSet": {"r": 0,"g": 160,"b": 30},
        "clrfCaution": {"r": 250,"g": 160,"b": 0},
        "clrfWarning": {"r": 200,"g": 10,"b": 10},
        "pbIndicator": {"r": 0, "g": 255, "b": 0},
        "reqIndicator": {"r": 255,"g": 120,"b": 30},
        "intsecSet": {"r": 0, "g": 255, "b": 0},
        "intsecAble": {"r": 255, "g": 255, "b": 255},
        "intsecSetIndicator": {"r": 0, "g": 255, "b": 0},
        "intsecAbleIndicator": {"r": 255, "g": 255, "b": 255}
    },
    "requests": {"caution": 2, "warning": 5},
    "clrf": {
        "distCaution": 10.0,
        "distWarning": 2.0,
        "altCaution": 1500,
        "altWarning": 500
    },
    "display": {
        "showPbIndicatorOn": "Ground Radar display",
        "enablePbIndicator": true,
        "showRequestOn": "Ground Radar display",
        "enableRequest":  true,
        "showIntIndicatorOn": "Ground Radar display",
        "enableIntIndicator": true,
        "indicatorRefOffset": 20,
        "indicatorRefZoom": 417,
        "indicatorRefDiagPx": 2144.40,
        "indicatorShowBelowZoom": 600
    },
    "preferTopsky": true
}
```