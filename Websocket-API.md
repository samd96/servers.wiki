# Preface

All messages sent to and/or from the WebSocket server must contain JSON format data, this data should create, when parsed, an associative array containing, at minimum, a key called "action".

# Server -> Client

## action: error
**Other attributes: 
[error](https://github.com/samd96/servers/wiki/Server-to-client-%7C%7C-action:-error#posible-values-of-error)**   
Sent when the server encounters some sort of error, the value of "error" indicates what this error is.  

## action: signinsuccess
**Other attributes:
rooms, token, cert**   
Sent when a users signin details have been verified against stored credentials. This message should initiate removal of the users signin details from the client.  

## action: signinfailiure
Sent when a users signin details have not been verified against stored credentials. This message should initiate a new attempt to signin on the client side.

## action: message
**Other attributes: 
sender, message, time**   
Sent when a message has been sent to a room that the user is in. 

# Client -> Server

## action: signin
**Other attributes:
username, password**  

## action: sendmessage
**Other attributes: 
room, message**

## action: leaveroom
**Other attributes: 
room**