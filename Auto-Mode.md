The auto mode is a great function to reduce the workload of the controller. Only one controller should have the auto mode active for an airport!

# Enable Auto Mode
Before activate the auto mode, all clearance received flags need to be set for all outbounds with clearance. Otherwise the SIDs that are already set might get overruled. 

Usually only the following command is required to work with the auto mode:

> .vsid auto

The auto mode will be activated for all active airports, where the controller using the plugin is the lowest station, responsible for the enroute clearance. If there is any lower (or "same level", e.g. two Ground stations) station online, the auto mode will be not activated for this airport. After a **controller change**, the auto mode should only be activated when the previous controller (or the lower station) is offline. 

If it is required to activate the auto mode even if a lower station is online, it can be done with the following command (forced auto mode):

> .vsid auto icao

This should only be used carefully and if ".vsid auto" can't activate the auto mode.  

# Disable Auto Mode
The auto mode can be deactivated with the following command:

> .vsid auto off

Additionally, the auto mode will be automatically deactivated, as soon as a lower station comes online. If a station at the same level comes online (e.g. two ground stations) the auto mode remains active.

# Network Safety
To prevent a "ping-pong-effect" if two stations have the auto mode active but different runway configurations, the auto mode will be automatically disabled for all stations at this airport. 

# WIP: Auto Mode Check
With the following command it is possible to check the last 10 outbounds that have a SID assigned by the auto mode and from which controller (login).

> .vsid auto check