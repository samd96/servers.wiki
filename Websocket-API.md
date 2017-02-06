# Preface

All calls made to the WebSocket will contain JSON format data, this data should create, when parsed, an associative array containing, at minimum, a key called "action".

# Server -> Client

## action: error
**Other attributes: error**
### Values for error:
INVALID_JSON_FORMAT_RECEIVED

# Client -> Server