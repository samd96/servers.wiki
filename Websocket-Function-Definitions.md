# Preface
This wiki page is where you will find a description of the functions within the Python script "server.py".

# Main Functions

## clientJoined ( _client, server_ )
This function is called whenever a new websocket is connected to the server. This is also where the dictionary for each client is initialised to an appropriate value. The key : value pairs added are:  

_signedin : false_ - This indicates whether the user on this connection has been authenticated or not.  
_isadmin : false_  - This indicates whether the user has permissions to form particular functions (i.e. adding rooms).  
_rooms : [ ]_  - This is an array containing all of the room IDs that the user is part of, this is used for clean up on disconnection.  

## clientLeft ( _client, server_ )
This function is called whenever a connection the server is closed. In this function all references to the client in the global "rooms" dictionary are removed, allowing for the object to be deleted.

## onMessage ( _client, server, message_ )
This function is called whenever a string is passed through a websocket connection. This is the method that is used to sign the user in, as well as do a multitude of other things. View the **Websocket API** page for more information.

# "Helper" Functions

## error
