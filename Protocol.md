# Over ws server protocol

## Connection

Connect to the desktop where Over is run via port 8080 adding the role. (ex.: ws://192.168.1.3:8080/frontend).

Current values supported by role are:

* frontend: intended for desktop version of Over. It will send messages about how to present information. 
* remote: intended for mobile version of Over. It will receive messages about how to present information.

## Delivery

To deliver a message, send a message to the server with a json object. The json object should contain a field in the first level with the field "to", with the values "frontend" or "remote". 

Server won't check if the sender endpoint is the same than the one indicated in the "to" field.

## Sending binaries

TBD