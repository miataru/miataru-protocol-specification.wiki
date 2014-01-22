# Status

This document has the request-for-comment status. You shall comment and discuss on it. It will have changed possibly a lot by the time it becomes the stable version that get's implemented by the miataru server.

# Goals

Version 2 of the specification is built with the following goals and features in mind:

* allowing a smoother and more secure sharing of the device id – to put it simple: the device id alone won’t be sufficient to access location data
* giving the possibility to define share periods – so the use case “share my location to this user for the next hour”
* a user would be able to deny further access to the location data from a client
* a user would be able to see who is accessing his location data
* added security in terms of the possibility to report locations on behalf of others
* server-side generation of server unique device codes
* server-side generation of server unique qr codes
* inter-client messaging

# Methods