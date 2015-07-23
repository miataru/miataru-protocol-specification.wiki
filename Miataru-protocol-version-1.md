# Miataru Protocol Version 1 /v1/

## General Information

All requests towards the Miataru server need to be done in JSON. Every request needs to have the following HTTP header set:

`Content-Type: application/json`

## Location Updates /v1/UpdateLocation

A single location update request POST body looks like this:

```json
{
	"MiataruConfig": {
		"EnableLocationHistory":"False",
		"LocationDataRetentionTime":"15"
	},
	"MiataruLocation": [{
		"Device": "7b8e6e0ee5296db345162dc2ef652c1350761823",
		"Timestamp": "1376735651302",
		"Longitude": "10.837502",
		"Latitude": "49.828925",
		"HorizontalAccuracy": "50.00"
	}]
}
```

This simple data structure is posted onto the Miataru server service URL.

For example: 

`https://service.miataru.com/v1/UpdateLocation`

It contains the Device Identifier. This device identifier is calculated from the name of the device entered by the user and a device unique identifier. On the iPhone the UDID is used on any other platform it could be anything that identifies that device.

These two values are then hashed using the SHA-1 algorithm:

DanielsIphone4s-7b8e6e0ee5296db345162dc2ef652c1350761823

returns

e64a3682ce5a44cff5d9aeaf4c4697c26fa4f977

This SHA-1 hash is then used as the Device value.

The Timestamp value is a plain javascript timestamp when that location update was recorded. You can generate it yourself in javascript: new Date().getTime();

The LocationDataRetentionTime is the amount of minutes the server will keep that Location Data before it is removed/deleted automatically.

Longitude and Latitude are the location values themselves and with the HorizontalAccuracy field the precision of the location measurement is described in meters.
When locations where stored locally and need to be posted to the Miataru server according to the client strategies at once you just need to comma-separate the json datasets, starting with the oldest one. 

Multiple Location Updates in one call:

```json
{
	"MiataruConfig": {
    "EnableLocationHistory": "False",
    "LocationDataRetentionTime": "15"
  },
  "MiataruLocations": [
    {
      "Device": "7b8e6e0ee5296db345162dc2ef652c1350761823",
      "Timestamp": "1376735651302",
      "Longitude": "10.837502",
      "Latitude": "49.828925",
      "HorizontalAccuracy": "50.00"
    },
    {
      "Device": "7b8e6e0ee5296db345162dc2ef652c1350761823",
      "Timestamp": "1376736951302",
      "Longitude": "10.834502",
      "Latitude": "49.838925",
      "HorizontalAccuracy": "70.00"
    }
  ]
}
```
If the client tells the server to store a location history the server automatically disables the pre-configured data time-out behavior that removes location data after a given amount of time. Nevertheless the user is limited to the server-side pre-configured amount of location history entries (default: 1024). A client shall only post and record multiple locations if the location history is enabled client side. One client location update only corresponds with one device update. If you need to update multiple devices do that in separate calls.

In any case the server will answer back telling the client the result of the request:

```json
{
  "MiataruResponse":"ACK",
  "MiataruVerboseResponse":"><)))x>"
}
```

The MiataruResponse field will be in all responses from the server stating if there have been any problems with the request or if everything went as planned. It can have the following values:


| MiataruResponse | Description     |
|:-------------:|-------------|
| **ACK** | Everything went well, the VerboseResponse contains an ASCII fish. |
| **NACK** | Something is wrong, find details in the MiataruVerboseResponse |

## Retrieving Location /v1/GetLocation

To retrieve the previously posted device information the client posts the list of requested devices on the Miataru GetLocation URL. For example 

`https://service.miataru.com/v1/GetLocation`

The content of that HTTP or HTTPS POST request contains the following JSON formatted data structure:

```json
{
	"MiataruConfig": 
    	{
    	    "RequestMiataruDeviceID": "6140c3c0-4a7d-40d2-99ab-39414cac3509"
  	},
	"MiataruGetLocation": [{
		"Device":"7b8e6e0ee5296db345162dc2ef652c1350761823"
	},
	{
		"Device":"b0d3c313f97e199eb733e5e9846a3c2c53b4aff4"
	},
	{
		"Device":"d9faf945cdcb11350bb7a4ccbb2c84138fe4ba54"
	}]
}
```

This example asks for the last known locations of two devices (7b8… and b0d…). The Miataru server answers by sending back the requested locations:

```json
{
	"MiataruConfig": 
    	{
    	    "RequestMiataruDeviceID": "6140c3c0-4a7d-40d2-99ab-39414cac3509"
  	},
	"MiataruLocation": [{
		"Device": "7b8e6e0ee5296db345162dc2ef652c1350761823",
		"Timestamp": "1376735651302",
		"Longitude": "10.837502",
		"Latitude": "49.828925",
		"HorizontalAccuracy": "50.00"
	},
	{
		"Device": "b0d3c313f97e199eb733e5e9846a3c2c53b4aff4",
		"Timestamp": "1376737022853",
		"Longitude": "12.875302",
		"Latitude": "34.238925",
		"HorizontalAccuracy": "5.00"
	}],
	"MiataruNoLocation": [{
		"Device": " d9faf945cdcb11350bb7a4ccbb2c84138fe4ba54"
	}]
}
```
This answer represents two found device location and one unknown device location. It also contains the timestamp of the Location updates and the accuracy of that measurement.

## Retrieving Location History /v1/GetLocationHistory

Location History is stored on the server only if the client told the server to do so using the “EnableLocationHistory” setting in the Location Update requests. 

For transitions of enabling/disabling that functionality: Everytime a Location Update is received by the server with “EnableLocationHistory=false” the server removes all stored Location History till that point.

There is a server-side setting that controls up to how many Location Updates the server is storing in the Location History before it removes the oldest one.

To request the Location History of a particular device the client sends the following POST request to the GetLocationHistory service URL. 

For example: 

`https://service.miataru.com/v1/GetLocationHistory`

```json
{
	"MiataruConfig": 
    	{
    	    "RequestMiataruDeviceID": "6140c3c0-4a7d-40d2-99ab-39414cac3509"
  	},
	"MiataruGetLocationHistory": {
		"Device":"7b8e6e0ee5296db345162dc2ef652c1350761823",
		"Amount":"25"
	}
}
```

This request contains the Device ID and the number of Location Updates the client wants to retrieve from the server starting from new to old.

The server will answer back with an Array of LocationUpdates if there are Location Updates, or a List of NoLocations when there are none. If the client requested more Location Updates than there are available the server will return those available. The answer from the server will look like this:

```json
{
	"MiataruServerConfig": {
		"MaximumNumberOfLocationUpdates":"1000"
	},
	"MiataruLocation": [
		{
			"Device": "7b8e6e0ee5296db345162dc2ef652c1350761823",
			"Timestamp": "1376735651302",
			"Longitude": "10.837502",
			"Latitude": "49.828925",
			"HorizontalAccuracy": "50.00"
		},
		{
			"Device": "7b8e6e0ee5296db345162dc2ef652c1350761823",
			"Timestamp": "1376737022853",
			"Longitude": "10.937502",
			"Latitude": "49.858925",
			"HorizontalAccuracy": "5.00"
		}]
}
```

If the server was unable to find a Location History for this device (maybe there is none, or it was not enabled by the client) the result will look like this:

```json
{
	"MiataruServerConfig": {
		"MaximumNumberOfLocationUpdates":"1000"
	},
		"MiataruNoLocation": [{
		"Device": " 7b8e6e0ee5296db345162dc2ef652c1350761823"
	}]
}
```

## Retrieving Visitor History /v1/GetVisitorHistory

Visitor History is stored on the server with every request to the location or location history information of a device.

There is a server-side setting that controls up to how many Visitors the server is storing in the Visitor History before it removes the oldest one.

To request the Visitor History of a particular device the client sends the following POST request to the GetVisitorHistory service URL.

Example Request:
```json
{
    "MiataruGetVisitorHistory": {
        "Device": "7b8e6e0ee5296db345162dc2ef652c1350761823",
        "Amount": "25"
    }
}
```