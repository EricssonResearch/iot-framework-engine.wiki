The backend system uses R for statistical computations, such as time series forecasting (a.k.a predictions). It can be used through calls to the API, and uses an internal interface to feed commands from Erlang to R and get back results. In order to compile the project, two of three parts are necessary, and in order to run time series forecasting, an extra step is required.

#R (required)
Installing R can be done in two ways, either manually, separate from the rest of the system, or through our included installation script. Both versions require you to manually set an environment variable when the installation is finished.

## Manually installing R
Using a terminal, you enter the following commands:
```haxe
    sudo add-apt-repository "deb http://ftp.sunet.se/pub/lang/CRAN/bin/linux/ubuntu precise/"
    sudo apt-get update
    sudo apt-get install r-base
```


##Createing a Resource
A resource is created by doing a POST request to the API at the resources tab, i.e. "API-URI"/resources, where you send along a JSON object that is the resource that you want to create.

**Example (webmachine running locally):**
tomas@tomas ~ $ curl -XPOST 'localhost:8000/resources' -H 'Content-type: application/json' -d '{"user_id":"1","name":"Resource1","tags":"temperature,Uppsala","description":"Temperature in Uppsala","type":"Temperature","manufacturer":"Ericsson","model":"MES013","make":"23","serial":"0943123","location":"59.8581,17.6447","active":"true","uri":"http://uppsala.com","polling_freq":"20","creation_date":"2013-09-23"}'
(add response)