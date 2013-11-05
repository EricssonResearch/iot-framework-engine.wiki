The API handles all external calls to the system in a RESTful manner. The back-end here uses the webmachine which is written in erlang. The webmachine will receive calls on port 8000 and then reroute them to the appropriate module which will handle the call.

#Creating
##Creating a User
A user is created by doing a POST request to the API at the users tab, i.e. "API-URI"/users, where you send along a JSON object that is the user that you want to create.

###Example (webmachine running locally):
user@host ~ $ curl -XPOST 'localhost:8000/users' -H 'Content-type: application/json' -d '{"username" : "Tomas"}'
(add response)

This has now added the given user document to the system and it was assigned the id (add id) from elastic search, (explain the extra stuff from the call).

##Creating a Resource
A resource is created by doing a POST request to the API at the resources tab, i.e. "API-URI"/resources, where you send along a JSON object that is the resource that you want to create.

###Example (webmachine running locally):
user@host ~ $ curl -XPOST 'localhost:8000/resources' -H 'Content-type: application/json' -d '{"user_id":"(add userid)","name":"Resource1","tags":"temperature,Uppsala","description":"Temperature in Uppsala","type":"Temperature","manufacturer":"Ericsson","model":"MES013","make":"23","serial":"0943123","location":"59.8581,17.6447","active":"true","uri":"http://uppsala.com","polling_freq":"20","creation_date":"2013-09-23"}'
(add response)

This has now added the resource document to the system and it was assigned the id (add id) from elastic search, (explain the extra stuff from the call).

##Creating a Stream
A stream is created by doing a POST request to the API at the stream tab, i.e. "API-URI"/streams, where you send along a JSON object that is the stream that you want to create. You can also do requests to "API-URI"/users/"uid"/resources/"rid"/streams and then then the field "resource_id" will be added to the document with the value "rid"

###Example (webmachine running locally):
user@host ~ $ curl -XPOST 'localhost:8000/resources' -H 'Content-type: application/json' -d '{"resource_id":"(add resourceid)","name":"Stream1","tags":\"temperature,celsius,Norrtalje","description":"Temperature in Celsius in Norrtalje","private":"false","type":"Temperature","unit":"celsius","accuracy":0.95,"min_val":-50.0,"max_val":50.0,"active":"true","user_ranking":10.0,"subscribers":6,"last_updated":"2013-10-05T010502.0000", "creation_date":"2013-10-01","history_size": 5000,"location":"59.7667,18.7000"}'
(add response)

This has now added the stream document to the system and it was assigned the id (add id) from elastic search, (explain the extra stuff from the call).

(add example for the other URI)

##Creating a Data-Point
A data-point is created by doing a POST request to the API at the data tab of the stream it belongs to, i.e. "API-URI"/streams/"sid"/data, where you send along a JSON object that is the data-point that you want to create. The timestamp will soon be changed to be created server side so this will soon be removed.

###Example (webmachine running locally):
user@host ~ $ curl -XPOST 'localhost:8000/users' -H 'Content-type: application/json' -d '{"timestamp" : "20131105T114543.0000", "value" : -2.5}'
(add response)

This has now added the given data-point document to the system, with the field "streamid" added with value "sid", and it was assigned the id (add id) from elastic search, (explain the extra stuff from the call).

##Creating a Group
Not implemented yet.

##Creating a Virtual-Stream
Not implemented yet.

# Reading