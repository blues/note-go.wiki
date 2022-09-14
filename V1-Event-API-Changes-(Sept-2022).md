To ensure consistency between 
Notehub routed events and our API, we are updating the data structures 
returned by the V1 Events APIs to exactly match the event data structure used 
for routed events. This update is targeted for the week of September 19th. The specific time of the update will be posted
to https://status.notehub.io/ at least 24 hours in advance.

If you use one of the following APIs, you will need to update your code to use the new field names as shown below/

### `https://api.notefile.net/v1/projects/{_projectUID_}/events`

Current Field Name | Updated Field Name | Notes
-------------------|--------------------|------
body | body 

| capturedwhen (unix time stamped)
| device_uiddevice ||
| filefile ||
| gps_location.countrywhere_country ||
| gps_location.latitudewhere_lat ||
| gps_location.longitudewhere_lon ||
| gps_location.namewhere_location ||
| gps_location.timezonewhere_timezone ||
| gps_location.whenwhere_when ||
| receivedreceived (unix time stamped)
| tower_location.countrytower_country
| tower_location.latitudetower_lat
| tower_location.longitude | tower_lon ||
| tower_location.nametower_location ||
| tower_location.timezonetower_timezone ||
| tower_location.whentower_when ||
| uidevent ||

## `https://api.notefile.net/v1/projects/_{projectUID}_/devices/_{deviceUID}_/latest`
Current Field NameUpdated Field Name
bodybody
capturedwhen (unix time stamped)
event_uidevent
filefile
receivedreceived (unix time stamped)

The current definition of the event structure can be found here: https://github.com/blues/note-go/blob/main/note/event.go
