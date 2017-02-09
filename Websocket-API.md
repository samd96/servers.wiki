# Preface

All messages sent to and/or from the WebSocket server must contain JSON format data, this data should create, when parsed, an associative array containing, at minimum, a key called "action".

# Server -> Client

## action: error
**Other attributes: 
[error](https://github.com/samd96/servers/wiki/Server-to-client-%7C%7C-action:-error#posible-values-of-error)** 

## action: signinsuccess
**Other attributes:
rooms, token, cert**

## action: message
**Other attributes: 
sender, message, time**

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