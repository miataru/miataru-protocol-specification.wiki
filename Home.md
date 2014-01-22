Welcome to the miataru-protocol-specification wiki!

This wiki will include all old and new versions of the miataru protocol specification. It's meant to be a place for comment and discussion.

* [[Why Miataru?|Why Miataru?]]

What is it supposed to be?

Miataru is:

* Server
  * A server that stores location data (sent in using JSON and a HTTP POST request) for a given amount of seconds
    * After the pre-configured amount of seconds the location data for a user is lost
  * A server that makes available a given amount of location history, if the user wants that (not by default)
  * A server that offers through simple GET requests the location of a particular device and eventually a location history of configurable length/duration
  * The server component will be released as open source software (BSD license, free-for-all) – the protocol itself will be documented so that any self-written server can be used as well


* [[Version 1|Miataru protocol version 1]]