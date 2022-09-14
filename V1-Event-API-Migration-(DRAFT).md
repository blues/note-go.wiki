At Blues, our goal is to simplify wireless IoT development with continuous 
improvement of our products and services. To ensure consistency between 
Notehub routed events and our API, we are updating the data structures 
returned by the Events API to exactly match the event data structure used 
for routed events.  This update will result in a more robust events API for our 
users.
This update is currently scheduled for release on September 21st.    If
you are using the following APIs, you will need to transition to the updated 
data structure outlined below.
(https://api.notefile.net/v1/projects/{projectUID}/events)
Current Field NameUpdated Field Name
bodybody
capturedwhen (unix time stamped)
device_uiddevice
filefile
gps_location.countrywhere_country
gps_location.latitudewhere_lat
gps_location.longitudewhere_lon
gps_location.namewhere_location
gps_location.timezonewhere_timezone
gps_location.whenwhere_when
receivedreceived (unix time stamped)
tower_location.countrytower_country
tower_location.latitudetower_lat
tower_location.longitud
e
tower_lon
tower_location.nametower_location
tower_location.timezonetower_timezone
tower_location.whentower_when
uidevent
(https://api.notefile.net/v1/projects/uid/devices/uid/latest)
Current Field NameUpdated Field Name
bodybody
capturedwhen (unix time stamped)
event_uidevent
filefile
receivedreceived (unix time stamped)
If you have any questions, please reach out to support@blues.com.  We are 
happy to answer any questions regarding this important update.