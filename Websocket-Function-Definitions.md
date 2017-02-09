# Preface
This wiki page is where you will find a description of the functions within the Python script "server.py".

# Main Functions

## clientJoined
This function is called whenever a new websocket is created. This is also where the dictionary for each client is initialised to an appropriate value. The key : value pairs added are:  

_signedin : false_ - This indicates whether the user on this connection has been authenticated or not.  
_isadmin : false_  - This indicates whether the user has permissions to form particular functions (i.e. adding rooms).  
_rooms : [ ]_  - This is an array containing all of the room IDs that the user is part of, this is used for clean up on disconnection.  

## clientLeft

## onMessage

# "Helper" Functions