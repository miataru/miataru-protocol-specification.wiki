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

# Changes and Patterns

## the Device ID is not the only identification element

In version 1 of the Miataru protocol everything evolved around the DeviceID which was set by the device itself on first application launch.

This poses a lot of problems: 

1. in order to share the location of the Device you need to share the DeviceID. Knowing the DeviceID allows an attacker to Update the location on the devices behalf.
2. it's an all-or-nothing scenario: In order to share the location you have to share the DeviceID
3. A once given DeviceID cannot be revoked, unless the Device changes it's DeviceID.

So with version 2 of the Miataru protocol it was the goal to solve aboves problems and add some more features who got frequently asked for.

### meet the password

To overcome the DeviceID centric world a password / passphrase is introduced. This passphrase is only known to the specific Device/User and is - within the application/client - randomly created and set from the client-side with a /v2/SetPassword call to the server. 

On the server side the password is then associated with this particular DeviceID if the DeviceID is not already associated with a different password.

To reset the password the client uses the new method /v2/SetPassword by transmitting the old AND the new password and the DeviceID.

Some of the service calls from that point on require the password to be transmitted. It's highly recommended to use HTTPS instead of HTTP to encrypt all data transmissions between client and server. 

### backwards compatibility

When the password is first set through the client it disables version 1 /v1/ calls for this DeviceID. All calls to the previous versions will from that point on return an error message telling that not the right version of the protocol is used.

This is necessary to not compromise the idea of introducing additional privacy and security functionalities.



# Methods

## Passwords

### Setting Passwords /v2/SetPassword

## QR Codes and Device IDs

### Server-side DeviceID Generator /v2/GenerateDeviceID

### One-Time QR Code Generator /v2/GenerateQRCode

## Messaging

### Retrieve available Messages for a DeviceID /v2/RetrieveMessages

## Locations

### Location Updates /v2/UpdateLocation

### Retrieving Location /v2/GetLocation

### Retrieving Location History /v2/GetLocationHistory
