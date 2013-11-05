The API handles all external calls to the system in a RESTful manner. The back-end here uses the webmachine which is written in erlang. The webmachine will receive calls on port 8000 and then reroute them to the appropriate module which will handle the call.

# How to use the API:
## Creating a user
A user is created by doing a POST request to the API at the users tab, i.e. "API-URI"/users, where you send along a JSON object that is the user that you want to create.

**Example (webmachine running locally):**
tomas@tomas ~ $ curl -XPOST 'localhost:8000/users' -H 'Content-type: application/json' -d '{"username" : "Tomas", "email" : "tomas@tomas.se"}'
(add response)

This has now added the user document {"username" : "Tomas", "email" : "tomas@tomas.se"} to the system and it was assigned the id (add id) from elastic search, (explain the extra stuff from the call).

## Createing a resource
A resource is created by doing a POST request to the API at the resources tab, i.e. "API-URI"/resources, where you send along a JSON object that is the resource that you want to create.

**Example (webmachine running locally):**
tomas@tomas ~ $ curl -XPOST 'localhost:8000/resources' -H 'Content-type: application/json' -d '{"user_id":"1","name":"Resource1","tags":"temperature,Uppsala","description":"Temperature in Uppsala","type":"Temperature","manufacturer":"Ericsson","model":"MES013","make":"23","serial":"0943123","location":"59.8581,17.6447","active":"true","uri":"http://uppsala.com","polling_freq":"20","creation_date":"2013-09-23"}'
(add response)
